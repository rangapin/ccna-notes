# CCNA — Day 12: The Life of a Packet

**IP addresses identify the endpoints.**

**MAC addresses identify the interfaces on the current Ethernet link.**

## Follow one packet

```text
PC1 ───────── R1 ───── R2 ───── R4 ───────── PC4
192.168.1.1                                 192.168.4.1
```

In this example, the source IP stays `192.168.1.1` and the destination IP stays `192.168.4.1` throughout the trip.

Each router replaces the Ethernet frame before forwarding the packet.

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
3. Select the route towards `192.168.4.0/24`.
4. Use ARP on the outgoing link if the next-hop MAC address is unknown.
5. Build a new Ethernet frame and forward the packet.

## What changes at each hop?

| Link | Source MAC | Destination MAC |
| --- | --- | --- |
| PC1 → R1 | PC1 | R1’s LAN interface |
| R1 → R2 | R1’s outgoing interface | R2’s receiving interface |
| R2 → R4 | R2’s outgoing interface | R4’s receiving interface |
| R4 → PC4 | R4’s LAN interface | PC4 |

## Final delivery

R4 has a directly connected route to `192.168.4.0/24`.

There’s no further router to reach, so R4 resolves **PC4’s own MAC address** if needed.

PC4 removes the Ethernet header and trailer, then processes the IP packet addressed to it.

A reply requires a working return path.

Each router makes its own routing decision and uses ARP independently on that path.
