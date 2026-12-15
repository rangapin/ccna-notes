# CCNA — Day 28: OSPF (Part 3)

## Loopback Interfaces

A **loopback** is a virtual interface that stays up independently of physical links unless shut down. Its address makes a stable router ID. Reaching it from another router still requires a working path.

## OSPF Network Types

OSPF behavior depends on the network type of an interface.

| OSPF network type | Typical default interfaces | Dynamic neighbor discovery | DR/BDR election |
| --- | --- | --- | --- |
| **Broadcast** | Ethernet | Yes | Yes |
| **Point-to-point** | PPP, HDLC | Yes | No |
| **Non-broadcast** | Legacy non-broadcast networks | No | Yes |

## OSPF Broadcast Networks

Ethernet interfaces use the **broadcast** network type by default.

Routers dynamically discover neighbors and elect a **DR (Designated Router)** and **BDR (Backup Designated Router)**.

The remaining routers are **DROthers**. Electing a DR and BDR reduces the number of Full adjacencies needed on a shared LAN. Each DROther synchronises with both elected routers.

| Neighbour pair | Expected state |
| --- | --- |
| DROther ↔ DR | Full |
| DROther ↔ BDR | Full |
| DROther ↔ DROther | 2-Way |

**Two DROthers staying at 2-Way is normal.**

Messages sent specifically to the DR and BDR use multicast address **224.0.0.6**.

## DR and BDR Election

The election uses this order:

1. highest **OSPF interface priority**
2. highest **OSPF router ID**

Default priority is **1**. Priority **0** makes that interface ineligible for either role.

### A higher-priority router joins late

| Event | DR | BDR | Why |
| --- | --- | --- | --- |
| R1 and R2 already elected | R1 | R2 | Both have priority 1 |
| R3 joins with priority 100 | R1 | R2 | Elections are **non-preemptive** |
| R1 fails | R2 | R3 | The BDR takes over first. The remaining eligible routers elect a new BDR. |

> **Memory aid:** **Priority first, router ID second, zero ineligible.** A better newcomer waits. If the DR fails, the BDR takes over first.

## OSPF Point-to-Point Networks

Point-to-point links dynamically discover their neighbor but do **not** elect a DR or BDR.

PPP and HDLC serial interfaces use the OSPF point-to-point network type by default.

## Manually Configuring OSPF Network Type

```text
R1(config-if)# ip ospf network TYPE
```

Examples of `TYPE` include `broadcast`, `point-to-point`, and `non-broadcast`.

## OSPF Neighbor Requirements

| Check | Requirement for the links in these examples |
| --- | --- |
| OSPF area and IP subnet | Same area and subnet |
| Hello and Dead timers | Match on both ends |
| Authentication | Match when enabled |
| Router IDs | Must be **unique** |
| Process IDs | May differ because they are locally significant |

**Stuck in ExStart or Exchange:** compare the maximum transmission unit (MTU) on both interfaces. In `show ip ospf neighbor`, check the roles before treating 2-Way as a fault.

**Adjacency forms but routes are missing:** check whether the OSPF network types differ.

## Disabling the OSPF Process

Disable OSPF without deleting its configuration:

```text
R1(config-router)# shutdown
```

## OSPF LSA Types

| Type | Name | Originator | Describes |
| ---: | --- | --- | --- |
| 1 | Router | Each OSPF router | Its links in the area |
| 2 | Network | DR | A transit network and the routers attached to it |
| 5 | AS-External | ASBR | An external route introduced into OSPF |

