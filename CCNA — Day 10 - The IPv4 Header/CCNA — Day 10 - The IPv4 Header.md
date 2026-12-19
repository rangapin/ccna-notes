# The IPv4 Header

An IPv4 packet consists of a Layer 3 header and a payload (normally a transport-layer segment or datagram). The header contains the information routers and hosts need to deliver the packet.

## 1. IPv4 header fields

| Field | Size | Purpose |
| --- | ---: | --- |
| Version | 4 bits | IP version (4 for IPv4, 6 for IPv6) |
| IHL (Internet Header Length) | 4 bits | Header length in 4-byte words |
| DSCP (Differentiated Services Code Point) | 6 bits | Marks traffic for QoS treatment |
| ECN (Explicit Congestion Notification) | 2 bits | Signals congestion without requiring packet drops |
| Total Length | 16 bits | Entire packet length, in bytes |
| Identification | 16 bits | Associates fragments of the same original packet |
| Flags | 3 bits | Controls and identifies fragmentation |
| Fragment Offset | 13 bits | Position of a fragment within the original payload |
| TTL (Time To Live) | 8 bits | Limits how many routed hops a packet can traverse |
| Protocol | 8 bits | Identifies the encapsulated protocol |
| Header Checksum | 16 bits | Detects errors in the IPv4 header |
| Source IP Address | 32 bits | Sender's IPv4 address |
| Destination IP Address | 32 bits | Intended destination's IPv4 address |
| Options and padding | 0–320 bits | Optional extra header information |

IPv4's Version field is always `0100` in binary (4); IPv6 uses `0110` (6).

## 2. Header length vs total length

The IHL value counts 4-byte (32-bit) words, not bytes.

- Minimum IHL = 5 → 20-byte header.
- Maximum IHL = 15 → 60-byte header.
- IHL greater than 5 means the header contains options/padding.

Total Length counts the entire IPv4 packet in bytes, including the header. Its theoretical range is 20–65,535 bytes.

For example, IHL 5 and Total Length 1500 mean a 20-byte header and a 1480-byte payload.

## 3. Traffic marking and congestion

**QoS (Quality of Service)** uses the DSCP field to classify traffic for different treatment. For example, delay-sensitive voice traffic may receive higher priority than background downloads.

**ECN** allows compatible routers and endpoints to signal congestion without necessarily dropping packets. It requires support from endpoints and the network path.

DSCP and ECN together occupy one byte, often called the Differentiated Services field.

## 4. Fragmentation

The **MTU (Maximum Transmission Unit)** is the largest IP packet a link can carry without fragmentation. A standard Ethernet IP MTU is 1500 bytes.

If an IPv4 packet exceeds the outgoing link's MTU, it may be split into smaller packets called fragments, provided fragmentation is permitted.

Each fragment has its own IPv4 header. The destination host reassembles the original packet using these fields:

- **Identification:** Same value for fragments of one original packet.
- **Fragment Offset:** Position of the fragment's payload, measured in 8-byte units.
- **Flags:** Whether fragmentation is permitted and whether more fragments follow.

| Flag bit (course numbering) | Meaning |
| --- | --- |
| 0 — Reserved | Always 0 |
| 1 — DF (Don't Fragment) | 1 prohibits fragmentation |
| 2 — MF (More Fragments) | 1 indicates more fragments; 0 for the final fragment or an unfragmented packet |

An unfragmented packet has MF = 0 and Fragment Offset = 0.

### Example: 3000-byte IPv4 packet

A packet with a 20-byte header has 2980 bytes of payload. On a 1500-byte MTU link, a non-final fragment can carry 1480 bytes of payload.

| Fragment | Payload | Total Length | Offset | MF |
| --- | ---: | ---: | ---: | ---: |
| 1 | 1480 | 1500 | 0 | 1 |
| 2 | 1480 | 1500 | 185 | 1 |
| 3 | 20 | 40 | 370 | 0 |

The second fragment starts 1480 bytes into the original payload, so its offset is 1480 ÷ 8 = 185. All three use the same Identification value.

If DF is set and a router cannot forward the packet without fragmentation, the router drops it and normally sends an ICMP fragmentation-needed message.

## 5. Time To Live (TTL)

TTL prevents packets from circulating indefinitely in routing loops.

Each forwarding router decreases TTL by one. If it reaches 0, the router drops the packet and normally sends an ICMP Time Exceeded message.

A packet arriving at a forwarding router with TTL 1 is therefore dropped, not forwarded with TTL 0.

The recommended initial TTL in the lecture is 64; actual initial values vary with the operating system.

## 6. Protocol numbers and checksum

The **Protocol** field tells the receiver what to process after the IPv4 header.

| Protocol | Number |
| --- | ---: |
| ICMP | 1 |
| TCP | 6 |
| UDP | 17 |
| OSPF | 89 |

These are IP protocol numbers, not TCP/UDP port numbers or Ethernet EtherTypes.

The IPv4 **Header Checksum** covers only the IPv4 header, not its payload. A router verifies it and updates it when changing header fields, such as TTL. If the checksum is invalid, the packet is discarded.

TCP and UDP have their own checksum fields for detecting errors in their data (the UDP checksum is optional in IPv4).

## 7. Observe packets in practice

Cisco IOS can generate larger pings to demonstrate fragmentation:

```cisco
R1# ping 192.168.1.2
R1# ping 192.168.1.2 size 10000
R1# ping 192.168.1.2 size 10000 df-bit
```

On an ordinary 1500-byte MTU link, the large ping can require fragmentation; adding DF prevents it. The exact options and behaviour depend on IOS/platform support.

In Wireshark, expand Internet Protocol Version 4 to inspect Total Length, Identification, Flags, Fragment Offset, TTL, Protocol and addresses. Fragments of one packet share an Identification value; their offsets show their position in the original payload.
