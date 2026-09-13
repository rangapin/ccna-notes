# CCNA — Day 20: Spanning Tree Protocol (Part 1)

## Layer 2 Redundancy

Networks often use redundant links so connectivity remains available if a link or device fails.

At Layer 2, however, redundant paths can create **loops**.

Ethernet frames do not have a TTL field, so a broadcast frame caught in a loop can circulate indefinitely.

Two major symptoms are:

- **Broadcast storm** — looped broadcast frames multiply and consume network bandwidth.
- **MAC address flapping** — the same source MAC address repeatedly arrives on different switch interfaces, causing the MAC address table entry to move back and forth.

```text
       SW1
      /   \
     /     \
   SW2-----SW3

Redundant Layer 2 paths
can form a loop.
```

---

## Spanning Tree Protocol

Classic **Spanning Tree Protocol (STP)** is defined by **IEEE 802.1D**. Switches run STP by default.

STP prevents Layer 2 loops by placing selected redundant ports into a **blocking** state while leaving one loop-free path active.

The blocked ports remain available as backups and can transition toward forwarding if the active topology changes.

STP messages are called **BPDUs — Bridge Protocol Data Units**.

```text
       SW1
      /   \
     /     \
   SW2-----SW3
       X

X = STP blocks one redundant path
```

---

## Root Bridge Election

STP first elects one switch as the **root bridge**.

The switch with the **lowest Bridge ID** becomes the root bridge.

All ports on the root bridge are **designated ports** and operate in the forwarding state.

The Bridge ID contains:

```text
Bridge Priority      4 bits
Extended System ID  12 bits
MAC Address         48 bits
```

The **Extended System ID** is the VLAN ID.

Cisco switches use **PVST — Per-VLAN Spanning Tree**, which runs a separate STP instance for each VLAN. Different VLANs can therefore have different root bridges and forwarding/blocking paths.

---

## Bridge Priority

The default configurable bridge priority is **32768**.

Because the VLAN ID is added as the Extended System ID, VLAN 1 has a default total priority of:

```text
32768 + 1 = 32769
```

Bridge priority can be configured only in increments of **4096**:

```text
0
4096
8192
12288
16384
20480
24576
28672
32768
36864
40960
45056
49152
53248
57344
61440
```

If switches have the same bridge priority and VLAN ID, the **lowest MAC address** breaks the tie.

When a switch starts, it initially assumes it is the root bridge. It gives up that role when it receives a **superior BPDU**, meaning a BPDU advertising a lower Bridge ID.

---

## STP Port Roles

STP selects port roles in this order:

```text
1. Elect the root bridge
2. Select one root port on each non-root switch
3. Select one designated port for each collision domain
4. Remaining redundant ports become non-designated
```

### Designated Ports

All ports on the root bridge are **designated ports**.

There must be one designated port for each collision domain. Designated ports are forwarding.

### Root Ports

Every non-root switch selects **one root port**: its best path toward the root bridge.

Root ports are forwarding.

### Non-Designated Ports

A redundant port that is neither a root port nor the designated port for its collision domain becomes **non-designated** and blocks traffic to prevent a loop.

---

## STP Root Cost

Each interface speed has an STP cost.

| Interface speed | 802.1D STP cost |
| ---: | ---: |
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

A switch calculates the total **root cost** of a path by adding the interface costs along the path toward the root bridge.

```text
1-Gbps link = cost 4

Root ---- SW2 ---- SW3
           4        4

SW2 root cost = 4
SW3 path via SW2 = 4 + 4 = 8
```

---

## Root Port Selection

A non-root switch chooses its root port using these tie-breakers in order:

1. **Lowest root cost**
2. **Lowest neighbor Bridge ID**
3. **Lowest neighbor Port ID**

The neighbor's Port ID is used for the final tie-breaker, not the local port's ID.

An STP Port ID consists of:

```text
Port priority + port number
```

The default port priority is **128**.

---

## Designated Port Selection

Each remaining collision domain must have one designated port.

The selection uses:

1. interface on the switch with the **lowest root cost**
2. if tied, interface on the switch with the **lowest Bridge ID**

The other interface on that collision domain becomes non-designated and blocks.

```text
Root bridge
    |
    |  root/designated paths forward
    |
   SW2 -------- SW3
         X

X = non-designated blocking port
```
