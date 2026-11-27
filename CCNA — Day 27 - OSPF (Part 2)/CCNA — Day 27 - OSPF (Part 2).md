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
R1(config-router)# auto-cost reference-bandwidth MBPS
```

Use the same reference bandwidth on all OSPF routers.

Example: to give FastEthernet a cost of 100, solve `X / 100 Mbps = 100`, so X = 10,000.

```text
R1(config-router)# auto-cost reference-bandwidth 10000
```

| Interface speed | Cost with reference 10,000 |
| ---: | ---: |
| 100 Mbps | **100** |
| 1 Gbps | **10** |
| 10 Gbps and faster | **1** |

<br>
Check the cost with `show ip ospf interface [INTERFACE-ID]` or `show ip ospf interface brief`.

---

## Changing OSPF Interface Cost

Configure the OSPF cost directly:

```text
R1(config-if)# ip ospf cost COST
```

Alternatively, change the interface bandwidth value used by routing protocols:

```text
R1(config-if)# bandwidth KBPS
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

In `show ip ospf neighbor`, the **Dead Time** counts down from 40 and resets each time a Hello arrives. With 10-second Hellos, it normally never goes below about 30.

OSPF messages are carried directly in IP with **protocol number 89** (`0x59` in hex).

The **area ID** is a 32-bit number and can be written in dotted decimal, so area 0 = `0.0.0.0`.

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
R1(config-if)# ip ospf PROCESS-ID area AREA-ID
```

Example: enable OSPF on several interfaces at once. Use commas when the interface types differ, and a hyphen for a range of the same type (`g0/0 - 3`).

```text
R1(config)# interface range g0/0, f1/0, l0
R1(config-if-range)# ip ospf 1 area 0
```

In `show ip protocols`, these interfaces appear under **"Routing on Interfaces Configured Explicitly"** instead of "Routing for Networks". Packet Tracer doesn't show this.

Make all OSPF interfaces passive by default:

```text
R1(config-router)# passive-interface default
R1(config-router)# no passive-interface INTERFACE-ID
```

`passive-interface default` immediately brings down existing neighbors (FULL → DOWN). Use `no passive-interface` on the interfaces that should form neighbors.
