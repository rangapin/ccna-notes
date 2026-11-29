# Day 28 — OSPF (Part 3)

## OSPF Network Types

| Type | Typical link | Discovery | DR/BDR | Default Hello/Dead |
| --- | --- | --- | --- | --- |
| Broadcast | Ethernet | Dynamic | Yes | 10/40 seconds |
| Point-to-point | PPP or HDLC | Dynamic | No | 10/40 seconds |
| Non-broadcast | Legacy NBMA | Manually configured neighbours | Yes | 30/120 seconds |

Set the type under the interface with `ip ospf network broadcast`, `point-to-point` or `non-broadcast`. Use matching settings across the link. On a classic back-to-back serial link, the **DCE** side supplies clocking using `clock rate BPS`. Check the cable role with `show controllers INTERFACE_ID` and match encapsulation on both ends.

OSPF normally advertises a loopback as a **/32**. On IOS, setting its network type to point-to-point can advertise the configured mask instead.

## Designated Router Election

On a broadcast segment, the highest interface priority wins, with highest **router ID** breaking a tie. Default priority is **1**. Set `ip ospf priority PRIORITY` on the interface; **0** makes it ineligible and **255** is the maximum.

The election is **non-preemptive**. A new higher-priority router waits for a vacancy. If the DR fails, the BDR takes over and the remaining eligible routers elect a new BDR.

DROTHER routers form Full adjacencies with the DR and BDR. Two DROTHER routers normally stay at **2-Way** with each other. Updates from a DROTHER commonly go to **`224.0.0.6`** (AllDRouters); the DR floods to **`224.0.0.5`** (AllSPFRouters).

## Adjacency Checks

| Symptom | Check |
| --- | --- |
| No neighbour | Area, subnet on broadcast links, timers, authentication, unique router IDs and passive settings |
| Stuck at ExStart or Exchange | Interface MTU and database exchange |
| Full but missing routes | Network type, advertised prefixes and LSDB |
| Missing advertised default | Default route on the ASBR and `default-information originate` |

Use `show ip ospf interface INTERFACE_ID` for network type, priority and timers. `ip ospf hello-interval SECONDS` and `ip ospf dead-interval SECONDS` override the timers. With OSPF authentication, match the method and key on the peers. Classic `ip ospf authentication` with `ip ospf authentication-key PASSWORD` uses simple authentication. IOS process `shutdown`, where supported, takes down that OSPF process.

## LSA Types

| Type | Originator | Describes |
| ---: | --- | --- |
| 1 — Router | Each router | Local OSPF links within an area |
| 2 — Network | DR | Attached routers on the multiaccess network |
| 5 — AS-External | ASBR | Routes imported from outside OSPF |

Inspect LSAs with `show ip ospf database` and adjacencies with `show ip ospf neighbor`.
