# Ethernet LAN Switching (Part 1)

**Ethernet** defines both the physical transmission of data and the format of frames exchanged over a wired LAN. Switches use Layer 2 information to forward frames within the local network.

## 1. Ethernet frame structure

| Field | Size | Purpose |
| --- | ---: | --- |
| Preamble | 7 bytes | Synchronizes the receiver's clock |
| SFD (Start Frame Delimiter) | 1 byte | Marks the start of the frame |
| Destination MAC | 6 bytes | Identifies the intended recipient |
| Source MAC | 6 bytes | Identifies the sender |
| Type/Length | 2 bytes | Indicates the payload protocol or length |
| Payload | 46–1500 bytes | Encapsulated data and any required padding |
| FCS (Frame Check Sequence) | 4 bytes | Detects transmission errors |

The preamble is seven repetitions of the bit pattern `10101010` in transmitted bit order; the SFD is `10101011`.

The Ethernet header proper consists of destination MAC, source MAC and Type/Length (14 bytes). FCS is the 4-byte trailer. Preamble and SFD are transmitted before the frame and are excluded from standard frame-length calculations (Day 6).

The **Type/Length** field has two possible meanings:
- 1500 or less: length of the payload.
- 1536 (0x0600) or greater: EtherType identifies the encapsulated protocol.

| EtherType | Protocol |
| --- | --- |
| 0x0800 | IPv4 |
| 0x86DD | IPv6 |
| 0x0806 | ARP |

The FCS is calculated using a **CRC (Cyclic Redundancy Check)**. The receiver recalculates the value and discards a corrupted frame if the values do not match. FCS detects errors; it does not repair corrupted bits.

## 2. MAC addresses

A **MAC (Media Access Control) address** is a 48-bit (6-byte) Layer 2 address, written using 12 hexadecimal digits.

A factory-assigned MAC is called a **BIA (Burned-In Address)**. For a traditional globally assigned MAC address:

- First 24 bits: **OUI (Organizationally Unique Identifier)**, assigned to an organization.
- Last 24 bits: interface-specific identifier assigned by that organization.

For example, `001A.2B12.3456` has the first three bytes `00:1A:2B`. Addresses can also be locally administered, so not every MAC reveals a manufacturer.

Common notation: `00:1A:2B:3C:4D:5E` or Cisco's `001A.2B3C.4D5E`.

### Hexadecimal

Hexadecimal is base 16. One hexadecimal digit represents four bits; two represent one byte.

| Hex | A | B | C | D | E | F |
| --- | --- | --- | --- | --- | --- | --- |
| Decimal | 10 | 11 | 12 | 13 | 14 | 15 |

For example, `1A` in hexadecimal = 1 × 16 + 10 = 26 in decimal.

## 3. How a switch learns MAC addresses

A switch builds a **MAC address table**, associating source MAC addresses with the ports and VLANs on which frames arrive.

When a frame arrives, the switch:

1. Learns or refreshes the source MAC address on the incoming port.
2. Looks up the destination MAC address to decide where to forward it.

An automatically learned entry is a **dynamic MAC address**. On the course switches, it ages out after 300 seconds (5 minutes) without being refreshed.

## 4. How a switch forwards frames

A **unicast frame** is addressed to one specific interface. It is known or unknown from the perspective of a particular switch.

| Destination | Switch behaviour |
| --- | --- |
| Known unicast | Forward through the port associated with the destination |
| Unknown unicast | Flood through forwarding ports in the same VLAN, except the incoming port |
| Broadcast (`FFFF.FFFF.FFFF`) | Flood through forwarding ports in the same VLAN, except the incoming port |

If the destination is known to be on the incoming port, the switch filters the frame rather than sending it back.

**Flooding is a forwarding action, not an address type.** An unknown unicast still carries a particular destination MAC address. A broadcast carries the all-ones destination MAC address.

### Example: an empty MAC address table

PC1, PC2 and PC3 are connected to SW1 on F0/1, F0/2 and F0/3.

PC1 sends a frame to PC2. The switch learns PC1's MAC on F0/1, but does not know PC2's location, so it floods through F0/2 and F0/3. PC2 accepts the frame; PC3 discards it.

When PC2 replies, SW1 learns PC2 on F0/2. Since PC1's MAC is already known, the reply is forwarded only through F0/1.

A switch learns source addresses, not destination addresses, and does not need to send an ARP request merely to forward a frame.

If two switches are connected, each maintains its own table. Multiple MAC addresses can be learned on the inter-switch port because multiple hosts can be reached through it.
