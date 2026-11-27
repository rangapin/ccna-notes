# CCNA — Day 11: Routing Fundamentals and Static Routing

## Routing

Routing is the process that routers use to determine the path that IP packets should take over a network to reach their destination.

- Routers store known destination networks in a routing table; forwarding uses the packet's destination IP.
- Dynamic routing: routers exchange routing information automatically using protocols such as OSPF. Static routing: an administrator manually configures routes.
- A next hop is the next router in the path to the destination.
- WAN (Wide Area Network): a network that extends over a large geographical area. Routers connect networks, including LANs across a WAN.

## Reading the Routing Table

Verification: `R1# show ip route`. From configuration mode use `R1(config)# do show ip route`.

| Code | Meaning |
| --- | --- |
| `C` | Connected |
| `L` | Local |
| `S` | Static |
| `R` / `D` / `O` | RIP / EIGRP / OSPF |
| `*` | Candidate default |

Configuring an IPv4 address on an operational `up/up` interface normally adds a connected and a local route automatically; these are neither manually configured static routes nor routes learned through a dynamic routing protocol. `no shutdown` removes administrative shutdown but does not guarantee the link is operational.

- A connected route is a route to the network the interface is connected to. It uses the interface's configured prefix.
- A local route is a route to the exact IP address configured on the interface. It uses `/32` and tells the router to receive the packet itself.

Example: interface G0/2 has `192.168.1.1/24`:

```text
C 192.168.1.0/24 is directly connected, GigabitEthernet0/2
L 192.168.1.1/32 is directly connected, GigabitEthernet0/2
```

Lines such as `is variably subnetted, 2 subnets, 2 masks` are grouping headings, not additional routes: here the group contains the `/24` and `/32` entries. Static-route output `[1/0]` means administrative distance/metric; selection using these is covered later.

## Route Selection

A route matches a destination if the packet's destination IP address is part of the network specified in the route.

1. Find matching routes.
2. Select the matching route with the longest prefix length: the most specific match.
3. Receive locally for a local route; otherwise forward through the indicated interface/next hop. Drop if no route matches, including no default.

For destination `192.168.1.1`, both `192.168.1.0/24` and `192.168.1.1/32` match; `/32` wins. `192.168.2.1` matches neither. Unlike a switch's exact MAC lookup and unknown-unicast flooding, unicast IP routing does not flood packets to discover an unknown destination.

## Default Gateway and Two-Way Reachability

An end host sends directly to a local destination; for a remote destination it normally sends via its default gateway, the router interface on its LAN.

The packet retains the remote host's destination IP; the Ethernet frame uses the gateway's destination MAC, learned through ARP if needed. Each router removes the incoming frame, selects a route, and builds a new frame for the next hop.

Every router on the forward and return paths needs a route to the relevant destination network. It need not know every transit network. Successful ping demonstrates reachability in both directions.

## Configuring Static Routes

Syntax in global configuration mode:

```text
R1(config)# ip route DESTINATION-NETWORK SUBNET-MASK NEXT-HOP-IP
R1(config)# ip route DESTINATION-NETWORK SUBNET-MASK EXIT-INTERFACE
R1(config)# ip route DESTINATION-NETWORK SUBNET-MASK EXIT-INTERFACE NEXT-HOP-IP
```

Replace angle-bracket placeholders; do not type brackets or prompts. Destination-network identifies the target subnet; subnet-mask is dotted decimal, not slash notation; next-hop-ip is the reachable next router; exit-interface is the local outgoing interface, such as `g0/1`.

Examples (alternative route forms):

```text
R1(config)# ip route 192.168.4.0 255.255.255.0 192.168.13.3
R2(config)# ip route 192.168.1.0 255.255.255.0 g0/0
R2(config)# ip route 192.168.4.0 255.255.255.0 g0/1 192.168.24.4
```

These respectively select a next hop, exit interface, or both for the specified destination. An exit-interface-only route displays `is directly connected` but retains code `S`, not `C`. For remote destinations over Ethernet, it relies on Proxy ARP; prefer a next hop or both. Point-to-point interfaces do not have this Ethernet limitation.

## Default Route

A default route is a route to `0.0.0.0/0`. It matches every IPv4 destination and is the least specific possible route; use it only when no more-specific route matches. A common use is Internet-bound traffic.

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
R1(config)# do show ip route
```

Here `203.0.113.2` is the reachable upstream router. `S*` marks a static candidate default. `Gateway of last resort` identifies the selected default gateway; `is not set` means none is selected. Multiple candidates are possible.
