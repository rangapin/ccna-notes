# CCNA — Day 28: OSPF (Part 3)

## Loopback Interfaces

A **loopback interface** is a virtual interface in a router. It remains **up/up** unless it is manually shut down and is not dependent on any physical interface.

This makes a loopback useful as a consistent IP address for reaching or identifying a router even if a physical interface fails.

```text
R1
 |\
 | \ physical links can fail
 |
L0: 1.1.1.1
   virtual / stable
```

---

## OSPF Network Types

OSPF behavior depends on the network type of an interface.

| OSPF network type | Typical default interfaces | Dynamic neighbor discovery | DR/BDR election |
| --- | --- | --- | --- |
| **Broadcast** | Ethernet, FDDI | Yes | Yes |
| **Point-to-point** | PPP, HDLC | Yes | No |
| **Non-broadcast** | Frame Relay, X.25 | No | Yes |

---

## OSPF Broadcast Networks

Ethernet interfaces use the **broadcast** network type by default.

Routers dynamically discover neighbors and elect a **DR (Designated Router)** and **BDR (Backup Designated Router)**.

The remaining routers are called **DROthers**.

```text
             DR
           / | \
          /  |  \
      DROther BDR DROther
```

<br>
DROthers form a **Full** adjacency with the DR and BDR, but remain in the **2-Way** state with other DROthers.

Messages sent specifically to the DR and BDR use multicast address **224.0.0.6**.

---

## DR and BDR Election

The election uses this order:

1. highest **OSPF interface priority**
2. highest **OSPF router ID**

The default interface priority is **1**.

If no other router is on the segment, the router becomes DR and there is **no BDR**.

DR/BDR elections are **non-preemptive**. Once elected, a new router with a better priority or router ID does not automatically replace the current DR or BDR.

---

## OSPF Point-to-Point Networks

Point-to-point links dynamically discover their neighbor but do **not** elect a DR or BDR.

PPP and HDLC serial interfaces use the OSPF point-to-point network type by default.

---

## Serial Interfaces

Cisco serial interfaces use **HDLC (cHDLC)** encapsulation by default.

A serial link has a **DCE (Data Communications Equipment)** side and a **DTE (Data Terminal Equipment)** side. The DCE side supplies the clock rate.

Configure the clock rate on the DCE side:

```text
R1(config-if)# clock rate BPS
R1(config-if)# clock rate 128000          ! example: 128 kbps
```

Check whether an interface is DCE or DTE:

```text
R1# show controllers INTERFACE-ID
```

Change the encapsulation to PPP:

```text
R1(config-if)# encapsulation ppp
```

---

## Manually Configuring OSPF Network Type

```text
R1(config-if)# ip ospf network {broadcast | point-to-point | non-broadcast}
```

Pick one of the three network types.

The default Hello and Dead timers on OSPF non-broadcast networks are:

```text
Hello = 30 seconds
Dead  = 120 seconds
```

---

## OSPF Neighbor Requirements

Several settings must be compatible for routers to form a working OSPF adjacency.

Important requirements include:

- interfaces must be in the same OSPF area
- interfaces must be in the same IP subnet
- Hello and Dead timers must match
- router IDs must be unique
- authentication settings must match when authentication is used

Change the timers on an interface, or use `no` to return to the defaults:

```text
R1(config-if)# ip ospf hello-interval SECONDS
R1(config-if)# ip ospf dead-interval SECONDS
R1(config-if)# no ip ospf hello-interval        ! back to default
R1(config-if)# no ip ospf dead-interval
```

Matching OSPF process IDs are **not** required because process IDs are locally significant.

If interface **MTU** settings do not match, routers can become neighbors but fail to reach the Full state.

A network-type mismatch can allow an adjacency to form while preventing OSPF routes from being learned correctly. In the lab, R3 (point-to-point) and R4 (broadcast) were **FULL** neighbors, but R4 didn't learn R3's LAN. The fix was `no ip ospf network point-to-point` on R3.

### Troubleshooting

`show ip ospf interface INTERFACE-ID` shows most of what must match: IP/subnet, area, **network type**, **Hello/Dead timers**, and DR/BDR. Compare it on both ends.

| Symptom | Check |
| --- | --- |
| Not neighbors at all | area, subnet, Hello/Dead timers, authentication, unique router IDs |
| FULL neighbors but missing routes | OSPF network type mismatch |
| Stuck before Full | MTU mismatch |
| `default-information originate` configured but no default route learned | the ASBR has **no default route** to advertise (check `show ip route`) |

<br>
View only the OSPF part of the config:

```text
R1# show running-config | section ospf
```

Other output filters: `| include TEXT` (only matching lines) and `| exclude TEXT` (hide matching lines). For example, `show ip interface brief | exclude unassigned` lists only interfaces that have an IP.

---

## OSPF Authentication

Enable authentication on an interface:

```text
R1(config-if)# ip ospf authentication
```

Configure the authentication password:

```text
R1(config-if)# ip ospf authentication-key PASSWORD
```

---

## Disabling the OSPF Process

Disable OSPF without deleting its configuration:

```text
R1(config-router)# shutdown
```

---

## OSPF LSA Types

Three LSA types introduced here are:

| Type | Name |
| ---: | --- |
| **1** | Router LSA |
| **2** | Network LSA |
| **5** | AS-External LSA |

Type 1 LSAs describe a router and its links. Type 2 LSAs are generated for multi-access networks with a DR. Type 5 LSAs advertise routes from outside the OSPF autonomous system.

- Every router generates its own Type 1 LSA.
- The **DR** of each multi-access network generates the Type 2 LSA.
- A Type 5 LSA is created when an ASBR advertises a default route with `default-information originate`.

In `show ip ospf database` these are shown as **Router Link States** (Type 1), **Net Link States** (Type 2) and **Type-5 AS External Link States**. All routers in an area have the same LSDB, so you can check it on any of them.
