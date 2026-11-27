# CCNA — Day 22: Rapid Spanning Tree Protocol (RSTP)

## Spanning Tree Versions

| Version | Standard / vendor | Key behavior |
| --- | --- | --- |
| **STP** | IEEE **802.1D** | One STP instance shared by all VLANs |
| **PVST+** | Cisco | Separate 802.1D STP instance per VLAN |
| **RSTP** | IEEE **802.1w** | Faster convergence; one STP instance shared by all VLANs |
| **Rapid PVST+** | Cisco | RSTP mechanics with a separate instance per VLAN |
| **MSTP** | IEEE **802.1s** | Multiple VLANs can be mapped to the same STP instance |

<br>
**Rapid PVST+** combines the faster convergence of RSTP with per-VLAN spanning-tree instances, allowing different VLANs to use different blocked links for load balancing.

---

## How RSTP Differs from Classic STP

RSTP has the same basic purpose as classic STP: **prevent Layer 2 loops by placing redundant ports into a non-forwarding state**.

The root bridge, root ports, and designated ports are elected using the same rules as classic STP. The main improvement is convergence speed. RSTP uses a **bridge-to-bridge handshake mechanism** instead of relying mainly on long timers before a port can begin forwarding.

Classic STP can require up to **50 seconds** to react to some topology changes. RSTP normally converges within a few seconds.

---

## RSTP Port Costs

RSTP uses expanded path-cost values to support higher interface speeds.

| Speed | RSTP cost |
| ---: | ---: |
| **10 Mbps** | **2,000,000** |
| **100 Mbps** | **200,000** |
| **1 Gbps** | **20,000** |
| **10 Gbps** | **2,000** |
| **100 Gbps** | **200** |
| **1 Tbps** | **20** |
| **10 Tbps** | **2** |

---

## RSTP Port States

RSTP reduces the five classic STP states to three.

| RSTP state | Sends / receives BPDUs | Forwards normal traffic | Learns MAC addresses |
| --- | --- | --- | --- |
| **Discarding** | No / Yes | No | No |
| **Learning** | Yes / Yes | No | Yes |
| **Forwarding** | Yes / Yes | Yes | Yes |

<br>
The classic **Blocking** and **Disabled** states are represented by **Discarding**. The classic **Listening** state is removed.

```text
Discarding
    ↓
 Learning
    ↓
Forwarding
```

---

## RSTP Port Roles

RSTP uses four port roles:

- **Root** — the switch's best path toward the root bridge.
- **Designated** — the port that sends the best BPDU on a segment.
- **Alternate** — a discarding port that receives a superior BPDU from **another switch**.
- **Backup** — a discarding port that receives a superior BPDU from **another interface on the same switch**.

An **alternate port** is a backup for the root port. If the root port fails, the best alternate port can immediately become the new root port and forward traffic.

A **backup port** is a backup for a designated port. It occurs when two interfaces on the same switch connect to the same collision domain, typically through a hub.

- This can happen **even on the root bridge**. The precise rule is that the root bridge has **one designated port per collision domain**, not that all its ports are designated. If two of the root bridge's ports connect to the same hub, one is designated and the other becomes **Backup**.
- A hub adds **no cost**: the path cost through a hub is just the switch port's cost.
- `show spanning-tree` shows discarding ports as `BLK`.

---

## UplinkFast, BackboneFast, and PortFast

Three optional classic-STP behaviors are built into RSTP:

- **UplinkFast** — allows a backup path toward the root to move rapidly to forwarding.
- **BackboneFast** — helps a switch react quickly when it learns that a path toward the root has failed elsewhere in the topology.
- **PortFast** — allows an edge port connected to an end host to move directly to forwarding.

These behaviors help RSTP converge without waiting through the classic STP timer sequence.

---

## RSTP BPDUs

In classic STP, the root bridge originates BPDUs and other switches forward them.

In RSTP, **every switch originates its own BPDUs** from designated ports every **2 seconds**.

A switch considers a neighbor lost after missing **3 BPDUs**, which is normally **6 seconds**. MAC addresses learned on that interface are then flushed.

| BPDU version | Protocol version identifier |
| --- | ---: |
| Classic STP | **0** |
| RSTP | **2** |

RSTP is compatible with classic STP. An RSTP switch interface connected to a classic-STP neighbor operates using classic STP behavior on that link.

---

## RSTP Link Types

RSTP identifies three link types.

| Link type | Connection | Duplex | Behavior |
| --- | --- | --- | --- |
| **Edge** | Switch to end host | — | Can move directly to forwarding |
| **Point-to-point** | Direct switch-to-switch link | Full duplex | Supports rapid negotiation |
| **Shared** | Connection through a hub | Half duplex | Cannot use rapid point-to-point negotiation |

Configure an edge port:

```text
SW1(config-if)# spanning-tree portfast
```

Manually specify a point-to-point link:

```text
SW1(config-if)# spanning-tree link-type point-to-point
```

Manually specify a shared link:

```text
SW1(config-if)# spanning-tree link-type shared
```

Point-to-point and shared types are normally detected from duplex settings, so normally the only one you must configure is **PortFast** on host ports.

**Edge is combined with the other two, not a replacement.** Point-to-point/shared describes the duplex, and edge means PortFast is on:

| Port | Type shown (real switch) |
| --- | --- |
| PortFast host port, full duplex | `P2p Edge` |
| PortFast port to a hub with only end hosts behind it | `Shr Edge` |
| Switch-to-switch, full duplex | `P2p` |
| Switch port to a hub | `Shr` |

Packet Tracer doesn't show `Edge` in the Type column.

---

## Rapid PVST+ Configuration

Enable Rapid PVST+:

```text
SW1(config)# spanning-tree mode rapid-pvst
```

`show spanning-tree` then shows "Spanning tree enabled protocol **rstp**" instead of "ieee" (PVST+, often the default).
