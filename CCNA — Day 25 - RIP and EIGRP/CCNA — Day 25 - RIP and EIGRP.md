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
R1(config)# router eigrp AS-NUMBER
R1(config-router)# no auto-summary
R1(config-router)# network IP-ADDRESS [WILDCARD-MASK]
```

`no auto-summary` disables automatic summarisation.

The `network` command enables EIGRP on matching interfaces.

The brackets mean the wildcard mask is **optional**.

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

## EIGRP Route Terms

| Term | Meaning |
| --- | --- |
| **Feasible Distance (FD)** | This router's metric to the destination |
| **Reported Distance (RD)** | A neighbor's metric to the destination; also called Advertised Distance |
| **Successor** | The best route to the destination |
| **Feasible Successor** | A loop-free alternate route that satisfies the feasibility condition |

### Feasibility condition

**Neighbour’s RD < successor’s FD**

Compare the neighbour’s reported metric with the feasible distance, not with another neighbour’s reported metric.

The inequality is strict: **equal is not enough**.

Only routes that meet this condition can be feasible successors.

EIGRP can perform **unequal-cost load balancing**, but only over routes that qualify as feasible successors.

RIP and OSPF do not perform unequal-cost load balancing.
