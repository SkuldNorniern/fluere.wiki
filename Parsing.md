# Packet Parsing

Fluere's packet parser is built on [paccel](https://github.com/SkuldNorniern/paccel), an in-house Rust packet parser. As of mid-2026, Fluere no longer depends on `pnet` for packet parsing — the entire flow-key and flow-record extraction path runs through paccel.

## Protocol coverage

Link layer: Ethernet, VLAN/QinQ, Linux cooked capture (SLL/SLL2), 802.11+radiotap, raw IP.
Network: IPv4, IPv6 (+ extension headers), ARP.
Transport: TCP, UDP, ICMP, ICMPv6, IGMP, SCTP, GRE, AH, ESP, L2TP.
Tunnels (decoded recursively — the inner flow is what gets recorded): GRE, VXLAN, GENEVE, MPLS, IP-in-IP.
Application-layer classification (used for traffic hinting, not full flow fields): DNS, DHCP, DHCPv6, NTP, TLS (SNI/ALPN), HTTP/1.x, QUIC, WireGuard, OpenVPN, TFTP, SIP, RTP, RADIUS, SNMP (v1/v2c/v3), DNP3, BGP, CoAP, LDAP (messageID + operation type only), NNTP, MQTT, Modbus/TCP, Kerberos (UDP and TCP, message type only).

## Capture linktype

Fluere reads the actual link-layer type from the pcap file / live capture (`pcap::Capture::get_datalink()`) and passes it to the parser, instead of assuming Ethernet. This matters for non-Ethernet captures — Linux "any" interface (SLL), and raw-IP captures (common on VPN/tunnel interfaces). Both the modern `LINKTYPE_RAW` (101) and the legacy BSD `DLT_RAW` (12) numbering are recognized.

## Known limitations

- **TCP flows do not require a captured SYN to open.** A flow opens on the first packet it sees; if no SYN was observed, `start_state` is `midstream`. See [Format](Format#capture-context).
- **Byte counts use the frame's wire length**, including link-layer and any tunnel encapsulation overhead. Not the IP payload alone, and not the truncated length when a short snaplen cut the packet short.
- **Protocols without ports no longer borrow the port fields.** ICMP reports `icmp_type`/`icmp_code`, IPsec reports `spi`, an undecoded GRE tunnel reports `gre_protocol`, and ARP reports none of them. Each has a column of its own. See [Format](Format#endpoints).
- **Flows are separated by more than the 5-tuple.** VLAN tag, tunnel and its identifier, GRE key, MPLS label, PPPoE session and IPsec SPI are all part of flow identity, because separate segments routinely reuse the same private addresses.
- **Fragments are attributed to their datagram.** Only the first fragment carries the transport header; later fragments join the flow it opened instead of forming a portless one of their own. This covers both address families: IPv4 keys on the IP header's identification, IPv6 on its fragment extension header. A datagram is identified by the VLAN and tunnel it arrived on as well as its addresses, so two tenants reusing an identification keep their own fragments. A datagram with no ports at all, such as a large ping, stays one flow rather than having ports invented for the fragments that follow.
- **Application-layer fields listed above are classification only.** They inform `UdpAppHint`-style tagging inside the parser but are not yet exposed as flow record fields. See [Format](Format) for what's actually recorded.
- Any protocol not listed above is still counted correctly as a flow (IP/port/protocol/bytes) via generic TCP/UDP handling, just without protocol-specific detail — no known unsupported protocols are currently tracked as gaps.
