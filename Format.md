# Understanding FluereFlow

FluereFlow is a record of one network conversation: when it happened, what each
direction carried, and how much of it the capture actually saw.

Two things about the shape will save you confusion later.

A flow is identified by its key and measured by its record. Addresses, ports,
protocol, VLAN and tunnel say which conversation this is. Counters, timestamps
and sizes say what it did. Nothing appears in both.

Totals are derived rather than stored. `packets` and `frame_octets` add the two
directions on demand, so there is no stored total to drift out of step with the
per-direction counts.

## What identifies a flow

A flow is keyed by the addresses, ports and protocol of whichever packet fluere
saw first for that conversation, plus the VLAN and tunnel it arrived on.

`source`/`destination`/`src_port`/`dst_port` always reflect that opening
packet's direction, not necessarily "client" and "server". The `fwd_*` fields
are the direction of that opening packet; `rev_*` is the other one.

Traffic that shares addresses and ports but arrived on a different VLAN, tunnel,
GRE key, MPLS label, PPPoE session or IPsec association is a different flow.
Separate segments reuse the same private ranges all the time, so keying on
addresses alone would put two tenants' traffic in one record.

## Fields

### Identity

| Field | Description |
|---|---|
| `source` | Address of the endpoint that sent the opening packet. IPv4 or IPv6. |
| `destination` | The other endpoint. |
| `ip_version` | `4` or `6`. Empty for traffic that is not IP. ARP addresses are IPv4 addresses, so reading the family off them used to say 4 for a packet with no IP header at all. |
| `protocol` | Readable name: `tcp`, `udp`, `icmp`, `icmpv6`, `sctp`, `esp`, `ah`, `gre`, `arp`, and so on. Empty for protocols with no well-known name. |
| `prot` | IANA protocol number. Empty for traffic that has no IP protocol number; see the ARP note below. |
| `ethertype` | EtherType, as `0x0806`. Populated only for traffic that is not IP, which is also what identifies such a flow; the address family already says it otherwise. |

### Endpoints

Only protocols that genuinely have transport ports use the port columns. Every
protocol that used to borrow them now has a column of its own, so a value never
means one thing in one row and something else in the next.

| Field | Populated for | Description |
|---|---|---|
| `src_port` / `dst_port` | TCP, UDP, SCTP | Real transport ports. |
| `icmp_type` / `icmp_code` | ICMP, ICMPv6 | Type and code of the flow's first packet. For an echo exchange that is the request. |
| `spi` | ESP, AH | IPsec security parameter index, as `0xdeadbeef`. Identifies the association. |
| `gre_protocol` | GRE | Protocol type the tunnel carried, when its inner flow could not be decoded. |

An ICMP echo request and its reply are the two directions of one flow. Type and
code identify the direction rather than an endpoint, so they are reported as a
measurement instead of being used to key the flow.

IPsec associations are one-way by design: each direction of a tunnel has its own
SPI and is therefore its own flow.

### Counters

| Field | Description |
|---|---|
| `packets` | Packets in both directions. Equals `fwd_packets + rev_packets`. |
| `frame_octets` | Bytes in both directions, at wire length. Equals `fwd_octets + rev_octets`. |
| `captured_octets` | Bytes the capture actually kept. Lower than `frame_octets` when a short snaplen cut packets. |
| `truncated` | `1` if any packet in the flow was cut by the snaplen, `0` otherwise. |
| `fwd_packets` / `rev_packets` | Packets in the opening packet's direction, and the other. |
| `fwd_octets` / `rev_octets` | Bytes for the same. |

Each packet contributes its wire length: link-layer header, IP and transport
headers, and payload, including any tunnel framing. Not the IP payload alone.

The wire length is used even when a short snaplen truncated the packet, so byte
counts describe the traffic rather than the capture. See `truncated` below.

### Time

| Field | Description |
|---|---|
| `first` | Nanoseconds since the Unix epoch, of the packet that opened the flow. |
| `last` | Same, for the most recent packet. This drives idle-timeout expiry. |
| `duration` | `last - first`, in nanoseconds. |

Timestamps are nanoseconds. libpcap resolves microseconds, so the last three
digits are zero for a pcap source; the record notes which resolution the source
actually had.

### Packet sizes

| Field | Description |
|---|---|
| `fwd_min_pkt` / `fwd_max_pkt` | Smallest and largest single frame in the opening direction. |
| `rev_min_pkt` / `rev_max_pkt` | Same for the other direction. |

Per direction, because a flow of small requests and large responses reports one
blurred range otherwise. Empty when that direction carried no packets, because a
range with nothing behind it has no meaningful minimum.

### TTL

| Field | Description |
|---|---|
| `min_ttl` / `max_ttl` | Smallest and largest TTL observed across the flow. |

IPv6 calls the same octet the hop limit, and it is reported here too. Earlier
versions recorded `0` for every IPv6 flow, which read as a genuine measurement.

### TCP flag counters

`fin_cnt`, `syn_cnt`, `rst_cnt`, `psh_cnt`, `ack_cnt`, `urg_cnt`, `ece_cnt`,
`cwr_cnt`, `ns_cnt`: how many packets carried each flag, summed across both
directions. `0` for non-TCP flows.

`ns_cnt` is deprecated per RFC 3540; expect `0` on real traffic.

The record tracks these per direction internally, so a one-sided reset storm
is distinguishable; the CSV reports the conversation total.

### Differentiated services

| Field | Description |
|---|---|
| `dscp` | Differentiated services code point, six bits, from the opening packet. Empty for traffic with no IP header. |
| `ecn` | Explicit congestion notification, two bits, from the opening packet. Empty on the same terms. |

These replace the earlier `tos` column, which was `dscp << 2`. Same information,
shifted, with the ECN bits thrown away.

Empty means no IP header to read them from, which is not the same as a code
point of 0. A tunnel whose payload could not be decoded is keyed on its own
outer header, so it reports that header's values.

### Capture context

| Field | Description |
|---|---|
| `start_state` | `synobserved`: a TCP handshake was seen. `midstream`: a TCP flow whose opening packets were never captured. `notapplicable`: a protocol with no handshake to miss. |
| `end_reason` | `fin` (both directions closed), `rst`, `idletimeout`, `activetimeout`, `captureend`. |

`start_state` replaces the earlier `mid_stream` boolean, which could not tell
"the capture started partway through a connection" apart from "this protocol has
no handshake". Both were `false`, which read as "the handshake was seen".

A TCP flow ends once both directions have sent a FIN, or on a RST, or on the idle
timeout. A single FIN is a half-close: the other side may still be sending, and
that traffic belongs to the same conversation.

### Where the flow was seen

| Field | Description |
|---|---|
| `path_count` | How many endpoints the flow arrived from. `1` means it never moved. |
| `paths` | Endpoints beyond the one the key names, semicolon-separated as `direction:address:port`, e.g. `rev:203.0.113.77:60000`. Direction is `fwd` or `rev`, saying which side moved. Empty when the flow never moved. |

A flow's key names where it opened. Traffic can continue from somewhere else and
still belong to the same flow: a QUIC connection migrates when its client
changes network, and a NAT rebinding moves the port beneath it. These say where
it went, and which side moved.

The list holds four endpoints. `path_count` keeps counting past that, and past
the fourth it counts moves rather than distinct endpoints: a flow alternating
between two endpoints that are not in the list has nothing to be compared
against, so each alternation counts again. Settling on one endpoint counts once.
Up to four moves the count and the list agree exactly.

A connection is only followed within the VLAN and tunnel it opened on. A
Connection ID says which connection a packet belongs to, not which segment it is
on, and two tenants can carry the same ID — through a replayed capture, or a
mirror that sees both copies of one connection. Following it across the boundary
would merge their traffic, which is what keying on the segment exists to
prevent. Traffic bearing a known ID on a different segment is its own flow.

### What separated this flow

| Field | Description |
|---|---|
| `vlan` | VLAN tags, outermost first, dot-separated (`100`, or `10.20` for QinQ). Empty when untagged. |
| `encap` | Tunnel kind: `vxlan`, `geneve`, `gre`, `mpls`, `pppoe`, `ipinip`. Empty when not tunnelled. |
| `tunnel_id` | VXLAN/Geneve VNI, GRE key, MPLS label, or PPPoE session. Empty when the tunnel has no such field. |
| `tunnel_endpoints` | The tunnel's own addresses, as `outer_src->outer_dst`. Empty for encapsulations that sit below IP and have none. |

These are what keep two tenants apart when their inner addresses and ports are
identical. Without them such traffic would share one record.

## Notes

### Traffic with no IP protocol number

ARP used to report `prot = 4`, IANA's number for IP-in-IP, purely as a marker to
give it its own flow bucket. It now reports `protocol = arp`, an empty `prot`,
and `ethertype = 0x0806`, and the EtherType is what the flow is keyed on — so an
ARP flow and a real IP-in-IP flow between the same pair of addresses no longer
share a record.

The same holds for any frame whose EtherType fluere does not recognise: `prot`
is empty and `ethertype` names it. Earlier versions filled `prot` with the low
byte of the EtherType, which occasionally landed on a real protocol number and
printed a `protocol` name to match.

### Byte counts and truncation

`frame_octets` is the wire length and does not shrink when a short snaplen cuts
a packet, because the wire length is in the capture header either way.
`captured_octets` is what was actually stored, and `truncated` says whether the
two differ for any packet in the flow.

Both are what a capture with `--snaplen` set produces, and they are the pair to
check before trusting payload-derived analysis of such a capture.

### What is not recorded

Router-local concepts have no equivalent and cannot be derived from a passive
capture: next-hop address, SNMP interface indices, BGP AS numbers, route mask
lengths. Any future NetFlow-style exporter would zero-fill these, as passive
tools generally do.

Application-layer protocols are decoded by paccel but not yet recorded as flow
fields. See [Parsing](Parsing).
