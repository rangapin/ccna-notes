# CCNA — Day 26: OSPF (Part 1)

## OSPF

**OSPF** stands for **Open Shortest Path First**. It is a **link-state IGP**.

- **OSPFv2** is normally used for IPv4.
- **OSPFv3** is used for IPv6.

OSPF routers advertise information about their links using **LSAs (Link State Advertisements)**. LSAs are stored in the **LSDB (Link State Database)**.

Each router uses the LSDB to build a map of the network and runs the **Shortest Path First (SPF)** algorithm, also known as **Dijkstra's algorithm**, to calculate the best paths.

OSPF LSAs have a default aging timer of **30 minutes**.

---

## LSA Flooding

OSPF routers share LSAs with their OSPF neighbors. The LSAs are flooded throughout the area so routers in the same area develop matching LSDBs.

```text
Router learns link-state information
              ↓
          Creates LSA
              ↓
       Floods to neighbors
              ↓
Neighbors update their LSDBs
              ↓
        Run SPF algorithm
              ↓
        Best routes chosen
```

---

## OSPF Areas

An **OSPF area** is a set of routers and links that share the same LSDB.

Large OSPF networks can be divided into areas to reduce the amount of link-state information each router must process.

**Area 0** is the **backbone area**. In a multi-area design, other areas connect to the backbone.

| Router type | Meaning |
| --- | --- |
| **Internal router** | All OSPF interfaces are in the same area |
| **Backbone router** | Has an interface in Area 0 |
| **ABR** | Area Border Router; has interfaces in multiple OSPF areas |
| **ASBR** | Autonomous System Boundary Router; connects the OSPF domain to an external network |

An ABR is recommended to connect to a maximum of **2 areas**.

An **intra-area route** reaches a destination inside the same OSPF area. An **interarea route** reaches a destination in another OSPF area.

A single-area OSPF deployment does **not** have to use Area 0.

---

## Basic OSPF Configuration

Enter OSPF configuration mode:

```text
R1(config)# router ospf PROCESS-ID
```

The **process ID is locally significant**. Neighboring routers do not need to use the same process ID.

Enable OSPF on interfaces matching an address range:

```text
R1(config-router)# network NETWORK-ADDRESS WILDCARD-MASK area AREA-ID
```

The `network` command does two things:

- enables OSPF on matching interfaces
- places those interfaces in the specified OSPF area

Example:

```text
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0          ! one /30 link
R1(config-router)# network 10.0.13.2 0.0.0.0 area 0          ! exactly one interface IP
R1(config-router)# network 10.0.0.0 0.0.255.255 area 0       ! every interface in 10.0.0.0/16
R1(config-router)# network 0.0.0.0 255.255.255.255 area 0    ! every interface (lab shortcut)
```

These are all valid: the interface is activated if its IP falls inside the range.

---

## Passive Interfaces

A passive OSPF interface does not send OSPF messages or form neighbor relationships, but its connected network can still be advertised into OSPF.

```text
R1(config-router)# passive-interface INTERFACE-ID
R1(config-router)# passive-interface g0/1           ! example
```

This is useful on interfaces connected to end-host networks where no OSPF neighbor should exist. Make **loopbacks** passive too, because routers send hellos on them otherwise.

On two multilayer switches sharing several VLANs, make all SVIs passive **except one** (e.g. the management VLAN). Otherwise they become OSPF neighbors once **per SVI**.

---

## Default Route Advertisement

Advertise an existing default route into OSPF:

```text
R1(config-router)# default-information originate
R1(config)# ip route 0.0.0.0 0.0.0.0 NEXT-HOP-IP     ! the default route must exist
```

- The router becomes an **ASBR** ("It is an autonomous system boundary router" in `show ip protocols`), because it advertises an outside network into OSPF.
- Other routers learn the default route as **O\*E2** in `show ip route`.
- `default-information originate always` advertises a default route even if the router has none. Without `always`, the default route is only advertised while one is in the routing table.
- There's no need to enable OSPF on the Internet link itself. Other routers only need to know to send traffic to R1.

---

## OSPF Router ID

The OSPF **router ID** is a 32-bit value written in dotted-decimal format. It identifies the OSPF router.

Selection order:

1. manually configured router ID
2. highest IP address on a loopback interface
3. highest IP address on a physical interface

Configure it manually:

```text
R1(config-router)# router-id ROUTER-ID
R1(config-router)# router-id 1.1.1.1         ! example
```

If the OSPF process is already running, reset it for a newly selected router ID to take effect:

```text
R1# clear ip ospf process
```

---

## Other OSPF Settings

Change OSPF's local administrative distance:

```text
R1(config-router)# distance AD
```

Configure the maximum number of equal-cost paths used for ECMP:

```text
R1(config-router)# maximum-paths NUMBER-OF-PATHS
```

---

## Verification

```text
R1# show ip protocols              ! router ID, networks, passive interfaces, ASBR
R1# show ip ospf database          ! the LSDB (Router, Net, Type-5 AS External LSAs)
R1# show ip ospf neighbor          ! OSPF neighbors
R1# show ip ospf interface [INTERFACE-ID]   ! OSPF settings and timers per interface
R1# show interfaces INTERFACE-ID   ! shows the mask (e.g. 4.4.4.4/32); show ip interface brief doesn't
```
