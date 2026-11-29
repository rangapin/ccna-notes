# Day 26 — OSPF (Part 1)

## Link-State Routing

**OSPF** (Open Shortest Path First) is a link-state interior gateway protocol. OSPFv2 routes IPv4. Routers flood **link-state advertisements (LSAs)** and store them in a **link-state database (LSDB)**. The routers in an area synchronise that area's database and run Dijkstra's **shortest path first (SPF)** algorithm independently.

OSPF uses IP protocol **89**. On Cisco IOS, its default administrative distance is **110**, and intra-area routes appear as **O**. Common LSA refresh and maximum age values are **30** and **60 minutes**.

## Areas and Router Roles

| Role | Meaning |
| --- | --- |
| Internal router | All OSPF interfaces are in one area |
| Backbone router | Has an interface in Area 0 |
| Area Border Router (ABR) | Connects areas and maintains an LSDB for each attached area |
| Autonomous System Boundary Router (ASBR) | Originates external routing information into OSPF |

**Area 0** is the backbone. In a normal multi-area design, other areas connect through it. Separate areas bound the scope of area-specific flooding and SPF calculations.

## Single-Area Configuration

```text
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0
R1(config-router)# network 192.168.1.0 0.0.0.255 area 0
R1(config-router)# passive-interface g0/1
```

Assume `G0/1` is the host LAN. A **passive interface** can advertise its connected prefix without sending OSPF Hellos or forming neighbours on that link. The `network` statements match **local interface addresses** and assign each matched interface to an area. The process ID is local to the router.

OSPF picks its **router ID** in this order: manually configured ID, highest eligible loopback IPv4 address, then highest eligible physical interface IPv4 address. Router IDs must be unique. An existing process may require `clear ip ospf process` to apply a change, which restarts adjacencies.

### Advertise a Default Route

Configure a working default route on the ASBR, then enter `default-information originate` under `router ospf`. Other routers commonly show the result as **O*E2**. The `always` option can advertise a default even when the local route is absent.

| Command | Check |
| --- | --- |
| `show ip ospf neighbor` | Adjacencies |
| `show ip ospf interface brief` | Enabled interfaces, areas and costs |
| `show ip ospf database` | LSDB and LSA types |
| `show ip route ospf` | Installed OSPF routes |
| `show ip protocols` | Router ID, configured networks and passive interfaces |
