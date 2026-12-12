# CCNA — Day 26: OSPF (Part 1)

**OSPF (Open Shortest Path First)** is a link-state Interior Gateway Protocol (IGP).

**OSPFv2** is normally used for IPv4.

**OSPFv3** is used for IPv6.

## From link information to a route

| Term | What it does |
| --- | --- |
| **LSA** — Link State Advertisement | Describes link-state information that a router shares |
| **LSDB** — Link State Database | Stores the LSAs for an area |
| **SPF** — Shortest Path First | Calculates the best paths from that database |

SPF is also known as **Dijkstra’s algorithm**.

### LSA flooding

```text
Router creates an LSA
        ↓
Neighbours flood it throughout the area
        ↓
Routers update their LSDBs
        ↓
Each router runs SPF and selects its best paths
```

Routers in the same area build matching link-state databases.

Each router calculates paths from **its own position** in that map.

**Timer clarification:** the standard 30-minute interval is for refreshing self-originated LSAs, not for expiring them.

## OSPF Areas

An **OSPF area** is a set of routers and links that share the same LSDB.

Large OSPF networks can be divided into areas to reduce the amount of link-state information each router must process.

**Area 0** is the **backbone area**.

In a multi-area design, other areas connect to the backbone.

| Router type | Meaning |
| --- | --- |
| **Internal router** | All OSPF interfaces are in the same area |
| **Backbone router** | Has an interface in Area 0 |
| **ABR** | Area Border Router; has interfaces in multiple OSPF areas |
| **ASBR** | Autonomous System Boundary Router; connects the OSPF domain to an external network |

> **Memory aid:** **ABR** crosses an area border. **ASBR** introduces routes from outside the OSPF domain.

The lesson recommends connecting an ABR to **two areas**.

This is a design recommendation, not a protocol limit.

An **intra-area route** reaches a destination inside the same OSPF area.

An **interarea route** reaches a destination in another OSPF area.

A single-area OSPF deployment does **not** have to use Area 0.

## Enable OSPF on the right interfaces

R1’s G0/0 (`10.0.12.1/30`) faces R2. G0/1 (`192.168.1.1/24`) faces the user LAN.

```text
R1(config)# router ospf 1
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0
R1(config-router)# network 192.168.1.0 0.0.0.255 area 0
R1(config-router)# passive-interface g0/1
```

The `network` statements select **local interfaces** by IP address and assign them to Area 0. Process ID 1 is local. R2 can use process ID 20 as long as both ends agree on the area and other neighbour requirements.

## Passive interfaces

| Interface | Sends Hellos? | Network advertised? |
| --- | --- | --- |
| G0/0 towards R2 | Yes | Yes |
| G0/1 towards users | No | Yes |

Check `show ip ospf neighbor` on R1 for R2 on G0/0. On R2, look for `O 192.168.1.0/24` in `show ip route`. R2 can learn the LAN even though R1 sends no Hellos to users.

## Default Route Advertisement

Advertise an existing default route into OSPF:

```text
R1(config-router)# default-information originate
```

## OSPF Router ID

The OSPF **router ID** is a 32-bit value written in dotted-decimal format.

It identifies the OSPF router.

Selection order:

1. manually configured router ID
2. highest IP address on a loopback interface
3. highest IP address on a physical interface

Configure it manually:

```text
R1(config-router)# router-id 1.1.1.1
```

In the lab, restarting a running OSPF process applies a changed router ID. This temporarily drops its adjacencies.

```text
R1# clear ip ospf process
```

## Other OSPF Settings

Change OSPF's local administrative distance:

```text
R1(config-router)# distance AD
```

Configure the maximum number of equal-cost paths used for ECMP:

```text
R1(config-router)# maximum-paths NUMBER
```
