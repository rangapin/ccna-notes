# CCNA — Day 25: RIP and EIGRP

## RIP

**RIP** stands for **Routing Information Protocol**. It is a distance-vector IGP that uses **hop count** as its metric.

The maximum valid RIP hop count is **15**. A route at 16 hops is considered unreachable.

RIP uses two message types: **Request** and **Response**.

| Version | Address family | Key behavior |
| --- | --- | --- |
| **RIPv1** | IPv4 | Classful; does not support VLSM/CIDR; broadcasts updates |
| **RIPv2** | IPv4 | Classless; supports VLSM/CIDR; multicasts to **224.0.0.9** |
| **RIPng** | IPv6 | RIP Next Generation |

---

## RIPv2 Configuration

Enter RIP configuration mode and use RIPv2:

```text
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# no auto-summary
```

Enable RIP on interfaces belonging to the specified network:

```text
R1(config-router)# network NETWORK-ADDRESS
```

The RIP `network` command is classful: the configured address identifies a classful network, and RIP is enabled on matching interfaces.

Prevent an interface from sending RIP advertisements while still advertising its connected network:

```text
R1(config-router)# passive-interface INTERFACE-ID
```

Advertise a default route:

```text
R1(config-router)# default-information originate
```

Change RIP's administrative distance:

```text
R1(config-router)# distance AD
```

Change the maximum number of equal-cost paths:

```text
R1(config-router)# maximum-paths NUMBER-OF-PATHS
```

View routing-protocol information:

```text
R1# show ip protocols
```

---

## EIGRP

**EIGRP** stands for **Enhanced Interior Gateway Routing Protocol**.

EIGRP multicasts IPv4 messages to **224.0.0.10**. Neighboring EIGRP routers must use the same **AS number**.

EIGRP calculates its metric using several possible values. With the default K-values, the important inputs are:

- the bandwidth of the **slowest link** in the path
- the sum of the **delay of all links** in the path

Default K-values:

```text
K1 = 1
K2 = 0
K3 = 1
K4 = 0
K5 = 0
```

---

## EIGRP Configuration

Enter EIGRP configuration mode:

```text
R1(config)# router eigrp AS-NUMBER
```

Disable automatic summarization:

```text
R1(config-router)# no auto-summary
```

Enable EIGRP on matching interfaces:

```text
R1(config-router)# network NETWORK-ADDRESS [WILDCARD-MASK]
```

Prevent an interface from sending EIGRP messages:

```text
R1(config-router)# passive-interface INTERFACE-ID
```

Manually configure the router ID:

```text
R1(config-router)# eigrp router-id ROUTER-ID
```

EIGRP router-ID selection follows this order:

1. manually configured router ID
2. highest IP address on a loopback interface
3. highest IP address on a physical interface

---

## Wildcard Masks

EIGRP can use a **wildcard mask** with the `network` command.

A wildcard mask is the inverse of a subnet mask:

```text
Subnet mask:    255.255.255.0
Wildcard mask:    0.  0.  0.255
```

Calculate each octet with:

```text
255 - subnet-mask octet = wildcard-mask octet
```

Examples:

| Prefix | Subnet mask | Wildcard mask |
| ---: | --- | --- |
| `/24` | `255.255.255.0` | `0.0.0.255` |
| `/28` | `255.255.255.240` | `0.0.0.15` |
| `/25` | `255.255.255.128` | `0.0.0.127` |
| `/19` | `255.255.224.0` | `0.0.31.255` |
| `/21` | `255.255.248.0` | `0.0.7.255` |

---

## EIGRP Route Terms

| Term | Meaning |
| --- | --- |
| **Feasible Distance (FD)** | This router's metric to the destination |
| **Reported Distance (RD)** | A neighbor's metric to the destination; also called Advertised Distance |
| **Successor** | The best route to the destination |
| **Feasible Successor** | A loop-free alternate route that satisfies the feasibility condition |

The **feasibility condition** is:

```text
Neighbor's Reported Distance
            <
Successor's Feasible Distance
```

<br>
Only routes that meet this condition can be feasible successors.

EIGRP can perform **unequal-cost load balancing**, but only over routes that qualify as feasible successors. RIP and OSPF do not perform unequal-cost load balancing.
