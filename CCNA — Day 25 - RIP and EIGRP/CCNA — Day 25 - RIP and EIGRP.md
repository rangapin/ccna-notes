# CCNA — Day 25: RIP and EIGRP

## RIP

**RIP** stands for **Routing Information Protocol**.

It is a distance-vector IGP that uses **hop count** as its metric.

The maximum valid RIP hop count is **15**.

A route at 16 hops is considered unreachable.

| Version | Address family | Key behavior |
| --- | --- | --- |
| **RIPv1** | IPv4 | Classful; does not support VLSM/CIDR; broadcasts updates |
| **RIPv2** | IPv4 | Classless; supports VLSM/CIDR; multicasts updates |
| **RIPng** | IPv6 | RIP Next Generation |

## RIPv2 Configuration

Enter RIP configuration mode and use RIPv2:

```text
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# no auto-summary
```

Use `network IP-ADDRESS` to enable RIP on interfaces in the matching classful network.

Check the active routing protocols with `show ip protocols` in privileged EXEC mode.

## EIGRP

**EIGRP** stands for **Enhanced Interior Gateway Routing Protocol**.

Neighboring EIGRP routers must use the same **AS number**.

EIGRP calculates its metric using several possible values.

By default, the important inputs are:

- the bandwidth of the **slowest link** in the path
- the sum of the **delay of all links** in the path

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

A feasible successor provides a loop-free backup when the neighbour’s reported distance is lower than the current feasible distance. EIGRP can also use unequal-cost paths with `variance` when the required conditions are met.

RIP and OSPF do not perform unequal-cost load balancing.
