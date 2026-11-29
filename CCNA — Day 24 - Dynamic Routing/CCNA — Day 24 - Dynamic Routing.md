# Day 24 — Dynamic Routing

## Routing Protocol Families

An **autonomous system (AS)** is a collection of networks under a common routing administration. **Interior Gateway Protocols (IGPs)** operate within an AS. An **Exterior Gateway Protocol (EGP)** exchanges routing information between ASes. BGP is the standard example.

| IGP type | How routers learn paths | Examples |
| --- | --- | --- |
| Distance vector | Advertise known destinations and metrics to neighbours | RIP, EIGRP |
| Link state | Share link information and compute shortest paths from a topology map | OSPF, IS-IS |

Dynamic routing can select a new path when topology changes and the protocol converges.

## Metrics and Equal-Cost Paths

| Protocol | Metric |
| --- | --- |
| RIP | Hop count |
| EIGRP | Slowest path bandwidth and cumulative delay by default |
| OSPF | Sum of link costs, usually derived from interface bandwidth |
| IS-IS | Sum of link metrics. A common default interface metric is 10. |

A protocol uses its metric to select its own best paths. With **equal-cost multipath (ECMP)**, eligible paths of equal cost can share traffic, subject to the platform's path limit.

## Administrative Distance

**Administrative distance (AD)** ranks route sources for the **same prefix**. Lower values are preferred. These are common Cisco IOS defaults.

| Route source | AD | Route source | AD |
| --- | ---: | --- | ---: |
| Connected | 0 | OSPF | 110 |
| Static | 1 | IS-IS | 115 |
| eBGP | 20 | RIP | 120 |
| Internal EIGRP | 90 | External EIGRP | 170 |
| IGRP | 100 | iBGP | 200 |

AD **255** marks a route as unusable. If both OSPF and RIP offer the same prefix, OSPF wins by default. When forwarding a packet, the router uses the **longest matching installed prefix**. An installed `/24` therefore matches more specifically than a `/16`, even if its route source has a higher AD.

## Floating Static Route

A **floating static route** sets an AD higher than the preferred route to the same prefix. When the preferred route disappears, the static route can become active if its next hop is reachable.

```text
R1(config)# ip route 10.0.0.0 255.0.0.0 10.0.13.2 115
```

This route can back up OSPF for `10.0.0.0/8`, because **115** is higher than OSPF's **110**. Verify the installed path with `show ip route 10.0.0.0` and protocol settings with `show ip protocols`. In the routing table, brackets show **[AD/metric]**.
