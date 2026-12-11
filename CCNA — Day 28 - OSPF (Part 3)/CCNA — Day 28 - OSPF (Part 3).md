# CCNA — Day 28: OSPF (Part 3)

## Loopback Interfaces

A **loopback interface** is a virtual interface in a router.

It remains **up/up** unless it is manually shut down and is not dependent on any physical interface.

This makes a loopback useful as a consistent IP address for reaching or identifying a router even if a physical interface fails.

## OSPF Network Types

OSPF behavior depends on the network type of an interface.

| OSPF network type | Typical default interfaces | Dynamic neighbor discovery | DR/BDR election |
| --- | --- | --- | --- |
| **Broadcast** | Ethernet, FDDI | Yes | Yes |
| **Point-to-point** | PPP, HDLC | Yes | No |
| **Non-broadcast** | Frame Relay, X.25 | No | Yes |

## OSPF Broadcast Networks

Ethernet interfaces use the **broadcast** network type by default.

Routers dynamically discover neighbors and elect a **DR (Designated Router)** and **BDR (Backup Designated Router)**.

The remaining routers are called **DROthers**.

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

The default interface priority is **1**.

DR/BDR elections are **non-preemptive**.

Once elected, a new router with a better priority or router ID does not automatically replace the current DR or BDR.

## OSPF Point-to-Point Networks

Point-to-point links dynamically discover their neighbor but do **not** elect a DR or BDR.

PPP and HDLC serial interfaces use the OSPF point-to-point network type by default.

## Serial Interfaces

Cisco serial interfaces use **HDLC (cHDLC)** encapsulation by default.

A serial link has a **DCE (Data Communications Equipment)** side and a **DTE (Data Terminal Equipment)** side.

**The DCE side supplies the clock rate.**

| Command | Purpose |
| --- | --- |
| `R1# show controllers INTERFACE-ID` | Identify the DCE or DTE side |
| `R1(config-if)# clock rate BITS-PER-SECOND` | Set the clock rate on the DCE side |
| `R1(config-if)# encapsulation ppp` | Change the encapsulation to PPP |

## Manually Configuring OSPF Network Type

```text
R1(config-if)# ip ospf network TYPE
```

Examples of `TYPE` include `broadcast`, `point-to-point`, and `non-broadcast`.

The default Hello and Dead timers on OSPF non-broadcast networks are:

```text
Hello = 30 seconds
Dead  = 120 seconds
```

## OSPF Neighbor Requirements

| Check | Requirement for the links in these examples |
| --- | --- |
| OSPF area and IP subnet | Same area and subnet |
| Hello and Dead timers | Match on both ends |
| Authentication | Match when enabled |
| Router IDs | Must be **unique** |
| Process IDs | May differ because they are locally significant |

**Neighbours appear but never reach Full:** check for a mismatch in maximum transmission unit (MTU).

**Adjacency forms but routes are missing:** check whether the OSPF network types differ.

## OSPF Authentication

Enable authentication on an interface:

```text
R1(config-if)# ip ospf authentication
```

Configure the authentication password:

```text
R1(config-if)# ip ospf authentication-key PASSWORD
```

## Disabling the OSPF Process

Disable OSPF without deleting its configuration:

```text
R1(config-router)# shutdown
```

## OSPF LSA Types

| Type | Name | What it describes |
| ---: | --- | --- |
| **1** | Router LSA | A router and its links |
| **2** | Network LSA | A multi-access network with a DR |
| **5** | AS-External LSA | A route from outside the OSPF autonomous system |
