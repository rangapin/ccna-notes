# CCNA — Day 10: The IPv4 Header

The IPv4 header tells routers where to forward a packet and tells the receiver how to process it.

**Header size: 20–60 bytes.**

## IPv4 Header Fields

| Field | Length | Purpose |
| --- | ---: | --- |
| **Version** | 4 bits | Identifies the IP version |
| **IHL** | 4 bits | Identifies IPv4 header length |
| **DSCP** | 6 bits | QoS marking / traffic prioritization |
| **ECN** | 2 bits | Congestion notification |
| **Total Length** | 16 bits | Total packet length in bytes |
| **Identification** | 16 bits | Identifies fragments belonging to the same original packet |
| **Flags** | 3 bits | Controls and identifies fragmentation |
| **Fragment Offset** | 13 bits | Position of a fragment in the original packet |
| **TTL** | 8 bits | Limits packet lifetime / hop count |
| **Protocol** | 8 bits | Identifies the encapsulated protocol |
| **Header Checksum** | 16 bits | Detects errors in the IPv4 header |
| **Source IP Address** | 32 bits | Sender's IPv4 address |
| **Destination IP Address** | 32 bits | Intended receiver's IPv4 address |
| **Options** | 0–320 bits | Optional additional header information |

## Read the version and length fields

The Version field is `0100` for IPv4 and `0110` for IPv6.

| Field | What it counts | Units | Range |
| --- | --- | --- | --- |
| IHL (Internet Header Length) | Header only | 4-byte words | 5–15 words = 20–60 bytes |
| Total Length | Header + encapsulated data | Bytes | 20–65,535 bytes |

**IHL = 5** means 5 × 4 = **20 bytes**, not 5 bytes.

An IHL above 5 indicates additional header space for **Options**.

Options are rarely used and occupy up to 320 bits (40 bytes).

## DSCP and ECN

**DSCP (Differentiated Services Code Point)** is used for **QoS (Quality of Service)**.

It can prioritize delay-sensitive traffic such as voice and video.

**ECN (Explicit Congestion Notification)** can notify endpoints of network congestion without dropping packets.

It requires support from both endpoints and the underlying network infrastructure.

## Fragmentation

Packets can be fragmented when they are larger than the **MTU (Maximum Transmission Unit)**.

The MTU is usually **1500 bytes**.

The receiving host reassembles the fragments.

### Identification

All fragments from the same original packet carry the same **Identification** value.

### Flags

The 3-bit Flags field contains:

| Bit | Name | Purpose |
| ---: | --- | --- |
| 0 | Reserved | Always `0` |
| 1 | **DF — Don't Fragment** | Indicates the packet should not be fragmented |
| 2 | **MF — More Fragments** | `1` if more fragments follow; `0` for the final fragment |

An unfragmented packet has **MF = 0**.

### Fragment Offset

The **Fragment Offset** identifies a fragment's position in the original packet.

This allows fragments to be reassembled correctly even if they arrive out of order.

## Time To Live

**TTL (Time To Live)** prevents packets from circulating forever in a routing loop.

Originally expressed in seconds, TTL works in practice as a hop limit.

A starting value of **64** is common.

```text
TTL 2 → router decrements to 1 → forward
TTL 1 → router decrements to 0 → drop
```

## Protocol

The **Protocol** field identifies the encapsulated upper-layer protocol.

| Value | Protocol |
| ---: | --- |
| **1** | ICMP |
| **6** | TCP |
| **17** | UDP |
| **89** | OSPF |

## Header checksum

A router checks the **IPv4 header** for errors and drops the packet if the checksum fails.

The IPv4 checksum does **not** cover the encapsulated data.

TCP and UDP have their own checksum fields.

## Quick self-check

MF is 0. How can you tell whether this is the last fragment or an unfragmented packet?

<details>
<summary>Show answer</summary>

Check **Fragment Offset**. With MF = 0, a nonzero offset means the final fragment. An offset of zero means the packet is unfragmented.

</details>
