# Day 05 — Ethernet LAN Switching (Part 1)

## 1. Overview

Ethernet covers both physical transmission and Layer 2 framing. This lesson explains Ethernet frame fields, MAC addresses, and how switches learn destinations and forward traffic within a LAN.

## 2. Core Concepts

### LANs and Layer 2

**LAN:** "Basically, it’s a network contained within a relatively small area, like an office floor, or your home network."

In the lesson's topology, adding switches expands a LAN. Connecting the groups to separate router interfaces creates separate LANs; routers connect those LANs.

Layer 2 defines frame formatting, local connectivity, error detection, and Layer 2 addressing. **Switches operate at Layer 2** and use MAC addresses rather than Layer 3 IP addresses.

### Ethernet Frame Fields

The lesson shows the transmitted fields in this order:

```text
Preamble | SFD | Destination MAC | Source MAC | Type/Length | Payload | FCS
```

**Preamble:** "The preamble is a series of 1s and 0s (7 bytes of 10101010) which allows the receiving device to synchronize its receive clock."

The **SFD** (Start Frame Delimiter) marks the end of the preamble and the beginning of the rest of the frame. Its pattern is `10101011`.

The destination and source fields contain the receiving and sending devices' MAC addresses.

**Type/Length** has two uses:

- A value of `1500` or less indicates the encapsulated data's **length in bytes**.
- A value of `1536` or more identifies its **protocol type**.
- `0x0800` identifies **IPv4**; `0x86DD` identifies **IPv6**. The `0x` prefix denotes hexadecimal.

The **FCS** (Frame Check Sequence) is the trailer. It detects corrupted data through a **CRC** (Cyclic Redundancy Check). It adds error-checking information rather than application data.

### MAC Addresses

**MAC address:** "The MAC address is a 6-byte, or 48-bit, address of the physical device."

**MAC** means **Media Access Control**. The lesson describes the factory-assigned address, also called a **BIA** (burned-in address). Unlike an IP address configured in the CLI, this address is assigned when the device is made.

**OUI:** "The OUI (Organizationally Unique Identifier) is the first half (24 bits) of a MAC address."

The first three bytes identify the manufacturer; the last three identify the individual device. The lesson describes these addresses as globally unique, while noting that locally unique addresses also exist.

MAC addresses contain `12` hexadecimal digits. For example:

```text
E8BA.7011.2874
|------|----|
  OUI   device-specific portion

OUI = E8BA.70
```

### Hexadecimal

Decimal uses `10` digits; hexadecimal uses `16`: `0–9` and `A–F`.

| Hexadecimal | Decimal |
| --- | --- |
| `A`, `B`, `C` | `10`, `11`, `12` |
| `D`, `E`, `F` | `13`, `14`, `15` |
| `10` | `16` |
| `11` | `17` |
| `1F` | `31` |

After `F`, the next position represents sixteens: `0x11 = 1 × 16 + 1 = 17`.

### MAC Learning and Forwarding

A **unicast frame** targets one device.

**Known unicast:** "A known unicast frame is a frame for which the destination MAC address is already in the switch’s MAC address table."

**Unknown unicast:** "An unknown unicast frame is a frame destined for a single host, however the switch doesn’t know how to reach the destination so it floods the frame out of all interfaces except the one it was received on."

**Flooding:** "Flood means to forward the frame out of ALL of its interfaces, except the one it received the packet on."

These flooding examples describe the single LAN in the lesson. In the quoted definition, "packet" refers to the received Ethernet frame.

When a frame arrives, the switch:

1. Examines its **source MAC address** and associates it with the incoming interface in the MAC address table.
2. Looks up its **destination MAC address**.
3. Forwards a known unicast through the matching interface, or floods an unknown unicast.

An automatically learned entry is a **dynamic MAC address**. Merely forwarding a frame toward a device does not teach the switch that device's MAC address: it must receive a frame **from** it.

A non-target host drops the flooded unicast frame. The intended host processes it up the protocol stack.

### Learning Across Multiple Switches

```text
PC1 ---- SW1 ---- SW2 ---- PC3
```

If both MAC tables start empty:

1. PC1 sends to PC3. SW1 learns PC1 on its PC-facing interface and floods the frame.
2. SW2 learns PC1 on its link toward SW1 and also floods.
3. PC3 replies. SW2 learns PC3 and forwards the reply toward the already-known PC1.
4. SW1 learns PC3 on its link toward SW2 and forwards the reply to PC1.

The interface in a MAC table means **the port used to reach that MAC address**. The end host need not be directly attached to it.

### Dynamic Entry Aging

Cisco switches remove a dynamic MAC entry after **five minutes of inactivity** in the lesson. New traffic from that source lets the switch learn the address again.

## 3. Key Facts & Values

| Field | Size |
| --- | --- |
| Preamble | `7 bytes / 56 bits` |
| SFD | `1 byte / 8 bits` |
| Destination MAC | `6 bytes / 48 bits` |
| Source MAC | `6 bytes / 48 bits` |
| Type/Length | `2 bytes / 16 bits` |
| FCS | `4 bytes / 32 bits` |

The lesson totals these fields as `26 bytes`, including the preamble and SFD and excluding the payload.
