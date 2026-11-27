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

The delay isn't measured. It's a default value based on the interface bandwidth.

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
R1(config-router)# network 10.0.13.0 0.0.0.3        ! example: a /30 link
R1(config-router)# network 3.3.3.3 0.0.0.0          ! example: exactly one /32 address
R1(config-router)# network 0.0.0.0 255.255.255.255  ! every interface (lab shortcut, not for real networks)
```

The EIGRP `network` command uses a **wildcard mask**, not a subnet mask.

Check whether auto-summary is on with `show ip protocols`: "Automatic network summarization is in effect" means it's enabled. The default depends on the IOS version, so always configure `no auto-summary`.

Prevent an interface from sending EIGRP messages:

```text
R1(config-router)# passive-interface INTERFACE-ID
```

Make loopback interfaces passive too. No neighbor can ever be on a loopback, so sending EIGRP messages out of it wastes resources. The loopback's network is still advertised.

Manually configure the router ID:

```text
R1(config-router)# eigrp router-id ROUTER-ID
```

EIGRP router-ID selection follows this order:

1. manually configured router ID
2. highest IP address on a loopback interface
3. highest IP address on a physical interface

---

## Loopback Interfaces

A **loopback** is a virtual interface on the router. It's always **up/up** unless you shut it down manually.

```text
R1(config)# interface loopback NUMBER          ! shortcut: interface l0
R1(config-if)# ip address IP-ADDRESS SUBNET-MASK
R1(config-if)# ip address 1.1.1.1 255.255.255.255   ! example: /32 is typical
```

---

## EIGRP Verification

```text
R1# show ip protocols                  ! AS, network commands, passive interfaces, neighbors, variance
R1# show ip eigrp neighbors            ! neighbors and the interface they're on
R1# show ip route eigrp                ! only EIGRP routes (code D)
R1# show ip eigrp topology             ! successors AND feasible successors
```

`show ip route` can be filtered by source, e.g. `show ip route connected` or `show ip route static`.

EIGRP routes have the code **D** in the routing table. The topology table can hold several routes to one destination, but only the successor goes in the routing table.

In `show ip eigrp topology`, each route shows `(FD/RD)`: the left number is this router's **FD** and the right number is the neighbor's **RD**.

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
Only routes that meet this condition can be feasible successors. It's a **loop-prevention** mechanism: a route that meets it is guaranteed not to be looped.

Example from the lab: the successor's FD is 28,672 and the route via R3 has an RD of 28,416. 28,416 < 28,672, so the route via R3 is a feasible successor.

FD and RD are **metrics**. They are not related to **administrative distance**.

If several routes have the same lowest FD, they are **all successors**, and EIGRP does ECMP load balancing over them.

---

## Unequal-Cost Load Balancing (Variance)

EIGRP can perform **unequal-cost load balancing**. RIP and OSPF only load-balance over equal-cost routes.

```text
R1(config-router)# variance MULTIPLIER         ! default 1 = ECMP only
```

`variance 2` lets a feasible successor be used if its FD is **up to 2× the successor's FD**.

Example: the successor's FD is 28,672, so 28,672 × 2 = 57,344. The feasible successor's FD is 30,976 and 30,976 < 57,344, so both routes go into the routing table. More traffic is sent over the lower-metric path.

- Only **feasible successors** can be used. A route that fails the feasibility condition is never used, whatever the variance.
- `show ip protocols` shows the setting as "EIGRP maximum metric variance 1".
