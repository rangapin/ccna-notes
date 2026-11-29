# Day 27 — OSPF (Part 2)

## Cost and Path Selection

**Interface cost** is reference bandwidth divided by interface bandwidth, rounded down with a minimum of **1**. Total path cost adds the costs of the **outgoing** interfaces on the path.

| Interface | Cost with 100 Mbps reference | Cost with 10,000 Mbps reference |
| --- | ---: | ---: |
| 100 Mbps | 1 | 100 |
| 1 Gbps | 1 | 10 |
| 10 Gbps | 1 | 1 |

The Cisco default reference is **100 Mbps**. Set `auto-cost reference-bandwidth 10000` consistently across the OSPF domain to distinguish faster links. `ip ospf cost COST` overrides the computed cost on one interface. `bandwidth KBPS` changes the logical bandwidth used in calculations; physical speed is set separately.

If two paths to the same destination have equal eligible cost, OSPF can install both. With the higher reference, two 1-Gbps outgoing links cost **20**, compared with **100** for one 100-Mbps link.

## Neighbour States and OSPF Packets

On Ethernet, default **Hello/Dead** timers are **10/40 seconds**. Hellos commonly use `224.0.0.5` (AllSPFRouters).

| State | What happens |
| --- | --- |
| Down | No recent Hello from the neighbour |
| Init | Hello received; it has yet to list the local router ID |
| 2-Way | Each router sees its own ID in the other's Hello |
| ExStart | Exchange roles and initial sequence number are negotiated; higher router ID becomes master |
| Exchange | DBD packets describe the LSDB contents |
| Loading | Missing or newer LSAs are requested and received |
| Full | Adjacency databases are synchronised |

| Type | Packet | Job |
| ---: | --- | --- |
| 1 | Hello | Discover and maintain neighbours |
| 2 | Database Description (DBD) | Summarise the LSDB |
| 3 | Link State Request (LSR) | Request specific LSAs |
| 4 | Link State Update (LSU) | Carry one or more LSAs |
| 5 | Link State Acknowledgement (LSAck) | Acknowledge received LSAs |

## Enable OSPF on an Interface

```text
R1(config)# router ospf 1
R1(config-router)# passive-interface default
R1(config-router)# no passive-interface g0/0
R1(config-router)# exit
R1(config)# interface g0/0
R1(config-if)# ip ospf 1 area 0
```

Enable other OSPF interfaces individually. Leave host-facing interfaces passive if their networks should be advertised without adjacencies. Check state with `show ip ospf neighbor` and cost, timers and area with `show ip ospf interface g0/0`. On broadcast networks, **2-Way** can be normal between two DROTHER routers.
