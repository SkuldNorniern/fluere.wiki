# Architecture

How a packet becomes a flow record, and why the pieces are split where they
are. This is for people modifying Fluere or diagnosing output they did not
expect. To read the CSV, [Format](Format) is enough on its own.

## Reading a capture

Live capture, the TUI, pcap conversion and raw pcap writing all read packets
through one function that says which of four things happened: a packet, a
timeout with nothing in it, end of file, or a failure the capture cannot
continue past.

They used to each interpret libpcap's `Result` themselves, and each did it
differently. Live capture retried on every error, so a permanent failure became
a busy loop and `--duration` was only checked after a packet arrived, meaning an
idle interface ran forever. Raw pcap writing treated a routine timeout as fatal.
Conversion treated a read failure as end of file, so a damaged capture produced
partial output and reported success.

Both stop conditions, the duration and a key press in the TUI, are checked
before the read rather than after it.

## The path a packet takes

```text
Live interface                  pcap file
      |                             |
      +--------------+--------------+
                     |
                     v
                  paccel                 decode
                     |
                     v
            PacketObservation            one decode per packet
                     |
                     +----------- ParserState
                     |               fragment reassembly
                     |               QUIC connection identity
                     v
                FlowEngine               keying, aggregation, expiry
                     |
                     v
                    Flow
                  /       \
                 v         v
               CSV       Plugins
```

Live capture and pcap conversion share everything from `paccel` down. The
difference is only where packets come from and when the run ends, which is why
a bug reproduced against a pcap is a bug in the live path too.

## Decoding

Fluere does not parse packets itself. [paccel](https://github.com/SkuldNorniern/paccel)
does, and returns a nest of parsed layers: an outer IP header, a tunnel, an
inner IP header, a transport header. Fluere walks to the innermost layer,
because a flow describes the traffic inside a tunnel, not the tunnel carrying
it. What the tunnel was is kept separately, in the key.

Coverage and its limits are in [Parsing](Parsing).

## PacketObservation

Every packet is decoded exactly once, into a `PacketObservation`: the flow key,
the reverse key, timestamps, lengths, TCP flags, TTL, DSCP, and where the packet
arrived from. Everything downstream reads that struct.

The alternative, where the engine reaches back into the parsed layers as it
needs them, is how the counting bugs in earlier versions happened: two code
paths disagreeing about what a packet was.

## ParserState

Most decoding is per-packet. Two things are not, and they live in `ParserState`,
which persists across a capture:

**Fragments.** Only a datagram's first fragment carries the transport header,
so later fragments have no ports to key on. Fluere remembers what the first
fragment said, by address pair and identification, and applies it to the rest.
Both IPv4 and IPv6, with the identification widened to fit IPv6's 32 bits.

**QUIC identity.** QUIC connections survive a change of address: a client
moving from Wi-Fi to cellular keeps the connection and changes its 5-tuple.
Fluere maps the Connection ID to the flow that opened with it, so the migrated
traffic joins that flow instead of starting a new one. Where it moved to is
recorded in `paths`.

## FlowEngine

The engine owns the active flows. It has one entry point: `accept`, which takes
an observation and returns any flows that finished because of it.

### Keying

A `Key` is what identifies a conversation: addresses, protocol, typed endpoints,
plus the VLAN and encapsulation the traffic arrived on. A `FlowRecord` is what
was measured. Nothing appears in both, so no field can be updated by a packet
and also decide which flow that packet belongs to.

Endpoints are a typed enum rather than two port fields, because protocols
without ports used to borrow them: ICMP put type and code there, IPsec split its
SPI across them. Now each has its own variant and its own column.

Traffic with no IP protocol number is keyed on its EtherType for the same
reason. ARP was keyed as IP protocol 4, IANA's number for IP-in-IP, purely as a
marker, which meant the two shared a key whenever they shared addresses.

Traffic that shares addresses and ports but arrived on a different VLAN, tunnel,
GRE key, MPLS label, PPPoE session or IPsec association is a different flow.
Separate segments reuse the same private ranges, so keying on addresses alone
merges unrelated tenants.

### Direction

A flow's first packet defines forward. Its reverse key is computed once, at
observation time, and a packet matching either key belongs to the flow. Every
counter is kept per direction, and totals are derived on read rather than
stored, so a total cannot drift from the directions it sums.

### Expiry

Flows leave the engine in one of four ways: both directions sent a FIN, a RST
arrived, the idle timeout passed, or the capture ended.

The idle timeout is a deferred re-check rather than a scan. A flow is queued
into a time bucket when it opens, one bucket being the idle timeout capped at a
second, and only ever re-queued by a sweep that finds it still alive. Packets do
no expiry bookkeeping at all, so a busy flow receiving a million packets touches
the queue no more often than an idle one.
A sweep that finds a flow was touched since queueing pushes it to its real
deadline instead of expiring it.

Earlier versions queued per packet, which grew the structure with traffic rather
than with flow count. On a 400k-packet capture that was the difference between
121 MB and 9.2 MB.

The engine's clock is the latest packet time it has seen, not the current
packet's. Merged captures and multi-queue interfaces deliver out of order, and a
packet from further ahead would otherwise expire a flow whose own next packet
has simply not been handed over yet. That flow's later packets would then open a
second flow. Expiry runs against the latest time seen, held back by an allowance
for lateness: one second, or half the idle timeout when that is shorter.

Skew larger than the allowance can still expire a flow early. Holding expiry
back further than the timeout would mean the timeout no longer says when a flow
ends, so this is where the line is. Sort a capture by timestamp if it is that
badly ordered.

A single FIN is a half-close: the other direction may still be sending, and that
traffic is part of the same conversation. Only both closing, or a reset, ends
the flow early.

## Ownership

There is no `Arc`, `Mutex`, or `Box<dyn>` in the flow path. The engine is owned
by one task and finished flows are moved out of it by value; plugins receive
flows over a channel. Flow records are `Copy`, which is why `paths` is a
fixed-size array rather than a `Vec`. The endpoint list is capped at four;
`path_count` keeps counting past the cap.

## Plugins

Plugins run behind a runtime abstraction: today a Lua runtime, with the shape in
place for WASM without changing the plugin-facing side. They receive flows
through a queue of 1024, and a full queue drops the flow rather than waiting.
Blocking there backs up into the packet loop, and a kernel with nowhere to put
packets discards them, which loses data for every consumer instead of one
plugin's copy. Dropped flows are counted and reported at shutdown.

A plugin that errors is reported and skipped rather than ending the run: losing
a capture to a bad plugin script is worse than losing the plugin.

Plugins are trusted code. They run in this process with its permissions, and
there is no sandbox.

Shutdown drains the engine first, then closes the plugin channel and waits, so
plugins see every flow including those still open when the capture ended.

See [Plugins](Plugins-(Beta)).

## Crates

| Crate | Contains |
|---|---|
| `fluere` | CLI, capture and conversion, the flow engine, exporters |
| `fluereflow` | The record model: `Key`, `FlowRecord`, `Flow`, and their types |
| `fluere-plugin` | Plugin runtimes, loading, and the plugin-facing API |
| `fluere-config` | Config discovery and parsing, Tavra and TOML |

`fluereflow` is the crate to depend on for reading Fluere output in Rust. It
does not pull in pcap.
