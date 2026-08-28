# Parsing

Decoding is [paccel](https://github.com/SkuldNorniern/paccel)'s job, a parser
written for this. Nothing in the flow-key or flow-record path goes through
`pnet` any more.

## Coverage

Link layer: Ethernet, VLAN/QinQ, Linux cooked capture (SLL/SLL2), 802.11+radiotap, raw IP.
Network: IPv4, IPv6 (+ extension headers), ARP.
Transport: TCP, UDP, ICMP, ICMPv6, IGMP, SCTP, GRE, AH, ESP, L2TP.
Tunnels (decoded recursively — the inner flow is what gets recorded): GRE, VXLAN, GENEVE, MPLS, IP-in-IP.
Application-layer classification (used for traffic hinting, not full flow fields): DNS, DHCP, DHCPv6, NTP, TLS (SNI/ALPN), HTTP/1.x, QUIC, WireGuard, OpenVPN, TFTP, SIP, RTP, RADIUS, SNMP (v1/v2c/v3), DNP3, BGP, CoAP, LDAP (messageID + operation type only), NNTP, MQTT, Modbus/TCP, Kerberos (UDP and TCP, message type only).

## Link types

Fluere reads the link-layer type from the capture (`pcap::Capture::get_datalink()`)
rather than assuming Ethernet, which is what makes non-Ethernet captures work:
the Linux "any" interface (SLL), and raw-IP captures, common on VPN and tunnel
interfaces. Both the modern `LINKTYPE_RAW` (101) and the legacy BSD `DLT_RAW`
(12) numbering are recognised.

## How the parse reaches the flow record

A flow opens on the first packet fluere sees, with no captured SYN required.
When no SYN was observed, `start_state` says `midstream`. See
[Format](Format#capture-context).

Byte counts use the frame's wire length, including link-layer and tunnel
framing. Not the IP payload alone, and not the truncated length when a short
snaplen cut the packet short.

Protocols without transport ports no longer borrow the port fields. ICMP reports
`icmp_type` and `icmp_code`, IPsec reports `spi`, an undecoded GRE tunnel reports
`gre_protocol`, and ARP reports none of them. Each has a column of its own. See
[Format](Format#endpoints).

Flow identity takes in more than the 5-tuple: the VLAN tag, the tunnel and its
identifier, the GRE key, the MPLS label, the PPPoE session and the IPsec SPI.
Separate segments routinely reuse the same private addresses, so keying on
addresses alone puts unrelated traffic in one record.

Fragments are attributed to their datagram. Only the first fragment carries the
transport header; later fragments join the flow it opened rather than forming a
portless one of their own. This works the same in both address families: IPv4
keys on the IP header's identification, IPv6 on its fragment extension header. A
datagram is identified by the VLAN and tunnel it arrived on as well as its
addresses, so two tenants reusing an identification keep their own fragments. A
datagram with no ports at all, such as a large ping, stays one flow rather than
having ports invented for the fragments that follow.

## What is decoded but not recorded

The application protocols listed above are classified, not recorded. They feed
protocol hinting inside the parser and have no flow record fields yet. See
[Format](Format) for what actually comes out.

A protocol that is not listed at all still produces a correct flow through the
generic TCP and UDP paths: addresses, ports, protocol number and byte counts.
What it loses is protocol-specific detail.
