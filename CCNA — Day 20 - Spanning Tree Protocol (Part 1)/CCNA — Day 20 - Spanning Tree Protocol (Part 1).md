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

**The root bridge is the reference point for path costs.** A frame between two other switches can travel directly over a forwarding link without passing through the root.

## Root Bridge Election

STP first elects one switch as the **root bridge**.

The switch with the **lowest Bridge ID** becomes the root bridge.

In the topology below, all active ports on the root bridge are **designated ports** and operate in the forwarding state.

| Bridge ID field | Size | Meaning |
| --- | ---: | --- |
| Bridge priority | 4 bits | Configurable part of the priority |
| Extended System ID | 12 bits | VLAN ID |
| MAC address | 48 bits | Breaks a tie when priorities match |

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

**Root port:** which port gives this switch its best path to the root?

**Designated port:** which switch offers the best path on this segment?

Assign the roles in this order:

| Order | Role | Where it wins | State |
| --- | --- | --- | --- |
| 1 | **Root port** | One per non-root switch: its best path towards the root | Forwarding |
| 2 | **Designated port** | One per segment: the port advertising the best path to the root | Forwarding |
| 3 | **Non-designated port** | Remaining redundant ports | Blocking |

> **Memory aid:** **One root port per non-root switch. One designated port per segment.** Compare ports on one switch first, then compare switches on each link.

## STP Root Cost

The root advertises a cost of **0**. Each receiving switch adds the cost of its own incoming port to the cost advertised by its neighbour. These are the classic short path costs.

| Interface speed | 802.1D STP cost |
| ---: | ---: |
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

> **Memory aid:** Classic short costs go **100 → 19 → 4 → 2** as speed rises from 10 Mbps to 100 Mbps, 1 Gbps and 10 Gbps.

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

A Port ID combines **port priority** (default 128) and **port number**. For equal-cost parallel links to one neighbour, compare the neighbour’s sending ports.

| Local port | Neighbour’s Port ID | Result |
| --- | --- | --- |
| Gi0/1 | 128.2 | Loses |
| Gi0/2 | 128.1 | Root port |

Gi0/2 wins because it receives the better BPDU, even though its own port number is higher.

## Designated port selection

Compare the two switches on the segment, not two ports on the same switch.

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

1. **Root ports:** SW2 and SW3 each reach the root directly at cost 4. With a 1 Gbps link between them, the indirect path costs 8.
2. **Designated port:** on the bottom link, both advertise cost 4. SW2’s lower Bridge ID breaks the tie.
3. **Blocked port:** SW3’s bottom port wins neither role. Blocking that end alone breaks the loop.
