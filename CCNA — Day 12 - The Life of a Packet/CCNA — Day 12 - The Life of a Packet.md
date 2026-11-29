# Day 12 — The Life of a Packet

## IP Addresses and Ethernet Addresses

| Field | What it identifies | What happens during forwarding |
| --- | --- | --- |
| Source and destination IP | Original sender and final destination | Remain the same in this example, which uses ordinary routing without NAT |
| Source and destination MAC | Sender and next receiver on the current Ethernet link | Each router builds a new Ethernet frame |
| IPv4 TTL and checksum | Remaining packet lifetime and header check | Each router decrements TTL and updates the checksum |

A switch forwards within the LAN using MAC addresses. It preserves the frame's source and destination MACs.

## What ARP Resolves

- **Same subnet** — The sender resolves the destination host's IPv4 address.
- **Remote subnet** — The sender resolves the default gateway's IPv4 address.
- **On a router** — The selected route identifies the next router or the directly connected destination host. ARP resolves that address on the outgoing Ethernet link.

If the mapping is missing, an ordinary ARP request uses the broadcast MAC `FFFF.FFFF.FFFF`. The target replies by unicast. Switches flood the request within the VLAN. The ARP message has its own sender and target IPv4 fields.

## Example — PC1 Sends to PC4

PC1 is `192.168.1.1/24` with gateway `192.168.1.254`. PC4 is `192.168.4.1/24` with gateway `192.168.4.254`.

```text
PC1 ── SW1 ── R1 ── R2 ── R4 ── SW4 ── PC4
```

The data packet keeps source IP **192.168.1.1** and destination IP **192.168.4.1**. The table uses shortened MAC labels.

| Ethernet hop | Source MAC | Destination MAC | ARP target if needed |
| --- | --- | --- | --- |
| PC1 → R1 | PC1 `1111` | R1 LAN `aaaa` | `192.168.1.254` |
| R1 → R2 | R1 outgoing `bbbb` | R2 incoming `cccc` | `192.168.12.2` |
| R2 → R4 | R2 outgoing `dddd` | R4 incoming `eeee` | `192.168.24.4` |
| R4 → PC4 | R4 LAN `fffe` | PC4 `4444` | `192.168.4.1` |

At each router, the incoming frame is removed, the longest matching route is selected and the packet is placed in a new frame. On the return trip, PC4 sends to its own gateway. If routing selects the same path in reverse, the MAC pairs reverse on each link too. Cached ARP entries can be reused.

## Check Each Forwarding Decision

| Command | What to check |
| --- | --- |
| `show ip route DESTINATION_IP` | Selected interface or next hop |
| `show arp` | MAC address for that local next hop |
| `show mac address-table` | Switchport for that MAC address in the VLAN |
| `show interfaces INTERFACE_ID` | Operational MAC and factory burned-in address (BIA) |
| `ipconfig /all` (Windows) | Host's Physical Address and default gateway |

A first ping can time out while ARP completes. For repeated timeouts, check the route and ARP mapping in each direction.
