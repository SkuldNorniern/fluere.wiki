# Fluere

Fluere is a cross-platform packet capture and network flow analysis engine
written in Rust. It turns live traffic or a pcap file into FluereFlow, its own
bidirectional flow representation.

FluereFlow is not NetFlow. Fluere is not a NetFlow collector or exporter. The
model is shaped around what a passive capture can actually observe, which means
it records things NetFlow has no field for: the VLAN or tunnel a flow arrived
on, whether a capture started partway through a connection, how much of each
packet the snaplen let through, and the endpoints a connection moved between.

```text
Live interface                  pcap file
      |                             |
      +--------------+--------------+
                     |
                     v
                  paccel                 packet decode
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
              FluereFlow::Flow
                  /       \
                 v         v
               CSV       Plugins
```

## Where to start

- [Installation](Installation) for prerequisites and packages.
- [Usage](Usage) for the commands and their options.
- [Format](Format) for what a flow record contains and what each field means.
- [Configuration](Configuration) for the config file and where it lives.
- [Parsing](Parsing) for protocol coverage and known limitations.
- [Plugins](Plugins-(Beta)) for writing something that consumes flows.
- [Architecture](Architecture) for how a packet becomes a flow record.
- [Migrating from 0.7](Migrating-from-0.7) if you have scripts or plugins
  built against an earlier release.

## What it does

Captures from an interface or reads a pcap file, and writes flow records as CSV
or hands them to plugins.

A flow is one conversation. Fluere keys it on the addresses, ports and protocol
of the first packet it saw, plus the VLAN and tunnel that carried it. That last
part matters more than it sounds: separate VLANs and tunnels reuse the same
private address ranges, so keying on addresses alone puts unrelated traffic in
one record.

Stateful protocol handling is part of the engine rather than bolted on. A
fragmented datagram stays one flow even though only its first fragment carries
ports. A QUIC connection that migrates to a new address stays one flow, because
its Connection ID says which connection it belongs to.

## Support

Fluere is open source under Apache-2.0. Report problems at
[the issue tracker](https://github.com/SkuldNorniern/fluere/issues), and see
[Troubleshooting](Troubleshooting) first for the common ones.
