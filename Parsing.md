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

- **TCP flows no longer require a captured SYN to open** (fixed in `fluereflow` 0.4.0, matching NetFlow v9/IPFIX/sFlow behavior). A flow opens on the first packet of a 5-tuple; if no SYN was observed for it, the record is flagged `mid_stream: true` — see [Format](Format#capture-context).
- **Byte counts include full captured frame length**, including link-layer and any tunnel encapsulation overhead — not just the IP payload.
- **ARP, ICMP, ICMPv6, and undecoded-GRE flows use synthetic port numbers** for flow-key differentiation (e.g. ICMPv6 type/code as pseudo src/dst port) since these protocols have no real ports. This is intentional, not a bug.
- **Application-layer fields listed above are classification only** — they inform `UdpAppHint`-style tagging inside the parser but are not yet exposed as FluereRecord columns. See [Format](Format) for what's actually recorded.
- Any protocol not listed above is still counted correctly as a flow (IP/port/protocol/bytes) via generic TCP/UDP handling, just without protocol-specific detail — no known unsupported protocols are currently tracked as gaps.
