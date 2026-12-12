# CCNA — Day 22: Rapid Spanning Tree Protocol (RSTP)

## Spanning Tree Versions

| Version | Standard / vendor | Key behavior |
| --- | --- | --- |
| **STP** | IEEE **802.1D** | One STP instance shared by all VLANs |
| **PVST+** | Cisco | Separate 802.1D STP instance per VLAN |
| **RSTP** | IEEE **802.1w** | Faster convergence; one STP instance shared by all VLANs |
| **Rapid PVST+** | Cisco | RSTP mechanics with a separate instance per VLAN |
| **MSTP** | IEEE **802.1s** | Multiple VLANs can be mapped to the same STP instance |

**Rapid PVST+** combines the faster convergence of RSTP with per-VLAN spanning-tree instances, allowing different VLANs to use different blocked links for load balancing.

## How RSTP Differs from Classic STP

**Same goal:** prevent Layer 2 loops by keeping redundant paths from forwarding.

**Same elections:** the root bridge, root ports and designated ports follow the classic STP selection rules.

**Faster convergence:** switches can use a bridge-to-bridge handshake instead of waiting through the classic timer sequence.

Classic STP can take up to **50 seconds** in some failure scenarios.

RSTP normally converges in a few seconds.

## RSTP Port Costs

The expanded path-cost scale below supports higher interface speeds.

| Speed | RSTP cost |
| ---: | ---: |
| **10 Mbps** | **2,000,000** |
| **100 Mbps** | **200,000** |
| **1 Gbps** | **20,000** |
| **10 Gbps** | **2,000** |
| **100 Gbps** | **200** |
| **1 Tbps** | **20** |
| **10 Tbps** | **2** |

> **Memory aid:** Anchor the long cost at **1 Gbps = 20,000**. Ten times the speed means one fewer zero.

## RSTP Port States

RSTP reduces the five classic STP states to three.

| RSTP state | Learns source MACs | Forwards user frames | Classic STP equivalent |
| --- | --- | --- | --- |
| **Discarding** | No | No | Disabled, Blocking or Listening |
| **Learning** | Yes | No | Learning |
| **Forwarding** | Yes | Yes | Forwarding |

A discarding port can still process BPDUs. This is how an alternate port keeps track of a usable path without forwarding user traffic.

## RSTP Port Roles

**Role** describes a port’s job.

**State** describes what the port is allowed to do.

| Role | How to recognise it |
| --- | --- |
| Root | The switch’s best path towards the root bridge |
| Designated | Sends the best BPDU on its segment |
| Alternate | Receives a superior BPDU from **another switch** |
| Backup | Receives a superior BPDU from **another port on the same switch** |

> **Memory aid:** **Alternate** hears another switch. **Backup** hears the same switch through another port on a shared segment.

Both alternate and backup ports normally stay in **Discarding**.

### Alternate vs backup

**Alternate:** SW3 reaches the root through SW1. A second uplink receives BPDUs from SW2. If the root port fails, the alternate uplink can become SW3’s new root port.

**Backup:** two SW3 ports connect to the same hub. One hears SW3’s own better BPDU through the hub. It backs up the designated port on that shared segment.

## UplinkFast, BackboneFast, and PortFast

Three optional classic-STP behaviors are built into RSTP:

- **UplinkFast** — allows a backup path toward the root to move rapidly to forwarding.
- **BackboneFast** — helps a switch react quickly when it learns that a path toward the root has failed elsewhere in the topology.
- **PortFast** — allows an edge port connected to an end host to move directly to forwarding.

These behaviors help RSTP converge without waiting through the classic STP timer sequence.

## RSTP BPDUs

In classic STP, the root bridge originates BPDUs and other switches forward them.

In RSTP, **every switch originates its own BPDUs** from designated ports every **2 seconds**.

A switch considers a neighbor lost after missing **3 BPDUs**, which is normally **6 seconds**.

MAC addresses learned on that interface are then flushed.

| BPDU version | Protocol version identifier |
| --- | ---: |
| Classic STP | **0** |
| RSTP | **2** |

RSTP is compatible with classic STP.

An RSTP switch interface connected to a classic-STP neighbor operates using classic STP behavior on that link.

## RSTP Link Types

RSTP identifies three link types.

| Link type | Connection | Duplex | Behavior |
| --- | --- | --- | --- |
| **Edge** | Switch to end host | — | Can move directly to forwarding |
| **Point-to-point** | Direct switch-to-switch link | Full duplex | Supports rapid negotiation |
| **Shared** | Connection through a hub | Half duplex | Cannot use rapid point-to-point negotiation |

Point-to-point and shared links are normally detected from duplex settings.

| Interface configuration command | Purpose |
| --- | --- |
| `spanning-tree portfast` | Configure an edge port |
| `spanning-tree link-type point-to-point` | Specify a point-to-point link manually |
| `spanning-tree link-type shared` | Specify a shared link manually |

## Rapid PVST+ Configuration

Enable Rapid PVST+ and check VLAN 10.

```text
SW1(config)# spanning-tree mode rapid-pvst
SW1(config)# end
SW1# show spanning-tree vlan 10
```

In the interface table, `Altn BLK` means the port has the **alternate role** and is **discarding** user traffic. IOS uses `BLK` in this display even with RSTP.
