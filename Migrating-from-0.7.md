# Migrating from 0.7 to 0.8

0.8 replaces several contracts rather than adjusting them. This page lists what
changed and what to do about it.

Old command names still work, so scripts that only invoke Fluere keep running.
Anything that reads the CSV, or is built against the `fluereflow` crate or the
plugin API, needs attention.

## Commands

The four capture modes became three commands. How a capture is presented is now
a flag rather than a separate mode.

| 0.7 | 0.8 |
|---|---|
| `fluere online` | `fluere capture` |
| `fluere live` | `fluere capture --tui` |
| `fluere pcap -p out.pcap` | `fluere capture --pcap out.pcap` |
| `fluere offline` | `fluere convert` |
| `-l` / `--list` | `fluere devices` |

The old names are still accepted, hidden from help output. They will not be
removed without notice.

Two flags changed:

- `--sleep` is gone. It was parsed and never used.
- `--snaplen` is new, taking the `-s` short flag `--sleep` used to hold.

## CSV output

The column set changed substantially. Anything parsing by column position will
break; anything parsing by header name needs the new names.

| 0.7 | 0.8 | Note |
|---|---|---|
| `d_pkts` | `packets` | now the sum of the two directions, not a stored field |
| `d_octets` | `frame_octets` | same |
| `out_pkts` / `out_bytes` | `fwd_packets` / `fwd_octets` | direction of the opening packet |
| `in_pkts` / `in_bytes` | `rev_packets` / `rev_octets` | the other direction |
| `min_pkt` / `max_pkt` | `fwd_min_pkt` … `rev_max_pkt` | now per direction |
| `tos` | `dscp` and `ecn` | `tos` was `dscp << 2`; the ECN bits were discarded |
| `mid_stream` | `start_state` | see below |
| `min_ttl` / `max_ttl` | unchanged | now populated for IPv6 as well |
| `prot` | `prot` and `protocol` | `prot` is empty for traffic with no IP protocol |

New columns: `ip_version`, `icmp_type`, `icmp_code`, `spi`, `gre_protocol`,
`ethertype`, `duration`, `end_reason`, `path_count`, `paths`, `vlan`, `encap`,
`tunnel_id`, `tunnel_endpoints`.

See [Format](Format) for what each one means.

### Timestamps are nanoseconds

`first` and `last` were microseconds since the epoch. They are now nanoseconds.
A reader that treats them as microseconds will be off by a factor of 1000.

libpcap resolves microseconds, so the last three digits are zero for a pcap
source. The value is still nanoseconds.

### Ports are only ports

Protocols without transport ports used to borrow the port fields: ICMP put its
type and code there, IPsec split its SPI across them, an undecodable GRE tunnel
reported the protocol it carried. Each now has its own column, and `src_port`
and `dst_port` are empty for those protocols.

### ARP no longer claims to be IP-in-IP

ARP reported `prot = 4`, which is IANA's number for IP-in-IP, purely as a
keying marker. It now reports `protocol = arp`, an empty `prot`, and
`ethertype = 0x0806`.

## Flow behaviour

Some captures will produce a different number of flows than they did in 0.7.
In each case the new count is the correct one.

**Flows are separated by more than the 5-tuple.** VLAN tag, tunnel and its
identifier, GRE key, MPLS label, PPPoE session and IPsec SPI are all part of
flow identity. Traffic that previously merged into one record because two
segments reused the same private addresses now produces one record per segment.

**A half-close no longer ends a flow.** A TCP flow ends once both directions
have sent a FIN, or on a RST, or on the idle timeout. In 0.7 the first FIN from
either side ended it, so a server still sending after the client's FIN produced
a second flow flagged as mid-stream.

**An idle flow is expired before a new packet can revive it.** Traffic resuming
on the same 5-tuple after a gap longer than the timeout now opens a new flow. In
0.7 it joined the old one, producing a single flow spanning the silence.

**Fragments join their datagram.** Later fragments carry no ports and used to
open a portless flow of their own. They now join the flow the first fragment
opened, in both address families.

**A migrating QUIC connection stays one flow.** A client changing network keeps
the connection by its Connection ID. The addresses it moved between are recorded
in `paths`.

**`--timeout 0` means no timeout.** It was documented as infinite and behaved as
zero, expiring every flow on its own first packet.

**ICMP is one flow per exchange.** An echo request and its reply are the two
directions of one flow. Type and code identify the direction, not an endpoint,
so they are recorded rather than keyed on.

## The `fluereflow` crate

`FluereRecord`, `FluereHeader` and the old `FluereFlow` are removed. The
replacement:

```rust
// 0.7
FluereRecord {
    source, destination, src_port, dst_port, prot,
    d_pkts, d_octets, in_pkts, out_pkts, in_bytes, out_bytes,
    first, last, min_pkt, max_pkt, min_ttl, max_ttl,
    /* nine flag counters */, tos, mid_stream,
}

// 0.8
Flow {
    key: FlowKey {
        source, destination, endpoints, protocol,
        source_mac, destination_mac, vlan, encapsulation,
    },
    record: FlowRecord {
        schema, time, forward, reverse, network, transport, capture, paths,
    },
}
```

Identity lives on the key and measurements on the record. Nothing appears in
both.

Totals are derived. `record.packets()` and `record.frame_octets()` add the two
directions on demand, so there is no stored total that can disagree with them.

Counters are `u64` and `usize` is gone from the model, so a record means the
same thing whatever machine wrote it.

## Configuration

`fluere.toml` still works and is never replaced. A fresh install now writes
`fluere.tav` instead, and Fluere prefers it when both exist.

Malformed configuration is no longer fatal. In 0.7 a syntax error panicked
before the fallback could run; it now reports the problem and uses defaults.

## Plugins

The record a plugin receives is `schema_version` 3. Field names match the CSV
columns.

Values arrive as their natural Lua types. Numbers are numbers, so arithmetic
works without `tonumber()`. In 0.7 every value was a string.

Fields that do not apply to a flow are now `nil` rather than `0` or `""`. ARP
has no ports, a non-IP flow has no TTL, an untagged flow has no VLAN. This is
the change most likely to break a 0.7 plugin: `string.format` with `%d` errors
on `nil`. Guard with `record.src_port or 0`, and see
[Plugins](Plugins-\(Beta\)#fields-that-do-not-apply-are-absent) for the full
list of fields that can be absent.

A plugin that needs to support both:

```lua
function plugin.process_data(record)
  if record.schema_version >= 3 then
    print(record.protocol, record.packets, record.start_state)
  else
    print(record.prot, tonumber(record.d_pkts), record.mid_stream)
  end
end
```

## New columns

`captured_octets` and `truncated` were added, so the CSV is 48 columns rather
than 46. `captured_octets` is what the capture actually stored against
`frame_octets`, which stays the wire length; `truncated` is 1 when a short
snaplen cut any packet in the flow.

A parser that reads columns by name is unaffected. One reading by position is
not: both columns sit immediately after `frame_octets`.

`dscp`, `ecn` and `ip_version` are now empty for traffic with no IP header
rather than reporting 0 and 4. `paths` entries carry the direction that moved,
as `rev:203.0.113.77:60000`.

## Version numbers

Four things version independently, which is deliberate:

| | Meaning |
|---|---|
| Fluere | the application |
| `fluereflow` crate | the Rust API |
| `SCHEMA_VERSION` in a record | the flow record's field set |
| `schema_version` in the plugin view | the field set plugins receive |

A record written by Fluere 0.8.0 carries schema 1 because the FluereFlow record
shape is on its first version. That is expected, not a mismatch.
