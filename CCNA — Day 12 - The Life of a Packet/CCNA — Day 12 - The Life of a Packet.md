# The Life of a Packet

**IP addresses** identify the end hosts. **MAC addresses** identify the devices involved in the current Layer 2 delivery.

## 1. Local vs remote destination

The host uses its subnet mask to determine whether the destination IP address is on its own subnet.

| Destination | Destination IP in packet | Destination MAC in frame |
| --- | --- | --- |
| Same subnet | Destination host | Destination host |
| Different subnet | Destination host | Default gateway |

**ARP (Address Resolution Protocol)** resolves an IPv4 address to a MAC address. Requests use the broadcast MAC FFFF.FFFF.FFFF; replies are normally unicast.

Switches learn source MACs and forward using the destination MAC. They do not replace either address.

## 2. Sending a packet to another network

Example: PC1 sends to PC4 through three routers.

```
PC1 — SW1 — R1 — R2 — R4 — SW4 — PC4
```

- PC1: 192.168.1.1/24; gateway R1: 192.168.1.254.
- R1–R2 transit: 192.168.12.0/24.
- R2–R4 transit: 192.168.24.0/24.
- PC4: 192.168.4.1/24; gateway R4: 192.168.4.254.

PC1 sends a packet to 192.168.4.1 inside a frame addressed to R1's LAN MAC.

### What changes along the path?

| Ethernet segment | Source MAC | Destination MAC |
| --- | --- | --- |
| PC1 → SW1 → R1 | PC1 | R1 LAN interface |
| R1 → R2 | R1 outgoing interface | R2 incoming interface |
| R2 → R4 | R2 outgoing interface | R4 incoming interface |
| R4 → SW4 → PC4 | R4 LAN interface | PC4 |

The source and destination IP addresses stay the same throughout ordinary IP routing (assuming no NAT). The MAC addresses change at every **routed hop**, not at every switch.

## 3. What each router does

1. Receives the Ethernet frame and checks its integrity using the Frame Check Sequence (FCS).
2. Removes the Layer 2 header and trailer.
3. Reads the destination IP address and selects the longest matching route.
4. Reduces the Time To Live (TTL) by 1. If it expires, the router drops the packet and normally sends ICMP Time Exceeded.
5. Updates the IPv4 header checksum because the header has changed.
6. Resolves the next-hop MAC with ARP if needed.
7. Encapsulates the packet in a new Ethernet frame using its outgoing interface MAC as source, and the next-hop MAC as destination. A new FCS is calculated.

The next hop may be another router or the destination host itself if the network is directly connected.

### Which fields change?

| Field | Layer 2 switch | Router |
| --- | --- | --- |
| Source/destination IPv4 | Unchanged | Unchanged (without NAT) |
| Source/destination MAC | Unchanged | Replaced for outgoing link |
| TTL | Unchanged | Decremented |
| IPv4 header checksum | Unchanged | Updated |
| Ethernet FCS | Frame integrity checked | Newly calculated for new frame |

The frame belongs to the local delivery segment; the packet travels end-to-end.

## 4. The reply

PC4 reverses the IP addresses and sends the reply to its gateway, R4. Each router makes a new routing decision. **The return path may differ from the forward path.**

## 5. Observe packet forwarding

| Command | Purpose |
| --- | --- |
| `show ip arp` | Router's cached IP-to-MAC mappings |
| `show mac address-table` | Switch's MAC-to-port mappings |
| `show interfaces g0/0` | Interface MAC address and statistics |
| `show ip route` | Router's forwarding choices |
| `arp -a` | Host ARP cache |
| `ping` | Verify request and reply |

In Packet Tracer, ping once before inspecting packets in Simulation Mode to populate ARP and MAC tables. Then examine the ICMP packet's inbound and outbound PDU details at each device.

| Table | Maps |
| --- | --- |
| ARP | IP → MAC |
| MAC address table | MAC → switch port |
| Routing | Destination network → next hop / exit interface |
