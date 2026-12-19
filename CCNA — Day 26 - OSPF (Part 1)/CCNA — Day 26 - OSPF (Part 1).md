# Open Shortest Path First (OSPF) — Part 1

**OSPF** is a link-state interior gateway protocol. It uses Dijkstra's Shortest Path First (SPF) algorithm to calculate the lowest-cost paths.

OSPFv2 is normally used for IPv4; OSPFv3 supports IPv6. Default AD = 110; IP protocol number = 89.

## 1. How OSPF learns routes

| Term | Meaning |
| --- | --- |
| LSA (Link-State Advertisement) | Information describing links and reachability |
| LSDB (Link-State Database) | Collection of LSAs for an area |

1. Routers discover neighbors and establish adjacencies.
2. They flood LSAs and synchronize their LSDBs within the area.
3. Each router runs SPF against the LSDB and installs its best routes.

LSAs are refreshed every 30 minutes by default (maximum LSA age is 60 minutes). Changes trigger updates rather than waiting for the refresh.

## 2. OSPF areas

An **area** is a collection of routers and links sharing the same area LSDB. Areas reduce topology database size, flooding and SPF processing.

| Term | Meaning |
| --- | --- |
| Backbone (area 0) | Connects other areas |
| Internal router | All OSPF interfaces in one area |
| Backbone router | At least one interface in area 0 |
| Area Border Router (ABR) | Connects areas, normally to area 0; separate LSDB per area |
| Autonomous System Boundary Router (ASBR) | Introduces external routes into OSPF |

All non-backbone areas must connect logically to area 0 in a multi-area design. Prefer keeping an ABR in only two areas in simple designs. A single-area network can use a nonzero area, though area 0 is standard practice.

| Route type | IOS code |
| --- | --- |
| Intra-area (same area) | O |
| Inter-area (different area) | O IA |
| External | O E1 / O E2 |

## 3. Basic single-area configuration

Example R1: LAN 192.168.1.0/24 on G0/0, transit 10.0.12.0/30 on G0/1, router ID 1.1.1.1.

```
R1(config)# interface loopback0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
R1(config-if)# exit
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 192.168.1.0 0.0.0.255 area 0
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0
R1(config-router)# network 1.1.1.1 0.0.0.0 area 0
R1(config-router)# passive-interface g0/0
R1(config-router)# passive-interface loopback0
```

- Process ID (1) is locally significant; neighboring routers do not need matching numbers.
- `network` matches local interface IPs with a wildcard mask, enables OSPF and places them in the specified area. The actual interface prefix is advertised, not necessarily the prefix used in the network command.
- Passive interfaces advertise their connected networks but send no OSPF Hellos and form no neighbors.

Configure the peer's transit interface for the same area. Use a unique router ID and appropriate networks on each router.

### Router ID selection

1. Manually configured router ID.
2. Highest loopback IPv4 address.
3. Highest active physical IPv4 address.

This is a 32-bit identifier, not necessarily a reachable address. To apply a changed router ID on an already running process, `clear ip ospf process` (disrupts adjacencies).

## 4. Advertise a default route

R1 has external connectivity through 203.0.113.2.

```
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
R1(config)# router ospf 1
R1(config-router)# default-information originate
```

R1 becomes an ASBR and advertises the default route to OSPF neighbors as an external route (normally O*E2). The default route must exist in R1's routing table unless using `default-information originate always`.

Do not enable OSPF on the Internet-facing link just to advertise a default route.

## 5. Verify OSPF

| Command | Check |
| --- | --- |
| `show ip protocols` | Process ID, router ID, networks, passive interfaces |
| `show ip ospf neighbor` | Neighbors and their states |
| `show ip ospf interface brief` | Interfaces, areas and costs |
| `show ip ospf database` | LSDB |
| `show ip route ospf` | Learned OSPF routes |

`distance value` and `maximum-paths number` under the OSPF process change AD and ECMP path limit respectively.
