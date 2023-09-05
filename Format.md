# What is a FluereFlow
FluereFlow represents a record of a network communication or transaction between two IP addresses that is inspired by the Cisco NetFlow format. 
Each instance of `FluereRecord` contains detailed information about a specific network transaction, including details about the source and destination, various counters related to the type and quantity of packets exchanged, and other metadata concerning the transaction.

#### Fields

1. **`source: IpAddr`**
   - **Description**: The IP address where the communication originates.
   - **Type**: `IpAddr` (IP Address either IPv4 or IPv6).

2. **`destination: IpAddr`**
   - **Description**: The IP address where the communication is intended to reach.
   - **Type**: `IpAddr` (IP Address either IPv4 or IPv6).

3. **`d_pkts: u32`**
   - **Description**: The total number of packets sent during the communication.
   - **Type**: `u32` (32-bit unsigned integer).

4. **`d_octets: usize`**
   - **Description**: The total number of octets (bytes) transferred during the communication.
   - **Type**: `usize` (unsigned size type, usually used for indexing and counting).

5. **`first: u64`**
   - **Description**: The timestamp of the first packet in the communication (perhaps in microseconds since the epoch).
   - **Type**: `u64` (64-bit unsigned integer).

6. **`last: u64`**
   - **Description**: The timestamp of the last packet in the communication (perhaps in microseconds since the epoch).
   - **Type**: `u64` (64-bit unsigned integer).

7. **`src_port: u16`**
   - **Description**: The source port used in the communication.
   - **Type**: `u16` (16-bit unsigned integer).

8. **`dst_port: u16`**
   - **Description**: The destination port used in the communication.
   - **Type**: `u16` (16-bit unsigned integer).

9. **`min_pkt: u32`**
   - **Description**: The size of the smallest packet transmitted during the communication.
   - **Type**: `u32` (32-bit unsigned integer).

10. **`max_pkt: u32`**
    - **Description**: The size of the largest packet transmitted during the communication.
    - **Type**: `u32` (32-bit unsigned integer).

11. **`min_ttl: u8`**
    - **Description**: The minimum time-to-live (TTL) value observed among the packets.
    - **Type**: `u8` (8-bit unsigned integer).

12. **`max_ttl: u8`**
    - **Description**: The maximum time-to-live (TTL) value observed among the packets.
    - **Type**: `u8` (8-bit unsigned integer).

13. **`in_pkts: u32`**
    - **Description**: The number of incoming packets.
    - **Type**: `u32` (32-bit unsigned integer).

14. **`out_pkts: u32`**
    - **Description**: The number of outgoing packets.
    - **Type**: `u32` (32-bit unsigned integer).

15. **`in_bytes: usize`**
    - **Description**: The total number of incoming bytes.
    - **Type**: `usize` (unsigned size type).

16. **`out_bytes: usize`**
    - **Description**: The total number of outgoing bytes.
    - **Type**: `usize` (unsigned size type).

The following fields represent counters for specific TCP flags encountered during the communication. All of them are of type `u32` (32-bit unsigned integer):

17. **`fin_cnt: u32`**: The number of packets with the FIN flag set.
18. **`syn_cnt: u32`**: The number of packets with the SYN flag set.
19. **`rst_cnt: u32`**: The number of packets with the RST flag set.
20. **`psh_cnt: u32`**: The number of packets with the PSH flag set.
21. **`ack_cnt: u32`**: The number of packets with the ACK flag set.
22. **`urg_cnt: u32`**: The number of packets with the URG flag set.
23. **`ece_cnt: u32`**: The number of packets with the ECE flag set.
24. **`cwr_cnt: u32`**: The number of packets with the CWR flag set.
25. **`ns_cnt: u32`**: The number of packets with the NS flag set. (Deprecated by `RFC 3540` moved to Historic state)

Finally, we have two fields representing the protocol and the type of service of the communication:

26. **`prot: u8`**
    - **Description**: The protocol number representing the communication protocol (e.g., TCP, UDP).
    - **Type**: `u8` (8-bit unsigned integer).

27. **`tos: u8`**
    - **Description**: The type of service value for the communication, typically used for QoS (Quality of Service) classification.
    - **Type**: `u8` (8-bit unsigned integer).