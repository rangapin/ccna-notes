# Rapid Spanning Tree Protocol (RSTP)

**RSTP (IEEE 802.1w)** improves STP convergence, allowing backup paths to become active without waiting through the classic Listening and Learning timers in suitable circumstances.

## 1. STP versions

| Standard | Cisco implementation |
| --- | --- |
| 802.1D — classic STP | PVST+ (one instance per VLAN) |
| 802.1w — Rapid STP | Rapid PVST+ (one rapid instance per VLAN) |
| 802.1s — Multiple STP | MST (multiple VLANs mapped to instances) |

RSTP uses the same root bridge election and basic cost/tie-breaker rules as classic STP.

## 2. Port states and roles

| Classic STP | RSTP |
| --- | --- |
| Disabled, Blocking, Listening | Discarding |
| Learning | Learning |
| Forwarding | Forwarding |

| Role | Function | Normal state |
| --- | --- | --- |
| Root | Best path to root | Forwarding |
| Designated | Best port on a segment | Forwarding |
| Alternate | Backup to root port; superior BPDU received from another switch | Discarding |
| Backup | Backup to designated port; superior BPDU received from same switch | Discarding |

An alternate port provides another path toward the root. A backup port occurs when two ports of the same switch connect to the same shared segment (uncommon today). Even the root bridge can have a backup port on such a segment; only one port is designated.

<!-- Diagram suggestion: compact RSTP triangle showing root and alternate ports. -->

## 3. Why RSTP converges faster

RSTP incorporates the classic STP enhancements UplinkFast, BackboneFast and PortFast-like edge behavior.

- **Alternate port:** can rapidly replace a failed root port.
- **Point-to-point link:** switches use a proposal/agreement exchange to establish a safe forwarding topology quickly.
- **Edge port:** forwards immediately when connected.

| BPDU behavior | Classic STP | RSTP |
| --- | --- | --- |
| Originates configuration BPDUs | Root bridge | Every switch |
| Protocol version | 0 | 2 |
| Hello interval | 2 s | 2 s |
| Neighbor loss (default) | Max Age may be 20 s | Three missed BPDUs (6 s) |

RSTP is backward compatible: a port receiving classic STP BPDUs operates in classic STP mode on that link.

## 4. Link types

| Link type | Typical connection | Configuration |
| --- | --- | --- |
| Edge | End host | `spanning-tree portfast` |
| Point-to-point | Full-duplex switch link | `spanning-tree link-type point-to-point` |
| Shared | Half-duplex segment (hub) | `spanning-tree link-type shared` |

Point-to-point or shared is normally inferred from duplex. Edge ports lose their edge status if they receive BPDUs. BPDU Guard provides additional protection.

## 5. Path costs

| Speed | Classic short | Long |
| --- | ---: | ---: |
| 10 Mbps | 100 | 2,000,000 |
| 100 Mbps | 19 | 200,000 |
| 1 Gbps | 4 | 20,000 |
| 10 Gbps | 2 | 2,000 |
| 100 Gbps | — | 200 |
| 1 Tbps | — | 20 |
| 10 Tbps | — | 2 |

The course introduces long costs with RSTP. Actual Cisco path-cost method is platform/configuration dependent; check the displayed cost. To select long costs explicitly: `spanning-tree pathcost method long`.

## 6. Configure Rapid PVST+

On every participating switch:

```
SW1(config)# spanning-tree mode rapid-pvst
SW1(config)# spanning-tree vlan 10 root primary
SW1(config)# interface f0/1
SW1(config-if)# spanning-tree portfast
SW1(config-if)# spanning-tree bpduguard enable
```

Configure secondary root priorities and other VLANs as in classic STP.

`show spanning-tree vlan 10` confirms the protocol (rstp), root ID, cost and roles. A redundant port normally appears as Altn/BLK in Cisco output (discarding).
