# CCNA — Day 11: Routing Fundamentals and Static Routing

## What Is Routing?

**Routing** is the process that routers use to determine the path that IP packets should take over a network to reach their destination.

Routers store routes to known destinations in a **routing table**. When a packet arrives, the router compares the packet's destination IP address to the routes in the table and chooses the best match.

There are two main ways routers learn routes:

- **Dynamic routing** — routers use routing protocols such as OSPF to exchange routing information automatically.
- **Static routing** — a network administrator manually configures routes.

A **next hop** is the next router in the path toward the destination.

---

## The Routing Table

Display the IPv4 routing table with:

```text
show ip route
```

Common route codes include:

| Code | Route source |
| --- | --- |
| **L** | Local |
| **C** | Connected |
| **S** | Static |
| **R** | RIP |
| **D** | EIGRP |
| **O** | OSPF |
| `*` | Candidate default route |

When an IPv4 address is configured on an interface and the interface is enabled, two routes are automatically added:

1. a **connected route**
2. a **local route**

---

## Connected Routes

A **connected route** is a route to the network directly connected to an interface.

If an interface is configured as:

```text
G0/2 = 192.168.1.1/24
```

the router adds:

```text
C 192.168.1.0/24 is directly connected, GigabitEthernet0/2
```

<br>
This tells the router that destinations in `192.168.1.0/24` can be reached directly through G0/2.

The connected route uses the **prefix length configured on the interface**.

---

## Local Routes

A **local route** is a route to the exact IP address configured on a router interface.

For:

```text
G0/2 = 192.168.1.1/24
```

the router adds:

```text
L 192.168.1.1/32 is directly connected, GigabitEthernet0/2
```

<br>
A `/32` prefix fixes all 32 bits, so the route matches only `192.168.1.1`.

This tells the router that packets sent to that address are addressed to the router itself and should be received locally rather than forwarded.

---

## Route Matching

A route matches a packet when the packet's destination IP address belongs to the network described by the route.

```text
Route: 192.168.1.0/24

192.168.1.2     -> match
192.168.1.89    -> match
192.168.1.244   -> match
192.168.2.1     -> no match
```

If no route matches the destination, the router **drops the packet** unless a default route is available.

---

## Longest Prefix Match

A packet can match more than one route. The router chooses the **most specific matching route**, meaning the matching route with the **longest prefix length**.

```text
Destination: 192.168.1.1

192.168.1.0/24  -> match
192.168.1.1/32  -> match

/32 is longer and more specific
-> use 192.168.1.1/32
```

<br>
The local `/32` route wins, so the router receives the packet for itself.

---

## Default Gateway on End Hosts

An end host can send traffic directly to destinations in its own local network.

To reach a destination **outside the local network**, it sends the packet to its **default gateway**, normally the router interface connected to the LAN.

```text
PC1 ---- R1 ---- Remote networks
        ^
        |
   Default gateway
```

<br>
The host does not need a route to every remote network. It only needs to know that non-local traffic should be sent to the default gateway.

---

## Static Routes

A static route manually tells a router how to reach a destination network.

### Next-Hop Route

```text
R1(config)# ip route IP-ADDRESS NETMASK NEXT-HOP
```

Example:

```text
R1(config)# ip route 192.168.4.0 255.255.255.0 192.168.13.3
```

<br>
This tells R1 to send traffic for `192.168.4.0/24` to next hop `192.168.13.3`.

### Exit-Interface Route

```text
R2(config)# ip route IP-ADDRESS NETMASK EXIT-INTERFACE
```

Example:

```text
R2(config)# ip route 192.168.1.0 255.255.255.0 g0/0
```

A static route configured with **only an exit interface** appears as directly connected in the routing table.

### Exit Interface + Next Hop

```text
R2(config)# ip route IP-ADDRESS NETMASK EXIT-INTERFACE NEXT-HOP
```

Example:

```text
R2(config)# ip route 192.168.4.0 255.255.255.0 g0/1 192.168.24.4
```

---

## Two-Way Reachability

A route is needed in the required direction on each router. For two end hosts on different networks to communicate, the forward path and the return path must both be routable.

A router does **not** need a route to every network along the path. It needs a route to the **destination network**, and each next-hop router performs its own routing decision.

---

## Default Route

A **default route** is:

```text
0.0.0.0/0
```

It is the **least specific route possible** and matches every IPv4 destination. It is used only when no more-specific route matches.

Default routes are commonly used to send traffic toward the Internet.

Configure one with:

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 NEXT-HOP
```

Example:

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

Before a default route is configured, `show ip route` can display:

```text
Gateway of last resort is not set
```

After configuration, the routing table marks the route as a **candidate default** with `*`.
