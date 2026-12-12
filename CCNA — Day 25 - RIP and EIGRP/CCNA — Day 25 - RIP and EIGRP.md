# CCNA — Day 25: RIP and EIGRP

## RIP

**RIP** stands for **Routing Information Protocol**.

It is a distance-vector IGP that uses **hop count** as its metric.

The maximum valid RIP hop count is **15**.

A route at 16 hops is considered unreachable.

RIP uses two message types: **Request** and **Response**.

| Version | Address family | Key behavior |
| --- | --- | --- |
| **RIPv1** | IPv4 | Classful; does not support VLSM/CIDR; broadcasts updates |
| **RIPv2** | IPv4 | Classless; supports VLSM/CIDR; multicasts to **224.0.0.9** |
| **RIPng** | IPv6 | RIP Next Generation |

## RIPv2 Configuration

Enter RIP configuration mode and use RIPv2:

```text
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# no auto-summary
```

The RIP `network` command matches interfaces by **classful network**, even when RIPv2 carries classless route information.

| Router configuration command | Purpose |
| --- | --- |
| `network IP-ADDRESS` | Enable RIP on interfaces in the classful network |
| `passive-interface INTERFACE-ID` | Stop sending updates on that interface while still advertising its network elsewhere |
| `default-information originate` | Advertise a default route |
| `distance AD` | Change RIP’s administrative distance |
| `maximum-paths NUMBER` | Limit the number of equal-cost paths |

Check the active routing protocols with `show ip protocols` in privileged EXEC mode.

## EIGRP

**EIGRP** stands for **Enhanced Interior Gateway Routing Protocol**.

EIGRP multicasts IPv4 messages to **224.0.0.10**.

Neighboring EIGRP routers must use the same **AS number**.

EIGRP calculates its metric using several possible values.

With the default K-values, the important inputs are:

- the bandwidth of the **slowest link** in the path
- the sum of the **delay of all links** in the path

Default K-values: **K1 = 1, K2 = 0, K3 = 1, K4 = 0, K5 = 0**.

## EIGRP configuration

```text
R1(config)# router eigrp 100
R1(config-router)# no auto-summary
R1(config-router)# network 10.0.12.0 0.0.0.3
R1(config-router)# network 1.1.1.1 0.0.0.0
R1(config-router)# passive-interface loopback 1
```

The first `network` matches local interfaces in `10.0.12.0/30`. The second matches only `1.1.1.1`, assigned here to Loopback1. Its network is advertised while neighbour discovery stays off on the loopback.

The wildcard is optional. `no auto-summary` disables automatic summarisation.

| Router configuration command | Purpose |
| --- | --- |
| `passive-interface INTERFACE-ID` | Stop sending EIGRP messages on the interface |
| `eigrp router-id A.B.C.D` | Set the router ID manually |

EIGRP router-ID selection follows this order:

1. manually configured router ID
2. highest IP address on a loopback interface
3. highest IP address on a physical interface

## Wildcard Masks

EIGRP can use a **wildcard mask** with the `network` command.

To match a subnet, subtract each subnet mask octet from **255**.

```text
  255.255.255.255
− 255.255.255.0     /24 subnet mask
=   0.  0.  0.255   wildcard mask
```

| Prefix | Subnet mask | Wildcard mask |
| ---: | --- | --- |
| `/24` | `255.255.255.0` | `0.0.0.255` |
| `/28` | `255.255.255.240` | `0.0.0.15` |
| `/25` | `255.255.255.128` | `0.0.0.127` |
| `/19` | `255.255.224.0` | `0.0.31.255` |
| `/21` | `255.255.248.0` | `0.0.7.255` |

> **Memory aid:** Each mask octet and its wildcard add up to **255**. For /21, **248 + 7 = 255**, so the wildcard is `0.0.7.255`.

## EIGRP Route Terms

| Term | Meaning |
| --- | --- |
| **Feasible Distance (FD)** | This router's metric to the destination |
| **Reported Distance (RD)** | A neighbor's metric to the destination; also called Advertised Distance |
| **Successor** | The best route to the destination |
| **Feasible Successor** | A loop-free alternate route that satisfies the feasibility condition |

### Feasibility condition

**Neighbour’s RD < successor’s FD**

Suppose the current FD is **100**.

| Alternate via | Neighbour’s RD | Total metric via neighbour | Eligible backup? |
| --- | ---: | ---: | --- |
| R2 | 80 | 140 | Yes, 80 < 100 |
| R3 | 100 | 120 | No, equality fails |

R3 offers the cheaper alternate, but only R2 passes the loop-free test. EIGRP can use unequal-cost paths with `variance` when they meet the feasibility and metric requirements.

RIP and OSPF do not perform unequal-cost load balancing.
