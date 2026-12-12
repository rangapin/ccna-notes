# CCNA — Day 24: Dynamic Routing

**Dynamic routing protocols** let routers advertise known routes and learn routes from neighbours.

A **host route** identifies one exact /32 destination.

A **network route** identifies a network or subnet.

| Method | How routes are maintained |
| --- | --- |
| Static | An administrator configures routes manually |
| Dynamic | Routers exchange information and recalculate paths when the topology changes |

## IGPs and EGPs

An **autonomous system (AS)** is a collection of networks under a single administrative control.

| Type | Meaning | Used for |
| --- | --- | --- |
| **IGP** | Interior Gateway Protocol | Routing within one AS |
| **EGP** | Exterior Gateway Protocol | Routing between different ASes |

IGPs are divided into two main types:

| IGP type | Protocols | General behavior |
| --- | --- | --- |
| **Distance vector** | RIP, EIGRP | Routers advertise known destinations and metrics to neighbors |
| **Link state** | OSPF, IS-IS | Routers build a map of the network and calculate best paths |

**BGP** is a **path-vector EGP** used between autonomous systems.

### Protocol Names

- **RIP** — Routing Information Protocol
- **EIGRP** — Enhanced Interior Gateway Routing Protocol
- **OSPF** — Open Shortest Path First
- **IS-IS** — Intermediate System to Intermediate System
- **BGP** — Border Gateway Protocol

## Distance vector vs link state

**Distance vector** is sometimes called *routing by rumour*.

Each router relies on its neighbours to report destinations and their metrics.

**Link state** gives each router a topology map so it can calculate its own best paths.

This generally requires more CPU resources but can allow faster reactions to changes.

## Routing Metrics

A **metric** is a protocol-specific value used to compare routes learned by the **same routing protocol**.

Lower metrics are preferred.

| Protocol | Metric |
| --- | --- |
| RIP | **Hop count** |
| EIGRP | Calculated mainly from **bandwidth and delay** |
| OSPF | **Cost**, based on interface bandwidth |
| IS-IS | Links use a default cost of **10** |

> **Memory aid:** **RIP counts hops. OSPF adds costs. EIGRP uses the slowest bandwidth and cumulative delay** with default settings.

A routing-table entry can display both administrative distance and metric:

```text
O 192.168.4.0/24 [110/3] via 10.0.12.2
                    │  │
                    │  └─ metric = 3
                    └──── AD = 110
```

## Equal-Cost Multi-Path

**ECMP** stands for **Equal-Cost Multi-Path**.

If a router learns multiple paths to the same destination through the same routing protocol and the routes have the same metric, multiple routes can be installed in the routing table and traffic can be load balanced across them.

Static routes can also be configured with equal costs to provide ECMP.

## Administrative Distance

**Administrative Distance (AD)** is used to compare routes to the same destination learned from **different sources or routing protocols**.

A lower AD is preferred.

| Route source | AD |
| --- | ---: |
| Directly connected | **0** |
| Static | **1** |
| eBGP | **20** |
| Internal EIGRP | **90** |
| IGRP | **100** |
| OSPF | **110** |
| IS-IS | **115** |
| RIP | **120** |
| External EIGRP | **170** |
| iBGP | **200** |
| Unusable | **255** |

> **Memory aid:** **0–1–20** for connected, static, eBGP. Then count by tens — **90** internal EIGRP, **100** IGRP, **110** OSPF, **120** RIP. IS-IS sits halfway between OSPF and RIP at **115**.
>
> Finish with **170** external EIGRP, **200** iBGP and **255** unusable.

A route with AD **255** is never installed in the routing table.

## Decide which route wins

For competing routes to the **same network and prefix length**, identify what you’re comparing.

| Comparison | Decision |
| --- | --- |
| Different route sources | Prefer the lower administrative distance |
| Paths within one protocol | Prefer the lower metric |
| Equal metrics within one protocol | ECMP may install multiple paths |

In `[110/3]`, **110** is the administrative distance and **3** is the OSPF cost.

### Installing a route vs forwarding a packet

| Candidate | AD | Result |
| --- | ---: | --- |
| OSPF `10.0.0.0/8` | 110 | Installed |
| RIP `10.0.0.0/8` | 120 | Loses to OSPF for the same prefix |
| RIP `10.1.0.0/16` | 120 | Installed separately |

A packet for **10.1.2.3** follows RIP’s /16 because it is the longest match. A packet for **10.2.2.3** follows OSPF’s /8. AD settled the competition between the two /8s before any packet arrived.

## Floating Static Routes

A **floating static route** is a static route configured with a higher AD than the preferred dynamically learned route.

It remains available as a backup if the dynamic route disappears.

Set the backup AD at the end of the command.

```text
R1(config)# ip route 10.0.0.0 255.0.0.0 10.0.13.2 115
```

**Worked comparison using the AD table:** if OSPF supplies the same `10.0.0.0/8` route, its AD of 110 beats the static route’s 115.

If that OSPF route disappears, the static route can take over.
