# CCNA — Day 20: Spanning Tree Protocol (Part 1)

## Layer 2 Redundancy

Networks often use redundant links so connectivity remains available if a link or device fails.

At Layer 2, however, redundant paths can create **loops**.

Ethernet frames do not have a TTL field, so a broadcast frame caught in a loop can circulate indefinitely.

| Symptom | What happens |
| --- | --- |
| **Broadcast storm** | Broadcast copies multiply and consume bandwidth. |
| **MAC address flapping** | The same source MAC keeps appearing on different ports, so its table entry moves back and forth. |

## Spanning Tree Protocol

Classic **Spanning Tree Protocol (STP)** is defined by **IEEE 802.1D**.

Switches run STP by default.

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

Cisco switches use **PVST — Per-VLAN Spanning Tree**, which runs a separate STP instance for each VLAN.

Different VLANs can therefore have different root bridges and forwarding/blocking paths.

## Bridge Priority

The default configurable bridge priority is **32768**.

Because the VLAN ID is added as the Extended System ID, VLAN 1 has a default total priority of:

```text
32768 + 1 = 32769
```

Set the priority in steps of **4096**, from **0** to **61440**.

If switches have the same bridge priority and VLAN ID, the **lowest MAC address** breaks the tie.

When a switch starts, it initially assumes it is the root bridge.

It gives up that role when it receives a **superior BPDU**, meaning a BPDU advertising a lower Bridge ID.

## Select the port roles

After electing the root bridge, assign roles in this order:

| Order | Role | Where it wins | State |
| --- | --- | --- | --- |
| 1 | **Root port** | One per non-root switch: its best path towards the root | Forwarding |
| 2 | **Designated port** | One per segment: the port advertising the best path to the root | Forwarding |
| 3 | **Non-designated port** | Remaining redundant ports | Blocking |

**Root port:** compare the paths available to one switch.

**Designated port:** compare the switches attached to one segment.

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

## Designated port selection

Compare the two switches on the segment.

1. Prefer the switch with the **lower root cost**.
2. If tied, prefer the switch with the **lower Bridge ID**.

In this example, both links to the root are 1 Gbps and SW2 has the lower Bridge ID.

```text
             Root
          DP /  \ DP
            /    \
         RP       RP
        SW2 ────── SW3
           DP    blocked
```

SW2 and SW3 each have a root cost of 4.

SW2 wins the designated port on their shared link because its Bridge ID is lower.

SW3 blocks its end of that link.
