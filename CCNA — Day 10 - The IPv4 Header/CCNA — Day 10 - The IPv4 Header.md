# CCNA — Day 10: The IPv4 Header

## IPv4 Packet Structure

The IPv4 header contains information routers and hosts use to deliver and process an IPv4 packet.

The minimum IPv4 header is **20 bytes** and the maximum is **60 bytes**.

---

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

---

## Version

The **Version** field identifies the version of IP.

```text
IPv4 = 4 = 0100
IPv6 = 6 = 0110
```

---

## Internet Header Length

**IHL** stands for **Internet Header Length**. It specifies the header length in **4-byte increments**.

```text
IHL = 5
5 × 4 bytes = 20-byte header
```

The minimum IHL is **5**, giving a **20-byte** header.

The maximum IHL is **15**, giving a **60-byte** header.

If IHL is greater than 5, the header contains **Options**.

---

## DSCP and ECN

**DSCP (Differentiated Services Code Point)** is used for **QoS (Quality of Service)**. It can prioritize delay-sensitive traffic such as voice and video.

**ECN (Explicit Congestion Notification)** can notify endpoints of network congestion without dropping packets. It requires support from both endpoints and the underlying network infrastructure.

---

## Total Length

The **Total Length** field specifies the complete IPv4 packet size in bytes, including the IPv4 header and encapsulated data.

```text
Minimum = 20 bytes
Maximum = 65,535 bytes
```

Unlike IHL, Total Length is measured directly in bytes rather than 4-byte increments.

---

## Fragmentation

Packets can be fragmented when they are larger than the **MTU (Maximum Transmission Unit)**. The MTU is usually **1500 bytes**.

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

<br>
An unfragmented packet has **MF = 0**.

### Fragment Offset

The **Fragment Offset** identifies a fragment's position in the original packet. This allows fragments to be reassembled correctly even if they arrive out of order.

---

## Time To Live

**TTL (Time To Live)** prevents packets from looping forever through a network.

The recommended default TTL is **64**.

```text
Packet reaches a router
        ↓
Router decreases TTL by 1
        ↓
TTL reaches 0
        ↓
Router drops the packet
```

<br>
Although TTL was originally intended to represent lifetime in seconds, in practice it functions as a **hop count**.

---

## Protocol

The **Protocol** field identifies the encapsulated upper-layer protocol.

| Value | Protocol |
| ---: | --- |
| **1** | ICMP |
| **6** | TCP |
| **17** | UDP |
| **89** | OSPF |

---

## Header Checksum

The **Header Checksum** detects errors in the IPv4 header.

A router calculates the checksum when it receives the packet and compares it to the value in the header. If the values do not match, the packet is dropped.

The IPv4 Header Checksum protects **only the IPv4 header**, not the encapsulated data. TCP and UDP provide their own checksum fields for their data.

---

## Source and Destination Addresses

Both fields are **32 bits** long.

- **Source IP Address** — IPv4 address of the sender
- **Destination IP Address** — IPv4 address of the intended receiver

---

## Options

The **Options** field is rarely used and can be **0–320 bits / 0–40 bytes** long.

Its variable length is the reason the IHL field is required.
