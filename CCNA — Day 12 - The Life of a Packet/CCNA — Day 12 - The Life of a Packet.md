# CCNA — Day 12: The Life of a Packet

## Sending a Packet to a Remote Network

When a host sends a packet to a destination on another network, the **source and destination IP addresses remain end-to-end**, but the **Layer 2 source and destination MAC addresses change at every routed hop**.

Example path:

```text
PC1 ---- R1 ---- R2 ---- R4 ---- PC4

PC1 IP: 192.168.1.1
PC4 IP: 192.168.4.1
```

PC1 creates a packet with:

```text
Source IP:      192.168.1.1
Destination IP: 192.168.4.1
```

Because `192.168.4.1` is outside PC1's local network, PC1 sends the frame to its **default gateway**, not directly to PC4's MAC address.

---

## PC1 Resolves the Default Gateway MAC Address

If PC1 does not know the MAC address of its default gateway, it uses **ARP**.

```text
ARP Request
Source IP:       192.168.1.1
Destination IP:  192.168.1.254
Source MAC:      PC1 MAC
Destination MAC: FFFF.FFFF.FFFF
```

The ARP Request is a **broadcast**.

R1 replies with a **unicast ARP Reply** containing the MAC address of its LAN interface.

PC1 can then encapsulate the IP packet in an Ethernet frame addressed to R1.

```text
IP packet:
Src IP = 192.168.1.1
Dst IP = 192.168.4.1

Ethernet frame:
Src MAC = PC1 MAC
Dst MAC = R1 LAN-interface MAC
```

---

## R1 Forwards the Packet

R1 receives the Ethernet frame and **de-encapsulates** it by removing the Layer 2 header and trailer.

R1 examines the destination IP address:

```text
192.168.4.1
```

It checks its routing table and determines the next hop toward `192.168.4.0/24`.

If R1 does not know the next-hop router's MAC address, it performs ARP on that local link.

R1 then re-encapsulates the original IP packet in a **new Ethernet frame**:

```text
IP packet:
Src IP = 192.168.1.1
Dst IP = 192.168.4.1

New Ethernet frame:
Src MAC = R1 outgoing-interface MAC
Dst MAC = next-hop router MAC
```

---

## Each Router Repeats the Process

At every routed hop:

1. receive the frame
2. remove the Layer 2 header/trailer
3. examine the destination IP address
4. select a route
5. resolve the next-hop MAC with ARP if necessary
6. build a new Layer 2 frame
7. forward the packet

```text
PC1
 ↓  Frame: PC1 MAC -> R1 MAC
R1
 ↓  Frame: R1 MAC  -> R2 MAC
R2
 ↓  Frame: R2 MAC  -> R4 MAC
R4
 ↓  Frame: R4 MAC  -> PC4 MAC
PC4
```

<br>
Throughout the path, the packet continues to carry:

```text
Source IP:      192.168.1.1
Destination IP: 192.168.4.1
```

The MAC addresses change because Ethernet provides **hop-to-hop** delivery, while IP provides **end-to-end** delivery across networks.

---

## Final Delivery

When the final router sees that `192.168.4.0/24` is directly connected, it must deliver the packet to PC4.

If necessary, it sends an ARP Request for PC4's MAC address, receives the ARP Reply, and creates the final Ethernet frame:

```text
Source MAC:      final router LAN-interface MAC
Destination MAC: PC4 MAC

Source IP:       192.168.1.1
Destination IP:  192.168.4.1
```

PC4 receives the frame, removes the Layer 2 information, and processes the packet addressed to its own IP address.

A reply follows the same general process in the opposite direction, using routing and ARP independently at each hop.
