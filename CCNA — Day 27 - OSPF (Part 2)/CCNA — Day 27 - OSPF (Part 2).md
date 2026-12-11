# CCNA — Day 27: OSPF (Part 2)

## OSPF Cost

OSPF uses **cost** as its metric.

```text
OSPF cost = reference bandwidth / interface bandwidth
```

The default reference bandwidth is **100 Mbps**.

| Interface speed | Default OSPF cost |
| ---: | ---: |
| 10 Mbps | **10** |
| 100 Mbps | **1** |
| 1 Gbps | **1** |
| 10 Gbps | **1** |

**Why change the reference bandwidth?**

With the default setting, OSPF assigns the same cost to a 100 Mbps link and a 10 Gbps link.

Increase the reference bandwidth to distinguish faster links.

Use the same reference bandwidth on all OSPF routers.

## Change how OSPF calculates cost

| IOS command | What changes |
| --- | --- |
| `R1(config-router)# auto-cost reference-bandwidth MEGABITS-PER-SECOND` | Reference bandwidth in **Mbps** |
| `R1(config-if)# bandwidth KILOBITS-PER-SECOND` | Interface bandwidth used for calculations in **Kbps** |
| `R1(config-if)# ip ospf cost COST` | OSPF cost set directly on this interface |

**`bandwidth` changes the calculation, not the physical link speed.**

Use `speed` to change the operating speed of the interface.

A loopback interface has an OSPF cost of **1**.

## OSPF Hello and Dead Timers

On Ethernet connections, the default timers are:

| Timer | Default |
| --- | ---: |
| Hello | **10 seconds** |
| Dead | **40 seconds** |

OSPF Hello packets are multicast to **224.0.0.5**, the All OSPF Routers address.

## OSPF Neighbor States

The key distinction is **2-Way vs Full**.

At **2-Way**, both routers know they can hear each other.

At **Full**, their link-state databases (LSDBs) are synchronised.

| State | What happens |
| --- | --- |
| **Down** | No Hello received from the neighbour |
| **Init** | A Hello arrives, but it doesn’t list the local router ID |
| **2-Way** | The Hello lists the local router ID. DR/BDR elections occur here on broadcast networks. |
| **ExStart** | Routers choose roles for the database exchange. The higher router ID becomes master. |
| **Exchange** | DBD packets summarise the link-state advertisements (LSAs) in each database |
| **Loading** | Routers request missing LSAs with LSRs and receive them in LSUs |
| **Full** | The adjacency is complete and the databases match |

**Exchange** compares summaries.

**Loading** retrieves the missing information.

## OSPF Message Types

| Type | Message |
| ---: | --- |
| **1** | Hello |
| **2** | Database Description (**DBD**) |
| **3** | Link State Request (**LSR**) |
| **4** | Link State Update (**LSU**) |
| **5** | Link State Acknowledgement (**LSAck**) |

## Enabling OSPF Directly on an Interface

OSPF can be enabled without a router-level `network` command:

```text
R1(config-if)# ip ospf PROCESS-ID area AREA-ID
```

Make all OSPF interfaces passive by default:

```text
R1(config-router)# passive-interface default
```

Specific interfaces that should form neighbors can then be made non-passive.
