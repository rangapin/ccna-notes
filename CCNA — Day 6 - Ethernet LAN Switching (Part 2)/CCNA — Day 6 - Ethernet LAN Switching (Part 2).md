# Day 06 — Ethernet LAN Switching (Part 2)

## Ethernet Size and Padding

An untagged Ethernet frame is at least **64 bytes**, excluding the preamble and SFD. The header and FCS use **18 bytes**. Ethernet pads the data field to at least **46 bytes**.

A 36-byte IPv4 packet needs 10 bytes of Ethernet padding. Its IPv4 Total Length still reads 36.

## ARP

**Address Resolution Protocol (ARP)** resolves an IPv4 address to a MAC address on the local link.

| Message | Delivery | Purpose |
| --- | --- | --- |
| Request | Broadcast to `FFFF.FFFF.FFFF` | Ask who owns the target IPv4 address |
| Reply | Usually unicast | Give the requester the matching MAC address |

A host resolves the destination itself on a local subnet and the default gateway for a remote subnet. Switches flood the request within the VLAN and learn source MACs from both messages.

| Table | Mapping | IOS command |
| --- | --- | --- |
| ARP | IPv4 address → MAC address | `show arp` |
| Switch MAC table | VLAN and MAC address → switch port | `show mac address-table` |

## Ping and Packet Captures

**Ping** tests IP reachability with ICMP Echo Requests and Replies. The basic IOS IPv4 ping sends five 100-byte packets. A `!` means reply and a `.` means timeout. The first probe can time out during ARP resolution.

| EtherType | Protocol carried directly in Ethernet |
| --- | --- |
| `0x0800` | IPv4 |
| `0x0806` | ARP |
| `0x86DD` | IPv6 |

ICMP Echo is carried inside IPv4. In a capture, check whether ARP is unanswered or whether the failure occurs after the ICMP request is sent.

## IOS Commands

```text
R1# ping DESTINATION_IP
R1# ping DESTINATION_IP size 36
SW1# clear mac address-table dynamic
SW1# clear mac address-table dynamic address MAC_ADDRESS
SW1# clear mac address-table dynamic interface INTERFACE_ID
```

The ping size is the IP packet size. Windows `arp -a` displays the host ARP cache. The three switch commands clear all dynamic entries, one address, or entries on one port. Traffic can relearn flushed entries. The ARP cache is separate.
