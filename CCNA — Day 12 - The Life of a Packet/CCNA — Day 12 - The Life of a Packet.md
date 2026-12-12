# CCNA — Day 12: The Life of a Packet

**IP addresses identify the endpoints.**

**MAC addresses identify the interfaces on the current Ethernet link.**

## Follow one packet

```text
PC1 ───────── R1 ───── R2 ───── R4 ───────── PC4
192.168.1.1                                 192.168.4.1
```

In this example, the source IP stays `192.168.1.1` and the destination IP stays `192.168.4.1` throughout the trip.

Each router rebuilds the Ethernet frame. The **IP addresses** stay the same here, but the IPv4 header changes because each router reduces TTL and updates the header checksum.

## PC1 finds its default gateway’s MAC address

PC4 is outside PC1’s local network, so PC1 needs **R1’s MAC address**, not PC4’s.

If the mapping isn’t already in its ARP table, PC1 sends an **ARP Request**.

```text
Sender IP:       192.168.1.1
Target IP:       192.168.1.254 (R1)
Sender MAC:      PC1’s MAC
Destination MAC: FFFF.FFFF.FFFF (broadcast)
```

R1 sends a unicast **ARP Reply** containing its LAN interface’s MAC address.

PC1 can now send a frame addressed to **R1** carrying a packet addressed to **PC4**.

## What each router does

1. Receive the frame and remove its Layer 2 header and trailer.
2. Look up the destination IP, `192.168.4.1`, in the routing table.
3. Use the longest matching route to select the outgoing interface and next hop.
4. Use ARP on the outgoing link if the next-hop MAC address is unknown.
5. Build a new Ethernet frame and forward the packet.

## What changes at each hop?

| Link | Source MAC | Destination MAC |
| --- | --- | --- |
| PC1 → R1 | PC1 | R1’s LAN interface |
| R1 → R2 | R1’s outgoing interface | R2’s receiving interface |
| R2 → R4 | R2’s outgoing interface | R4’s receiving interface |
| R4 → PC4 | R4’s LAN interface | PC4 |

> **Memory aid:** **IP follows the journey. MAC follows the hop.** For the frame you’re looking at, find the last sender and the next receiver on that LAN.

## Final delivery

R4 has a directly connected route to `192.168.4.0/24`.

There’s no further router to reach, so R4 resolves **PC4’s own MAC address** if needed.

PC4 removes the Ethernet header and trailer, then processes the IP packet addressed to it.

## Follow the reply through a switch

Suppose SW1 sits between R1 and PC1. On the way back, R1 sends the final frame to PC1 through SW1. **The source MAC at PC1 is R1’s LAN MAC.** SW1 forwards the frame without replacing either MAC address.

The source IP is still PC4’s `192.168.4.1`. The reply needs its own working route back to PC1.
