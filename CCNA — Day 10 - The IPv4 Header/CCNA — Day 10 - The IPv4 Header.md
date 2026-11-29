# Day 10 — The IPv4 Header

## IPv4 Header Fields

| Field | Bits | Purpose |
| --- | ---: | --- |
| Version | 4 | IPv4 uses `4` (`0100`) |
| Internet Header Length (IHL) | 4 | Counts four-byte units. Values 5–15 give header lengths of 20–60 bytes. |
| Differentiated Services Code Point (DSCP) | 6 | Marks traffic for Quality of Service (QoS) |
| Explicit Congestion Notification (ECN) | 2 | Signals congestion without dropping packets when supported |
| Total Length | 16 | Header plus payload in bytes, up to 65,535 |
| Identification | 16 | Associates fragments of the same original packet |
| Flags | 3 | Reserved, Don't Fragment (DF) and More Fragments (MF) |
| Fragment Offset | 13 | Position in the original payload, in eight-byte units |
| Time To Live (TTL) | 8 | Routers decrement TTL and discard expired packets |
| Protocol | 8 | Identifies the encapsulated protocol |
| Header Checksum | 16 | Checks the IPv4 header. Routers update it after changing TTL. |
| Source and destination | 32 each | IPv4 addresses of the sender and intended receiver |
| Options and padding | 0–320 | Optional fields padded to a four-byte boundary |

Common IP protocol numbers are **ICMP 1, TCP 6, UDP 17 and OSPF 89**. Initial TTL depends on the sender.

## Fragmentation

The **MTU** is the largest packet a link can carry intact. A common Ethernet IP MTU is **1500 bytes**.

- **DF = 1** prohibits fragmentation. A router drops an oversized packet if the next link cannot carry it intact.
- **MF = 1** means more fragments follow. The last fragment and unfragmented packets use `MF = 0`.
- Each fragment gets its own IPv4 header. The destination reassembles the payload using identification and offsets. Payload lengths for nonfinal fragments must be multiples of eight bytes.

### Example — 10,000 Bytes over a 1500-Byte MTU

A 20-byte header leaves 9980 original payload bytes. A full fragment carries 1480 payload bytes, giving an offset step of `1480 ÷ 8 = 185`.

```text
Offset: 0, 185, 370, 555, 740, 925, 1110
MF:     1,   1,   1,   1,   1,   1,    0
```

Six full fragments carry 8880 payload bytes. The final 1100-byte payload plus its header gives a **1120-byte Total Length**.

On IOS versions with inline ping options, compare `ping DESTINATION_IP size 10000` with `ping DESTINATION_IP size 10000 df-bit`. On a 1500-byte path the first can fragment, while the second fails because DF is set.
