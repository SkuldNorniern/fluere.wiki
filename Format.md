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
