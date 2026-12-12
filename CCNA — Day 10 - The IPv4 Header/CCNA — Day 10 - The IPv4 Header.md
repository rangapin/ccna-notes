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

> **Memory aid:** Picture the minimum IPv4 header as **five 32-bit rows = 20 bytes**. Read each row left to right.
>
> 1. **Size and service** — Version + IHL (4 + 4), DSCP + ECN (6 + 2), Total Length (16).
>
> 2. **Fragments** — Identification (16), Flags (3), Offset (13).
>
> 3. **Forwarding and checks** — TTL (8), Protocol (8), Checksum (16).
>
> 4. **Source IP** (32).
>
> 5. **Destination IP** (32).
>
> Options and padding can add **40 bytes**, giving a maximum of **60 bytes**.

## Read the version and length fields

The Version field is `0100` for IPv4 and `0110` for IPv6.

| Field | What it counts | Units | Range |
| --- | --- | --- | --- |
| IHL (Internet Header Length) | Header only | 4-byte words | 5–15 words = 20–60 bytes |
| Total Length | Header + encapsulated data | Bytes | 20–65,535 bytes |

**Payload bytes = Total Length − (IHL × 4)**

For a 1,500-byte packet with IHL 5, the header takes 20 bytes and the payload takes **1,480 bytes**. At the same total length, IHL 6 leaves **1,476 bytes** because the header takes 24 bytes.

An IHL above 5 indicates space for options and any padding.

## DSCP and ECN

**DSCP (Differentiated Services Code Point)** is used for **QoS (Quality of Service)**.

It can prioritize delay-sensitive traffic such as voice and video.

**ECN (Explicit Congestion Notification)** can notify endpoints of network congestion without dropping packets.

It requires support from both endpoints and the underlying network infrastructure.

## Fragmentation

The **MTU (Maximum Transmission Unit)** limits the IP packet size on a link, commonly 1,500 bytes on Ethernet. If an IPv4 packet is too large for the next link, a router can fragment it when **DF = 0**. With **DF = 1**, it must drop the oversized packet.

The destination reassembles the fragments. They share the original packet’s **Identification** value.

### Flags

The 3-bit Flags field contains:

| Bit | Name | Purpose |
| ---: | --- | --- |
| 0 | Reserved | Always `0` |
| 1 | **DF — Don't Fragment** | Indicates the packet should not be fragmented |
| 2 | **MF — More Fragments** | `1` if more fragments follow; `0` for the final fragment |

### Read MF and Fragment Offset together

**Fragment Offset** tells the receiver where the fragment’s data belongs, in units of 8 bytes. An offset of 185 means the data starts 1,480 bytes into the original payload.

| Offset | MF | Meaning |
| --- | --- | --- |
| 0 | 0 | Unfragmented packet |
| 0 | 1 | First fragment |
| Greater than 0 | 1 | Middle fragment |
| Greater than 0 | 0 | Last fragment |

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

> **Memory aid:** **1, 6, 17, 89** — ICMP, TCP, UDP, OSPF. Protocol numbers identify what IP carries. TCP and UDP ports identify the service inside.

## Header checksum

A router checks the **IPv4 header** for errors and drops the packet if the checksum fails.

**Why the checksum changes at each hop:** the router reduces TTL, which changes the header. It updates the header checksum before forwarding. The payload is outside this check. TCP and UDP have separate checksum fields.
