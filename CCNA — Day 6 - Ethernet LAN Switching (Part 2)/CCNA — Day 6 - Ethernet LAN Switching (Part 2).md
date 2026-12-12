# CCNA — Day 6: Ethernet LAN Switching (Part 2)

## Ethernet frame size

The **64-byte minimum** counts from the destination MAC through the Frame Check Sequence (FCS).

The preamble and Start Frame Delimiter (SFD) aren’t included.

| Part | Size |
| --- | ---: |
| Header: destination MAC + source MAC + Type/Length | 6 + 6 + 2 = 14 bytes |
| Minimum payload including padding | 64 − 14 − 4 = **46 bytes** |
| Trailer: FCS | 4 bytes |

A 34-byte packet needs **12 bytes of padding** to reach the 46-byte minimum payload.

## Resolve an IPv4 address to a MAC address

**ARP (Address Resolution Protocol)** finds the Layer 2 MAC address for a known Layer 3 IPv4 address on the local network.

ARP uses EtherType **0x0806**.

| Message | Delivery | Purpose |
| --- | --- | --- |
| ARP Request | Broadcast to `FFFF.FFFF.FFFF` | Who has this IPv4 address? |
| ARP Reply | Unicast to the requester | Here is my MAC address. |

## ARP Request and Reply

Suppose PC1 knows PC3's IP address but not its MAC address.

```text
PC1                                      PC3
192.168.1.1                              192.168.1.3
MAC .9D00                                MAC .3900

ARP Request:
"Who has 192.168.1.3?"
Destination MAC = FFFF.FFFF.FFFF
---------------------------->

ARP Reply:
"192.168.1.3 is at MAC .3900"
<-------------------------------
```

Because the ARP Request is a broadcast, switches flood it through the LAN.

The ARP Reply is a unicast frame, so switches can forward it using their MAC address tables once the destination is known.

## ARP table vs MAC address table

| Table | Mapping | Command |
| --- | --- | --- |
| ARP | Local IPv4 address → MAC address | Cisco: `show arp` · Windows, macOS or Linux with arp installed: `arp -a` |
| Switch MAC address table | MAC address → switch interface | `show mac address-table` |

**Dynamic** ARP entries are learned through ARP.

**Static** entries are configured or supplied by default.

## Test reachability

`ping IP-ADDRESS` sends an **ICMP Echo Request** and waits for an **ICMP Echo Reply**.

Ping tests IP reachability and measures the round-trip time.

## Manage dynamic MAC entries

Dynamic switch MAC entries normally age out after **5 minutes of inactivity**.

| Cisco IOS command | Entries cleared |
| --- | --- |
| `clear mac address-table dynamic` | All dynamic entries |
| `clear mac address-table dynamic address MAC-ADDRESS` | One MAC address |
| `clear mac address-table dynamic interface INTERFACE-ID` | Entries learned on one interface |

## Quick self-check

PC1 still has PC2’s MAC in its ARP cache, but SW1 has forgotten PC2’s port. Does PC1 send another ARP request?

<details>
<summary>Show answer</summary>

No. PC1 already knows the destination MAC. SW1 floods the unknown unicast within the VLAN because its own MAC table lacks the outgoing port.

</details>
