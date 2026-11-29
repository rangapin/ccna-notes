# Day 25 — RIP and EIGRP

## RIP

**Routing Information Protocol (RIP)** uses hop count. **15** is the maximum reachable metric and **16** means unreachable. Updates are sent every **30 seconds** by default. Cisco IOS shows RIP routes with code **R**, with default AD **120**.

| Version | Behaviour |
| --- | --- |
| RIPv1 | Classful IPv4 updates, broadcast to `255.255.255.255` |
| RIPv2 | Carries IPv4 subnet masks for CIDR and VLSM, normally multicasts to `224.0.0.9` |
| RIPng | RIP for IPv6 |

### RIPv2 on IOS

```text
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# no auto-summary
R1(config-router)# network 10.0.0.0
R1(config-router)# network 172.16.0.0
R1(config-router)# passive-interface g2/0
```

RIP uses classful major networks in `network` statements to select local interfaces. With RIPv2 and auto-summary disabled, it advertises their actual subnet prefixes. A passive LAN interface suppresses outgoing updates while its prefix can still be advertised through other interfaces.

To originate a default route, use `default-information originate` under RIP and ensure the intended upstream default path works. Use `show ip protocols` and `show ip route rip` to verify settings and installed routes.

## EIGRP

**Enhanced Interior Gateway Routing Protocol (EIGRP)** uses the Diffusing Update Algorithm (DUAL). Its classic default metric uses minimum path bandwidth and cumulative delay (`K1 = K3 = 1`; the other classic K-values are `0`). IPv4 EIGRP multicasts to **`224.0.0.10`**. IOS displays **`D`** for internal routes (AD **90**) and **`D EX`** for external routes (AD **170**).

### Classic EIGRP on IOS

```text
R1(config)# router eigrp 1
R1(config-router)# eigrp router-id 1.1.1.1
R1(config-router)# no auto-summary
R1(config-router)# network 10.0.13.0 0.0.0.3
R1(config-router)# network 172.16.1.0 0.0.0.15
R1(config-router)# passive-interface g2/0
```

Neighbours use the same EIGRP AS number and compatible metric settings. A passive LAN interface prevents neighbour formation there while allowing its prefix to be advertised through other interfaces. A loopback can provide a stable address. Create it with `interface loopback NUMBER` and assign a unique address, often with a `/32` mask.

### Wildcard Masks

A wildcard mask tells IOS which **local interface address bits** to compare. **0** means match and **1** means ignore. For a contiguous subnet mask, subtract each octet from 255.

| Prefix | Subnet mask | Wildcard |
| --- | --- | --- |
| `/24` | `255.255.255.0` | `0.0.0.255` |
| `/28` | `255.255.255.240` | `0.0.0.15` |
| `/30` | `255.255.255.252` | `0.0.0.3` |
| `/32` | `255.255.255.255` | `0.0.0.0` |

The statement `network 172.16.1.0 0.0.0.15` matches addresses with a last octet of 0–15. IOS advertises the selected interface's actual subnet.

### DUAL and Unequal-Cost Paths

| Term | Meaning |
| --- | --- |
| Successor | Best next hop to the destination |
| Reported distance (RD) | Neighbour's advertised metric to that destination |
| Feasible distance (FD) | Lowest known metric since the route last became passive |
| Feasible successor | Loop-free alternate whose RD is strictly lower than the local FD |

The default `variance 1` permits equal-cost paths. `variance MULTIPLIER` can install eligible unequal-cost paths within the multiplier threshold. With a best metric of **28,672**, `variance 2` sets a threshold of **57,344**. An alternate with metric **30,976** qualifies only if its reported distance is lower than the feasible distance.

Use `show ip eigrp neighbors` for adjacencies, `show ip eigrp topology` for successor and feasible paths, and `show ip route eigrp` for installed routes.
