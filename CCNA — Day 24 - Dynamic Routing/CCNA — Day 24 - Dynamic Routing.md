# CCNA — Day 24: Dynamic Routing

## Dynamic Routing

Routers can use **dynamic routing protocols** to advertise the routes they know and learn routes from other routers automatically.

A route to one specific `/32` destination is a **host route**. A route to a network or subnet is a **network route**.

Static routing is simple and predictable but must be configured manually. Dynamic routing protocols can react to topology changes and automatically calculate paths through the network.

---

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

---

## Distance Vector vs Link State

Distance-vector routing is sometimes described as **routing by rumor**. Routers tell their directly connected neighbors which destinations they know and their metric to each destination.

Link-state routers exchange information about the network topology. Each router builds a connectivity map and independently calculates the best routes. Link-state protocols generally use more CPU resources but tend to react more quickly to changes.

---

## Routing Metrics

A **metric** is a protocol-specific value used to compare routes learned by the **same routing protocol**. Lower metrics are preferred.

| Protocol | Metric |
| --- | --- |
| RIP | **Hop count** |
| EIGRP | Calculated mainly from **bandwidth and delay** |
| OSPF | **Cost**, based on interface bandwidth |
| IS-IS | Links use a default cost of **10** |

A routing-table entry can display both administrative distance and metric:

```text
O 192.168.4.0/24 [110/3] via 10.0.12.2
                    │  │
                    │  └─ metric = 3
                    └──── AD = 110
```

---

## Equal-Cost Multi-Path

**ECMP** stands for **Equal-Cost Multi-Path**.

If a router learns multiple paths to the same destination through the same routing protocol and the routes have the same metric, multiple routes can be installed in the routing table and traffic can be load balanced across them.

Static routes can also be configured with equal costs to provide ECMP.

---

## Administrative Distance

**Administrative Distance (AD)** is used to compare routes to the same destination learned from **different sources or routing protocols**. A lower AD is preferred.

| Route source | AD |
| --- | ---: |
| Directly connected | **0** |
| Static | **1** |
| eBGP | **20** |
| EIGRP | **90** |
| IGRP | **100** |
| OSPF | **110** |
| IS-IS | **115** |
| RIP | **120** |
| External EIGRP | **170** |
| iBGP | **200** |
| Unusable | **255** |

<br>
A route with AD **255** is never installed in the routing table.

---

## Route Selection

When multiple routes exist to the same destination:

```text
Different routing protocols
        ↓
Compare Administrative Distance
        ↓
Lowest AD wins
```

```text
Same routing protocol
        ↓
Compare metric
        ↓
Lowest metric wins
```

If routes from the same protocol have equal metrics, ECMP may install multiple paths.

---

## Floating Static Routes

A **floating static route** is a static route configured with a higher AD than the preferred dynamically learned route. It remains available as a backup if the dynamic route disappears.

Configure a static route with an explicit AD:

```text
R1(config)# ip route DESTINATION-NETWORK SUBNET-MASK NEXT-HOP-IP AD
```

Example:

```text
R1(config)# ip route 10.0.0.0 255.0.0.0 10.0.13.2 115
```

- The AD must be **higher than the primary route's**, e.g. `111` to back up an OSPF route (110). IOS help calls this field `distance metric`, but it's the **AD**, not a routing metric.
- The floating route is **not shown in `show ip route`** while the primary route exists. It appears (e.g. `S 10.0.1.0/24 [111/0] via ...`) only after the primary route is lost.
- Configure one on **both** routers, or return traffic has no backup path.

Check the path traffic actually takes:

```text
R1# traceroute DESTINATION-IP        ! Cisco IOS
C:\> tracert DESTINATION-IP          ! Windows PC
```

Each Layer 3 hop on the way to the destination replies, so the output lists every router in the path.
