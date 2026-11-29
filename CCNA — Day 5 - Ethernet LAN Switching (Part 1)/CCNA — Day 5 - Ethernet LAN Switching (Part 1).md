# Day 05 — Ethernet LAN Switching (Part 1)

## LANs and Layer 2

A **local area network (LAN)** covers a limited area, such as a home or office. Switches can extend the same **virtual LAN (VLAN)** across multiple devices. Routers connect separate networks.

A **Layer 2 switch** forwards Ethernet frames within a VLAN using MAC addresses. Layer 2 also defines the frame format and detects transmission errors.

## Ethernet Frame Fields

The fields appear in transmission order. The preamble and start frame delimiter come before the MAC frame.

| Field | Size | Purpose |
| --- | ---: | --- |
| Preamble | 7 bytes | Repeats `10101010` to synchronise the receiver's clock |
| Start Frame Delimiter (SFD) | 1 byte | Uses `10101011` to mark the start of the frame |
| Destination MAC | 6 bytes | Identifies the intended receiver or group on the local link |
| Source MAC | 6 bytes | Identifies the sending interface on the local link |
| Type/Length | 2 bytes | Indicates payload length or identifies the encapsulated protocol |
| Payload | Variable | Carries the encapsulated data |
| Frame Check Sequence (FCS) | 4 bytes | Carries a cyclic redundancy check (CRC) for error detection |

- **Type/Length ≤ 1500** — Length of the encapsulated data in bytes.
- **Type/Length ≥ 1536** — EtherType. IPv4 uses `0x0800` (2048) and IPv6 uses `0x86DD` (34525).
- **Untagged frame overhead** — 18 bytes for the MAC header and FCS, or 26 bytes counting the preamble and SFD on the wire.

The receiver calculates the CRC and checks it against the FCS. It discards a frame if the values differ.

## MAC Addresses and Hexadecimal

A **Media Access Control (MAC) address** identifies a network interface at Layer 2. An Ethernet MAC address uses **48 bits (6 bytes)**, written as **12 hexadecimal digits**.

For a conventional factory-assigned **burned-in address (BIA)** such as `E8BA.7011.2874`:

- The first 24 bits (`E8BA.70`) are the **Organizationally Unique Identifier (OUI)**.
- The last 24 bits (`11.2874`) identify the interface within that allocation.

An interface can also use a locally administered MAC address.

**Hexadecimal** is base 16. The digits `A–F` represent decimal 10–15, and `0x` marks a hexadecimal value. For example, `0x1F = 1 × 16 + 15 = 31`.

## MAC Learning and Unicast Forwarding

A **unicast** frame targets one interface. On receipt, the switch learns the **source MAC** on the **incoming port** in that VLAN. It then looks up the **destination MAC** to decide where the frame goes.

| Destination lookup | Switch action |
| --- | --- |
| Known on another port | Forwards only through that port |
| Known on the incoming port | Filters the frame |
| Unknown | **Floods** through the other forwarding ports in the same VLAN |

Learned entries are **dynamic**. The default aging time on typical Cisco switches is **300 seconds (five minutes)**. Receiving another frame from the source refreshes its entry.

### Example — Two Switches With Empty MAC Tables

```text
PC1 ── SW1 ── SW2 ── PC3
```

1. **PC1 sends to PC3.** Each switch learns PC1 on the port where the frame arrived, then floods it because PC3 is unknown.
2. **PC3 replies.** Each switch learns PC3 from the reply and forwards it using its existing entry for PC1.

SW1's entry for PC3 points to the link to SW2. A MAC table records the port that leads to an address, even when the host is several switches away.
