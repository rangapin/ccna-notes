# Day 10 — The IPv4 Header

## 1. Overview

The IPv4 header carries the information used to deliver and process packets at Layer 3. Its fields identify the endpoints and encapsulated protocol, describe packet length and fragmentation, and help detect errors and prevent routing loops.

## 2. Core Concepts

### Packet Structure and Version

```text
Ethernet header | IPv4 header | Encapsulated data | Ethernet trailer
                |---------- IPv4 packet -------|
```

The **Version** field is `4` (`0100`) for IPv4. IPv6 uses `6` (`0110`) and a different header structure.

### IHL, Options, and Total Length

**IHL** means **Internet Header Length**.

**IHL measurement:** "This field specifies the length of the header IN 4-BYTE INCREMENTS."

The variable-length **Options** field makes IHL necessary. Options are rarely used in the examples.

```text
Minimum IHL:  5 × 4 bytes = 20-byte header
Maximum IHL: 15 × 4 bytes = 60-byte header

Options: 0–40 bytes
IHL > 5: options are present
```

**Total Length:** "It indicates the total length of the packet, including the IPv4 header and the encapsulated Layer 4 segment, which includes the layer 4 header and the data."

Total Length is measured **directly in bytes**. Its range is `20–65,535 bytes`; `20` represents the minimum header without encapsulated data.

The IHL and Total Length fields have fixed widths even though the lengths they describe vary.

### DSCP and ECN

**DSCP** means **Differentiated Services Code Point**. It identifies traffic for **QoS** (Quality of Service), such as prioritizing delay-sensitive voice or video.

**ECN** means **Explicit Congestion Notification**.

**ECN purpose:** "It provides end-to-end notification of network congestion WITHOUT DROPPING PACKETS."

Using ECN requires support from both endpoints and the underlying network. **Clarification:** the transcript calls ECN an "optional field"; the field is present, while use of the feature is optional.

### Fragmentation

A packet larger than the **MTU** (Maximum Transmission Unit) may need fragmentation. The lesson uses an MTU of `1500 bytes`, corresponding to the Ethernet payload limit discussed.

Each fragment has its own IPv4 header. The **receiving host** reassembles the fragments.

**Identification** associates fragments with their original packet: fragments from the same packet carry the same value.

The three **Flags** bits are:

| Bit | Meaning |
| --- | --- |
| `0` — Reserved | Always `0` |
| `1` — DF, Don't Fragment | `1` prohibits fragmentation |
| `2` — MF, More Fragments | `1` on every fragment except the last |

The last fragment has `MF = 0`; an unfragmented packet also has `MF = 0`.

**Fragment Offset:** "This field is used to indicate the position of the fragment within the original, unfragmented IP packet."

It allows correct reassembly even when fragments arrive out of order. The first fragment's offset is `0`; an unfragmented packet also has offset `0`.

If a packet is too large for the demonstrated MTU and DF prohibits fragmentation, it cannot be sent successfully over that link.

### Time To Live

**TTL** means **Time To Live**. It prevents packets from looping indefinitely.

```text
Packet passes through a router
               |
       TTL decreases by 1
               |
  TTL reaches 0 -> packet dropped
```

TTL was originally intended as a lifetime in seconds, but operates as a **hop count** in practice. The lesson cites a recommended default of `64`; its Cisco ping capture uses `255`, the maximum eight-bit value. These are different values, not a universal initial TTL.

### Encapsulated Protocol

The **Protocol** field identifies the protocol carried inside the IPv4 packet.

| Value | Protocol |
| --- | --- |
| `1` | ICMP — Internet Control Message Protocol |
| `6` | TCP |
| `17` | UDP |
| `89` | OSPF — Open Shortest Path First |

**OSPF:** "OSPF is a dynamic routing protocol which allows routers to learn routes to destinations form their neighbors, without us having to manually configure the routes."

**Transcript correction:** "form" in this definition appears to mean "from."

### Header Checksum and Addresses

**Header Checksum:** "It is a calculated checksum used to check for errors in the Ipv4 header."

The router calculates a checksum and compares it with the value in the received header. A mismatch causes the packet to be dropped.

This checksum covers **only the IPv4 header**. The encapsulated protocol handles its own error detection; the lesson names TCP and UDP checksum fields.

**Source IP address:** "The source IP address field indicates the IPv4 address of the sender of the packet."

**Destination IP address:** "The destination IP address field indicates the IPv4 address of the intended receiver of the packet."

## 3. Key Facts & Values

Field sizes in header order:

| Field | Size |
| --- | --- |
| Version | `4 bits` |
| IHL | `4 bits` |
| DSCP | `6 bits` |
| ECN | `2 bits` |
| Total Length | `16 bits` |
| Identification | `16 bits` |
| Flags | `3 bits` |
| Fragment Offset | `13 bits` |
| TTL | `8 bits` |
| Protocol | `8 bits` |
| Header Checksum | `16 bits` |
| Source IP Address | `32 bits` |
| Destination IP Address | `32 bits` |
| Options | `0–320 bits` |

## 4. Cisco IOS Commands

### Observe Fragmentation with Ping

```text
R1# ping 192.168.1.2
R1# ping 192.168.1.2 size 10000
R1# ping 192.168.1.2 df-bit
R1# ping 192.168.1.2 size 10000 df-bit
```

| Command variation | Behavior in the demonstration |
| --- | --- |
| Default ping | `100-byte` packet; no fragmentation |
| `size 10000` | Exceeds the `1500-byte` MTU and is fragmented |
| `df-bit` | Prohibits fragmentation; default-size packet still fits |
| `size 10000 df-bit` | Fails because the oversized packet cannot be fragmented |

## 5. Practical Examples

### Reading the Wireshark Capture

The normal ping capture shows:

- Version `0100` and IHL `0101`: IPv4 with a `20-byte` header.
- Total Length `100`: complete IPv4 packet size.
- DSCP and ECN `0`, grouped under **Differentiated Services**.
- Identification `5`, with DF, MF, and Fragment Offset all `0`.
- TTL `255` and Protocol `1` for ICMP.

In the oversized-ping capture, the first two fragments each have Total Length `1500`, share Identification `1`, and have MF set. Their offsets differ; the first has offset `0`. Wireshark associates the fragments with the reassembled ICMP request.
