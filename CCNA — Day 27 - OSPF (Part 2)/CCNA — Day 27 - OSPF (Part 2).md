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

Costs are whole numbers with a minimum of **1**. With the default reference, even a 10 Gbps link can’t score lower than Fast Ethernet.

### Compare two paths to the same router

| Path | Default reference | 10,000 Mbps reference |
| --- | ---: | ---: |
| One 100 Mbps link | 1 | 100 |
| Two 1 Gbps links | 1 + 1 = 2 | 10 + 10 = 20 |

The direct link wins by default. After `auto-cost reference-bandwidth 10000` on all routers, the two gigabit links win. **Add the outgoing interface costs along the path** and choose the lowest total.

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

> **Memory aid:** **Down → Init → 2-Way** establishes two-way contact. **ExStart → Exchange → Loading → Full** means choose roles, compare lists, fetch gaps, finish.

## OSPF message types

| Type | Message | Job |
| ---: | --- | --- |
| 1 | Hello | Discover and maintain neighbours |
| 2 | Database Description (DBD) | Summarise available LSAs |
| 3 | Link State Request (LSR) | Ask for missing or newer LSAs |
| 4 | Link State Update (LSU) | Carry the requested LSAs or flood changes |
| 5 | Link State Acknowledgement (LSAck) | Confirm receipt of LSAs |

> **Memory aid:** Packets **1–5** follow a conversation — **Hello**, here’s my **summary**, I **request**, you **update**, I **acknowledge**.

## Enabling OSPF Directly on an Interface

OSPF can be enabled without a router-level `network` command:

```text
R1(config-if)# ip ospf PROCESS-ID area AREA-ID
```

To send Hellos only on G0/0, make all interfaces passive first, then make an exception for the router link.

```text
R1(config-router)# passive-interface default
R1(config-router)# no passive-interface g0/0
```
