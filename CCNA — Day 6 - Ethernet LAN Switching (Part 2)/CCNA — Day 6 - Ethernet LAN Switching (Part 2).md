# CCNA — Day 6: Ethernet LAN Switching (Part 2)

## Ethernet frame size

The **64-byte minimum** counts from the destination MAC through the Frame Check Sequence (FCS).

The preamble and Start Frame Delimiter (SFD) aren’t included.

| Part | Size |
| --- | ---: |
| Header: destination MAC + source MAC + Type/Length | 6 + 6 + 2 = 14 bytes |
| Minimum payload including padding | 64 − 14 − 4 = **46 bytes** |
| Trailer: FCS | 4 bytes |

> **Memory aid:** **64 − 18 = 46**. Subtract the 14-byte header and 4-byte trailer to get the minimum untagged payload including padding.

A 34-byte packet needs **12 bytes of padding** to reach the 46-byte minimum payload.

## Resolve an IPv4 address to a MAC address

**ARP (Address Resolution Protocol)** finds the Layer 2 MAC address for a known Layer 3 IPv4 address on the local network.

ARP uses EtherType **0x0806**.

| Message | Delivery | Purpose |
| --- | --- | --- |
| ARP Request | Broadcast to `FFFF.FFFF.FFFF` | Who has this IPv4 address? |
| ARP Reply | Unicast to the requester | Here is my MAC address. |

## How the first ping reaches PC3

PC1 (`192.168.1.1`) and PC3 (`192.168.1.3`) share a LAN. PC1 knows PC3’s IP address. Its ARP cache and the switch’s MAC table start empty.

| Step | What travels across the LAN | What gets learned |
| --- | --- | --- |
| 1. ARP Request | PC1 asks who has `192.168.1.3`. The destination MAC is `FFFF.FFFF.FFFF` (broadcast). | The switch learns PC1’s port from the source MAC, then floods the request. |
| 2. ARP Reply | PC3 sends its MAC address directly to PC1 (unicast). | The switch learns PC3’s port. PC1 caches PC3’s IP-to-MAC mapping. |
| 3. Ping | `ping 192.168.1.3` sends an ICMP Echo Request. PC3 returns an Echo Reply. | PC1 measures the round-trip time. |

A second ping can skip ARP while the mapping is cached.

## ARP table vs MAC address table

| Table | Mapping | Command |
| --- | --- | --- |
| ARP | Local IPv4 address → MAC address | Cisco: `show arp` · Windows, macOS or Linux with arp installed: `arp -a` |
| Switch MAC address table | MAC address → switch interface | `show mac address-table` |

**Dynamic** ARP entries are learned through ARP.

**Static** entries are configured or supplied by default.

Clearing the switch’s MAC table leaves PC1’s ARP cache intact. PC1 can still address the frame to PC3, but the switch floods that **unknown unicast** until it relearns PC3’s port.

## Manage dynamic MAC entries

Dynamic switch MAC entries normally age out after **5 minutes of inactivity**.

| Cisco IOS command | Entries cleared |
| --- | --- |
| `clear mac address-table dynamic` | All dynamic entries |
| `clear mac address-table dynamic address MAC-ADDRESS` | One MAC address |
| `clear mac address-table dynamic interface INTERFACE-ID` | Entries learned on one interface |
