# CCNA — Day 5: Ethernet LAN Switching (Part 1)

Ethernet spans **Layer 1** (signals, cables, connectors and reach) and **Layer 2** (frames, addressing and error detection).

A Layer 2 switch **learns from the source MAC** and **forwards using the destination MAC**.

## Ethernet frame fields

A **frame** is the Layer 2 protocol data unit.

On the wire, the preamble and SFD come before the frame itself.

```text
Preamble | SFD | Destination MAC | Source MAC | Type/Length | Payload | FCS
```

| Field | Size | Purpose |
| --- | ---: | --- |
| Preamble | 7 bytes | Repeats `10101010` seven times to synchronise the receiver’s clock |
| SFD (Start Frame Delimiter) | 1 byte | `10101011` marks the start of the frame |
| Destination MAC | 6 bytes | Receiving interface on this link |
| Source MAC | 6 bytes | Sending interface on this link |
| Type/Length | 2 bytes | Identifies the payload protocol or gives its length |
| Payload | Variable | Carries the encapsulated data, such as an IP packet |
| FCS (Frame Check Sequence) | 4 bytes | Detects corruption using a CRC (Cyclic Redundancy Check) |

### Type or length?

- **1500 or less:** payload length in bytes.
- **1536 or more:** EtherType identifying the protocol. IPv4 = `0x0800`; IPv6 = `0x86DD`.

## Read a MAC address

A **MAC (Media Access Control) address** identifies an interface at Layer 2.

A factory-assigned address is called a **BIA (Burned-In Address)**.

**48 bits = 6 bytes = 12 hexadecimal digits.**

Hexadecimal uses 0–9 and A–F, where A = 10 and F = 15.

```text
Cisco notation:  E8BA.7011.2874
Split in half:   E8BA70 | 112874
                 OUI      Interface-specific portion
```

In this manufacturer-assigned format, the first 24 bits are the **OUI (Organizationally Unique Identifier)**.

The manufacturer assigns the remaining 24 bits.

The dots separate groups of four digits, not the two halves.

## How a switch handles a unicast frame

A **unicast** frame has one intended recipient.

The switch first records the **source MAC and incoming port**, then looks up the **destination MAC**.

```text
PC1 ── F0/1 [ SW1 ] F0/2 ── PC2
               |
             F0/3
               |
              PC3
```

Assume all three ports are forwarding in the same LAN and the MAC address table starts empty.

| Frame | What SW1 learns | Where SW1 sends it |
| --- | --- | --- |
| PC1 → PC2 | PC1 is on F0/1 | **Unknown unicast:** floods out F0/2 and F0/3 |
| PC2 → PC1 | PC2 is on F0/2 | **Known unicast:** forwards only out F0/1 |
| PC1 → PC2 again | Refreshes PC1 on F0/1 | **Known unicast:** forwards only out F0/2 |

Flooding sends a copy through every other eligible port in the same VLAN (virtual LAN), never back through the incoming port.

**SW1 learns PC2’s location when PC2 sends a frame**, not when PC1 sends one to PC2.

## MAC address aging

By default, a Cisco switch typically removes a dynamic entry after **300 seconds (5 minutes)** without seeing a frame from that source.

If the destination is no longer in the table, the next unicast frame to it is flooded again.

## Quick self-check

SW1 starts with an empty MAC table. PC1 sends two frames to PC2 before PC2 replies. What happens to the second frame?

<details>
<summary>Show answer</summary>

SW1 floods it again. Both frames teach SW1 where PC1 is. It learns PC2’s port only when it receives a frame with PC2’s source MAC.

</details>
