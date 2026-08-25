# Understanding FluereFlow

FluereFlow serves as a detailed record of network communications or transactions occurring between two IP addresses. It draws inspiration from the Cisco NetFlow format, encapsulating comprehensive data about individual network transactions, including specifics about the source and destination, various counters pertaining to the type and quantity of packets exchanged, and other pertinent metadata.

A flow is keyed by the 5-tuple (source IP, destination IP, source port, destination port, protocol) of whichever packet fluere saw *first* for that conversation. `source`/`destination`/`src_port`/`dst_port` always reflect that opening packet's direction — not necessarily "client" vs "server". `in_*`/`out_*` fields below are direction-relative to that same opening packet.

## Structure of a FluereRecord

Each `FluereRecord` instance encapsulates detailed information about a specific network transaction. Here are the fields that constitute a `FluereRecord`:

### Core Fields

1. **`source: IpAddr`**
   - **Description**: IP address of the endpoint that sent the packet which opened this flow. Supports IPv4 and IPv6.

2. **`destination: IpAddr`**
   - **Description**: IP address of the other endpoint (the opening packet's destination).

3. **`d_pkts: u32`**
   - **Description**: Total packet count for the flow, both directions combined (`in_pkts + out_pkts`).

4. **`d_octets: usize`**
   - **Description**: Total byte count for the flow, both directions combined (`in_bytes + out_bytes`). Each packet's contribution is its full captured frame length — link-layer header, IP/transport headers, and payload — not just the IP payload. See [Parsing](Parsing#known-limitations).

### Timestamp Fields

5. **`first: u64`**
   - **Description**: Capture timestamp (microseconds since epoch) of the packet that opened the flow.

6. **`last: u64`**
   - **Description**: Capture timestamp of the most recently processed packet for this flow. Updated on every packet; this is what drives idle-timeout expiry.

### Communication Details

7. **`src_port: u16`**
   - **Description**: Source port of the opening packet. For protocols with no real ports (ARP, ICMP, ICMPv6, undecoded GRE) this holds a synthetic value used only to keep flows distinct — see [Parsing](Parsing#known-limitations).

8. **`dst_port: u16`**
   - **Description**: Destination port of the opening packet. Same synthetic-value caveat as `src_port`.

### Packet Details

9. **`min_pkt: u32`**
   - **Description**: Smallest single-packet frame length seen in the flow, across both directions.

10. **`max_pkt: u32`**
    - **Description**: Largest single-packet frame length seen in the flow, across both directions.

### TTL (Time-to-Live) Fields

11. **`min_ttl: u8`**
    - **Description**: Smallest IPv4 TTL observed across the flow's packets. **Always `0` for IPv6 flows** — IPv6 hop limit is not currently mapped into this field (a long-standing, deliberately-preserved quirk, not a bug fix candidate without a schema discussion).

12. **`max_ttl: u8`**
    - **Description**: Largest IPv4 TTL observed. Same IPv6-always-`0` caveat as `min_ttl`.

### Traffic Details

13. **`in_pkts: u32`**
    - **Description**: Packets seen traveling in the *reverse* direction of the opening packet (i.e. replies, destination → source).

14. **`out_pkts: u32`**
    - **Description**: Packets seen traveling in the *same* direction as the opening packet (source → destination).

15. **`in_bytes: usize`**
    - **Description**: Byte total for `in_pkts`, same full-frame-length convention as `d_octets`.

16. **`out_bytes: usize`**
    - **Description**: Byte total for `out_pkts`, same full-frame-length convention as `d_octets`.

### TCP Flags Counters

Each counter increments once per packet where that flag bit was set, summed across both directions. All are `u32`. Meaningless (always `0`) for non-TCP flows.

- **`fin_cnt`**, **`syn_cnt`**, **`rst_cnt`**, **`psh_cnt`**, **`ack_cnt`**, **`urg_cnt`**, **`ece_cnt`**, **`cwr_cnt`**: standard TCP flag counters.
- **`ns_cnt`**: NS flag counter — deprecated per `RFC 3540`, kept for schema compatibility; expect `0` on virtually all real traffic.

### Protocol and Service Type

26. **`prot: u8`**
    - **Description**: IANA protocol number from the IP header (e.g. `6`=TCP, `17`=UDP, `1`=ICMP), not a friendly name. For ARP the convention is `4`; see [Parsing](Parsing#known-limitations) for the full list of non-IP-protocol conventions.

27. **`tos: u8`**
    - **Description**: Type-of-service byte, derived from the IPv4 DSCP field (or the top 6 bits of the IPv6 traffic class) at the time the flow opened. Reflects only the opening packet, not an aggregate across the flow.

### Capture Context

28. **`mid_stream: bool`**
    - **Description**: `true` if a TCP flow was opened without observing its SYN packet (capture started after the handshake). Always `false` for non-TCP protocols and for TCP flows whose SYN was seen. CSV output encodes this as `0`/`1`.
    - **Added in**: `fluereflow` 0.4.0. Prior versions dropped mid-stream TCP traffic entirely instead of flagging it — see [Parsing](Parsing#known-limitations).

## Format compatibility: NetFlow v5 and sFlow v5

This is a field-compatibility review, done ahead of locking `fluereflow` at `1.0.0` — the goal is confirming `FluereRecord` is a sane superset of what both wire formats need, so a *future* exporter is a straightforward encode rather than a schema redesign. No exporter exists yet; this is analysis only.

### NetFlow v5

Cisco NetFlow v5's fixed 48-byte flow record has a direct `FluereRecord` equivalent for every field except a handful that are fundamentally router-local concepts, not derivable from a passive packet capture at all:

| NetFlow v5 field | `FluereRecord` equivalent |
|---|---|
| `srcaddr` / `dstaddr` | `source` / `destination` |
| `dPkts` / `dOctets` | `d_pkts` / `d_octets` |
| `First` / `Last` (SysUptime ms) | `first` / `last` (absolute Unix epoch µs) — see note below |
| `srcport` / `dstport` | `src_port` / `dst_port` |
| `prot` | `prot` |
| `tos` | `tos` |
| `tcp_flags` (1 packed byte) | `fin_cnt`/`syn_cnt`/`rst_cnt`/`psh_cnt`/`ack_cnt`/`urg_cnt`/`ece_cnt`/`cwr_cnt`/`ns_cnt` (separate per-flag counters) — a superset, not a gap: v5 only records whether a flag was *ever* set across the flow (OR of all packets), `FluereRecord` keeps the actual count per flag |
| `nexthop`, `input`/`output` (SNMP ifIndex), `src_as`/`dst_as`, `src_mask`/`dst_mask` | **No equivalent — permanent limitation, not a gap to fix.** These require router/routing-table context (the next-hop address, SNMP interface indices, BGP AS numbers, route mask lengths) that doesn't exist anywhere in a passively captured packet. Any future NetFlow v5 exporter zero-fills these, matching how essentially every passive-capture-based flow tool handles this same limitation. |

**`first`/`last` unit conversion note:** `FluereRecord.first`/`.last` store absolute Unix epoch microseconds, not NetFlow v5's SysUptime-relative milliseconds — but this needs no `FluereRecord` change. `FluereHeader` already carries `sys_uptime: u32` and `unix_secs: u32` (the v5 packet-header fields these are relative to); a future exporter computes each record's v5 `First`/`Last` as `(first_or_last_usec / 1000).saturating_sub(process_start_ms)` at encode time, the same way any NetFlow v5 exporter has to compute this from whatever internal clock it uses. `FluereRecord` keeping the more precise absolute microsecond value is strictly more useful than storing the lossy relative-ms value directly.

**A pre-existing data-correctness note, adjacent to this review but not fixed here:** ARP flows hardcode `prot = 4` (IP-in-IP's actual IANA number) as a synthetic marker so ARP gets its own protocol bucket in flow-keying, not because ARP traffic is actually IP-in-IP (see `arp_record()` in `fluere/src/net/parser/fluereflows.rs`). This is a real, if minor, correctness wart in the exported `prot` field for ARP flows specifically, carried forward from before this review. Flagging it here so it isn't silently forgotten, but leaving the fix (and whether it's even worth breaking existing ARP-flow consumers over) as a deliberate follow-up decision, not bundled into the 1.0.0 format lock.

### sFlow v5

sFlow v5 has no comparable fixed flow-record struct to diff against — structurally, it's packet-header *sampling* (a copy of the raw captured frame's leading bytes, up to a configured length) plus separately-reported interface counter samples, not an aggregated per-flow record like NetFlow. `FluereRecord` needs no changes to support a future sFlow exporter, because sFlow doesn't consume anything shaped like `FluereRecord` in the first place — it needs raw frame bytes, which are a capture-time concern, not a flow-aggregate concern. This is purely an expectations-setting note, not a schema gap.

### Conclusion

`FluereRecord` as currently shaped is `1.0.0`-ready. No field additions or renames are needed for either target format — the only gaps are the NetFlow-v5-specific router-local fields above, which are a permanent, documented limitation rather than something a schema change could fix.
