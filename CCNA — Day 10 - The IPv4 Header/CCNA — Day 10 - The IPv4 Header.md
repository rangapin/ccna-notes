# CCNA — Day 10: The IPv4 Header

The IPv4 header tells routers where to forward a packet and tells the receiver how to process it.

**Header size: 20–60 bytes.**

## IPv4 Header Fields

| Field | Purpose |
| --- | --- |
| **Version** | Identifies the IP version |
| **IHL** | Identifies IPv4 header length |
| **DSCP** | QoS marking / traffic prioritization |
| **ECN** | Congestion notification |
| **Total Length** | Total packet length in bytes |
| **Identification** | Identifies fragments belonging to the same original packet |
| **Flags** | Controls and identifies fragmentation |
| **Fragment Offset** | Position of a fragment in the original packet |
| **TTL** | Limits packet lifetime / hop count |
| **Protocol** | Identifies the encapsulated protocol |
| **Header Checksum** | Detects errors in the IPv4 header |
| **Source IP Address** | Sender's IPv4 address |
| **Destination IP Address** | Intended receiver's IPv4 address |
| **Options** | Optional additional header information |

## Read the version and length fields

The Version field identifies IPv4 or IPv6.

| Field | What it counts | Units | Range |
| --- | --- | --- | --- |
| IHL (Internet Header Length) | Header only | 4-byte words | 5–15 words = 20–60 bytes |
| Total Length | Header + encapsulated data | Bytes | Header plus payload |

**Payload bytes = Total Length − (IHL × 4)**

For a 1,500-byte packet with IHL 5, the header takes 20 bytes and the payload takes **1,480 bytes**.

An IHL above 5 indicates space for options and any padding.

## DSCP and ECN

**DSCP (Differentiated Services Code Point)** is a 6-bit field used for **QoS (Quality of Service)**.

It can prioritize delay-sensitive traffic such as voice and video.

**ECN (Explicit Congestion Notification)** can notify endpoints of network congestion without dropping packets.

It requires support from both endpoints and the underlying network infrastructure.

## Fragmentation

The **MTU (Maximum Transmission Unit)** limits the IP packet size on a link, commonly 1,500 bytes on Ethernet. If an IPv4 packet is too large for the next link, a router can fragment it when **DF = 0**. With **DF = 1**, it must drop the oversized packet.

The destination reassembles the fragments. They share the original packet’s **Identification** value.

### Flags

| Flag | Purpose |
| --- | --- |
| **DF — Don't Fragment** | Prevents fragmentation |
| **MF — More Fragments** | Indicates that more fragments follow |

### Read MF and Fragment Offset together

**Fragment Offset** tells the receiver where the fragment’s data belongs.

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
