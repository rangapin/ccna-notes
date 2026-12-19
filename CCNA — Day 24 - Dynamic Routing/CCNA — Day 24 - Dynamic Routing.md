# Dynamic Routing

Dynamic routing protocols allow routers to advertise known networks and automatically adapt when routes change. A /32 route is a host route; a route to a subnet is a network route.

## 1. Types of routing protocols

An **Autonomous System (AS)** is a network or collection of networks under one administrative authority.

| Category | Purpose |
| --- | --- |
| IGP (Interior Gateway Protocol) | Routing within an AS |
| EGP (Exterior Gateway Protocol) | Routing between ASes |

| Type | Protocols | Operation |
| --- | --- | --- |
| Distance vector (IGP) | RIP, EIGRP | Shares destinations and distance information with neighbors (“routing by rumor”) |
| Link state (IGP) | OSPF, IS-IS | Builds a map of network links and calculates best paths |
| Path vector (EGP) | BGP | Uses AS path and other attributes to select routes |

Link-state protocols generally converge faster than traditional distance vector protocols but require more topology information and CPU processing. EIGRP is an advanced distance-vector protocol.

## 2. Metric vs administrative distance

| Value | Compares | Preferred |
| --- | --- | --- |
| Administrative Distance (AD) | Different sources for same prefix | Lowest |
| Metric | Paths from same routing protocol | Lowest |

```
O 192.168.4.0/24 [110/3] via 10.0.12.2
```

O = OSPF; 110 = AD; 3 = metric.

| Protocol | Full name | Metric |
| --- | --- | --- |
| RIP | Routing Information Protocol | Hop count |
| EIGRP | Enhanced Interior Gateway Routing Protocol | Bandwidth and delay (default) |
| OSPF | Open Shortest Path First | Cost based on bandwidth |
| IS-IS | Intermediate System to Intermediate System | Cost (10 by default in course) |
| BGP | Border Gateway Protocol | Path attributes, not a single IGP-style metric |

Metrics from different protocols are not directly comparable.

## 3. Administrative distances

| Route source | Default AD |
| --- | ---: |
| Connected / local | 0 |
| Static | 1 |
| External BGP | 20 |
| Internal EIGRP | 90 |
| IGRP (legacy) | 100 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| External EIGRP | 170 |
| Internal BGP | 200 |
| Unusable | 255 |

For the same /24 prefix learned by EIGRP and OSPF, the EIGRP route wins (90 vs 110) even if OSPF's metric is numerically lower.

**Longest prefix match comes first when forwarding.** AD helps select routes to the same prefix before they are installed in the routing table. An installed /24 wins over an installed /16 for a matching destination regardless of AD.

## 4. Equal-cost multi-path (ECMP)

When multiple eligible routes from the same protocol have equal cost, the router can install multiple next hops and load balance.

Static routes to the same prefix with equal AD can also use ECMP.

```
R1(config)# ip route 192.168.4.0 255.255.255.0 10.0.12.2
R1(config)# ip route 192.168.4.0 255.255.255.0 10.0.13.3
```

## 5. Floating static routes

A **floating static route** is a backup static route with a higher AD than the preferred route. It becomes active if the preferred route is removed.

```
R1(config)# ip route 192.168.4.0 255.255.255.0 10.0.12.2
R1(config)# ip route 192.168.4.0 255.255.255.0 10.0.13.3 10
```

Here the first static route has AD 1; the second has AD 10. For an OSPF backup, choose an AD greater than 110, e.g. 115.

Check `show ip route` before and after shutting down the primary link; ping the remote host. The next hop must be resolvable. A remote failure that does not remove the primary route may require tracking rather than a simple floating static route.
