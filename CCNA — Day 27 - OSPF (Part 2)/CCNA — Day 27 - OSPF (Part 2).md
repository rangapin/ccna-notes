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

<br>
With the default reference bandwidth, FastEthernet and all faster interfaces receive the same cost of 1. The reference bandwidth should therefore be increased in networks using faster links.

Configure the reference bandwidth in Mbps:

```text
R1(config-router)# auto-cost reference-bandwidth megabits-per-second
```

Use the same reference bandwidth on all OSPF routers.

---

## Changing OSPF Interface Cost

Configure the OSPF cost directly:

```text
R1(config-if)# ip ospf cost cost
```

Alternatively, change the interface bandwidth value used by routing protocols:

```text
R1(config-if)# bandwidth kilobits-per-second
```

The `bandwidth` command does **not** change the physical operating speed of the interface. The `speed` command changes the actual interface speed.

A loopback interface has an OSPF cost of **1**.

---

## OSPF Hello and Dead Timers

On Ethernet connections, the default timers are:

| Timer | Default |
| --- | ---: |
| Hello | **10 seconds** |
| Dead | **40 seconds** |

OSPF Hello packets are multicast to **224.0.0.5**, the All OSPF Routers address.

---

## OSPF Neighbor States

OSPF neighbors progress through these states:

```text
Down
 ↓
Init
 ↓
2-Way
 ↓
ExStart
 ↓
Exchange
 ↓
Loading
 ↓
Full
```

### Down

No Hello messages have been received from the neighbor.

### Init

A Hello has been received, but the local router's own router ID is not listed in that Hello.

### 2-Way

The router receives a Hello containing its own router ID. Two-way communication has been established.

DR and BDR elections on multi-access networks occur in the **2-Way** state.

### ExStart

The routers decide which device will be master and which will be slave for the database exchange. The router with the **higher router ID** becomes master.

### Exchange

Routers exchange **DBD (Database Description)** packets containing summaries of the LSAs in their LSDBs.

### Loading

Routers request missing LSAs with **LSR (Link State Request)** messages. Requested LSAs are delivered in **LSU (Link State Update)** messages.

### Full

The routers have a full OSPF adjacency and synchronized LSDBs.

---

## OSPF Message Types

| Type | Message |
| ---: | --- |
| **1** | Hello |
| **2** | Database Description (**DBD**) |
| **3** | Link State Request (**LSR**) |
| **4** | Link State Update (**LSU**) |
| **5** | Link State Acknowledgement (**LSAck**) |

---

## Enabling OSPF Directly on an Interface

OSPF can be enabled without a router-level `network` command:

```text
R1(config-if)# ip ospf process-id area area-id
```

Make all OSPF interfaces passive by default:

```text
R1(config-router)# passive-interface default
```

Specific interfaces that should form neighbors can then be made non-passive.
