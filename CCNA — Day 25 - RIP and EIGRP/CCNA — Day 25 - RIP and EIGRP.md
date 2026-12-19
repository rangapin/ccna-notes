# RIP and EIGRP

RIP and EIGRP are distance-vector interior gateway protocols. OSPF is the main CCNA dynamic-routing configuration topic, but understand how these protocols select routes.

## 1. Routing Information Protocol (RIP)

RIP uses **hop count** as its metric. Maximum usable metric: 15 hops; 16 means unreachable. Request messages ask for routes; Response messages advertise routes (periodic updates by default every 30 seconds).

| Version | Addressing | Updates |
| --- | --- | --- |
| RIPv1 | Classful; no subnet mask, VLSM unsupported | Broadcast |
| RIPv2 | Classless; supports CIDR/VLSM | 224.0.0.9 multicast |
| RIPng | IPv6 | IPv6 multicast |

### Configure RIPv2

```
R1(config)# router rip
R1(config-router)# version 2
R1(config-router)# no auto-summary
R1(config-router)# network 10.0.0.0
R1(config-router)# network 192.168.1.0
R1(config-router)# passive-interface g0/0
```

- `network` enables RIP on interfaces in the specified **classful** major network. It does not configure interface IPs.
- `no auto-summary` disables automatic classful summarization.
- `passive-interface` stops sending RIP updates out the selected interface; its network is still advertised through other RIP interfaces.

If R1 has a default route to an upstream router, `default-information originate` under RIP advertises a default into RIP.

## 2. Enhanced Interior Gateway Routing Protocol (EIGRP)

Originally Cisco proprietary; parts were later published openly. Uses IP protocol 88 and IPv4 multicast 224.0.0.10.

Default composite metric: bandwidth of the **slowest link** plus cumulative delay of the path.

| K-value | Default |
| --- | ---: |
| K1 (bandwidth) | 1 |
| K3 (delay) | 1 |
| K2, K4, K5 | 0 |

Internal EIGRP AD = 90; external EIGRP AD = 170.

### Configure EIGRP

Example R1: G0/0 LAN 192.168.1.0/24, G0/1 transit 10.0.12.0/30, Loopback0 1.1.1.1/32.

```
R1(config)# interface loopback0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
R1(config-if)# exit
R1(config)# router eigrp 100
R1(config-router)# no auto-summary
R1(config-router)# network 192.168.1.0 0.0.0.255
R1(config-router)# network 10.0.12.0 0.0.0.3
R1(config-router)# network 1.1.1.1 0.0.0.0
R1(config-router)# passive-interface g0/0
R1(config-router)# passive-interface loopback0
R1(config-router)# eigrp router-id 1.1.1.1
```

Both neighboring routers must use the same EIGRP AS number (100 here) and compatible K-values. Passive interfaces advertise their connected networks but do not form EIGRP adjacencies.

**Wildcard mask** = inverse of subnet mask. A 0 bit must match; a 1 bit can vary. 0.0.0.0 matches one exact interface IP. Omitting the wildcard in classic EIGRP enables the classful network.

Router ID election: manually configured → highest loopback IP → highest active physical interface IP.

## 3. EIGRP path selection

| Term | Meaning |
| --- | --- |
| Feasible distance (FD) | Local best path metric to destination (simplified course definition) |
| Reported distance (RD) | Neighbor's advertised metric to destination |
| Successor | Best route |
| Feasible successor | Loop-free backup meeting feasibility condition |

**Feasibility condition:** neighbor's RD must be lower than the successor's FD. This identifies a safe backup path.

EIGRP supports unequal-cost load balancing using `variance`.

| Path | Total metric | RD | Eligible? |
| --- | ---: | ---: | --- |
| Successor | 100 | 60 | Yes |
| Alternate A | 150 | 80 | Yes |
| Alternate B | 180 | 110 | No (RD too high) |

```
R1(config-router)# variance 2
```

With variance 2, the metric threshold is twice the best metric (200); A can be included, B cannot because it fails feasibility. Default variance = 1 (equal-cost only). Traffic is balanced in proportion to path metrics.

## 4. Verify routing

| Command | Check |
| --- | --- |
| `show ip protocols` | Protocol settings, router ID, networks, passive interfaces |
| `show ip route` | R (RIP), D (EIGRP), D EX (external EIGRP) |
| `show ip eigrp neighbors` | Adjacencies |
| `show ip eigrp topology` | FD, RD and feasible successors |
| `show ip route 192.168.4.0` | Installed next hops |

Under the routing process, `distance value` adjusts AD and `maximum-paths number` controls how many routes can be installed for load balancing.
