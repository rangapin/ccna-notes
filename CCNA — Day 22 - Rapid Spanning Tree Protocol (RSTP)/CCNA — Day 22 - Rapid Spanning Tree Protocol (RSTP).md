# Day 22 — Rapid Spanning Tree Protocol (RSTP)

## Spanning Tree Variants

| Variant | Basis | Instances |
| --- | --- | --- |
| Classic STP | IEEE 802.1D | One common tree |
| PVST+ | Cisco classic STP | One per VLAN |
| RSTP | IEEE 802.1w | One common tree |
| Rapid PVST+ | Cisco RSTP | One per VLAN |
| MSTP | IEEE 802.1s | Multiple VLANs can share an instance |

RSTP still elects the lowest Bridge ID and uses path cost to select paths. Rapid transition uses proposal and agreement on point-to-point links. A switch synchronises its other non-edge paths before agreeing to forward. RSTP incorporates the rapid recovery functions of the older UplinkFast and BackboneFast features.

## States and Roles

| State | Learns MACs | Forwards data |
| --- | --- | --- |
| Discarding | No | No |
| Learning | Yes | No |
| Forwarding | Yes | Yes |

Discarding covers classic blocking, listening and disabled states. **Root** is the best port towards the root bridge. **Designated** is the best port for a segment. Both normally forward once stable.

| Redundant role | Receives a superior BPDU from | Purpose |
| --- | --- | --- |
| Alternate | Another switch | Backup path towards the root |
| Backup | Another port on the same switch | Backup for a designated port on a shared segment |

If a root port fails, the best alternate can rapidly become the new root port. Backup is uncommon on modern point-to-point links.

## BPDUs and Link Types

Every RSTP switch originates BPDUs at the Hello interval, normally **2 seconds**. Missing three consecutive Hellos can age out neighbour information. RSTP BPDUs use **version 2, type 2**. Their flags include proposal, agreement, role and state. Classic configuration BPDUs use **version 0, type 0**. A port connected to a classic STP peer can fall back to classic behaviour.

| Link type | Typical connection | Behaviour |
| --- | --- | --- |
| Edge | End host | Goes directly to forwarding. A received BPDU removes edge status. |
| Point-to-point | Full-duplex switch link | Supports rapid proposal/agreement |
| Shared | Half-duplex link through a hub | Uses timer-based transitions |

**Long path costs** for 10 Mbps, 100 Mbps, 1 Gbps and 10 Gbps are **2,000,000**, **200,000**, **20,000** and **2,000** respectively. Check the configured path-cost method on Cisco equipment.

## Configure and Verify Rapid PVST+

```text
SW1(config)# spanning-tree mode rapid-pvst
SW1(config)# interface g0/1
SW1(config-if)# spanning-tree portfast
SW1(config-if)# end
SW1# show spanning-tree vlan 10
```

Use PortFast on the appropriate host-facing port. Link type is normally inferred from duplex. Override it with `spanning-tree link-type point-to-point` or `spanning-tree link-type shared` only when the topology calls for it. Check the root, roles and types such as `P2p`, `Shr` and `P2p Edge` in the output.
