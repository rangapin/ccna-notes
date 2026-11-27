# CCNA — Day 20: Spanning Tree Protocol (Part 1)

## Redundancy and Layer 2 Loops

Redundant devices/links provide alternate paths after failures. Protect routers, switches and uplinks as practical; a single-NIC host still loses connectivity if its only access switch fails. Important servers can use multiple NICs and switches.

Ethernet has no TTL. In a switching loop, broadcasts and unknown unicasts can circulate repeatedly; an IP packet's TTL does not stop Layer 2 looping because switches do not decrement it.

- Broadcast storm: accumulated looping broadcast traffic congests the network and prevents legitimate traffic.
- MAC address flapping: frames with the same source MAC repeatedly arrive on different ports, making its MAC-table entry move between ports.

## Spanning Tree Protocol

Classic STP is IEEE `802.1D`. It prevents Layer 2 loops by placing redundant ports in a blocking state, creating a loop-free active topology while retaining backup paths.

STP uses BPDUs (Bridge Protocol Data Units). “Bridge” here means switch. Managed switches commonly enable a spanning-tree variant by default, including the lesson's Cisco switches; this is not universal across every switch/vendor.

| Stable port role | State | Function |
| --- | --- | --- |
| Root | Forwarding | Non-root switch's best path to root |
| Designated | Forwarding | Selected forwarding port for a LAN segment |
| Non-designated | Blocking | Prevents a redundant path from looping |

Forwarding ports send/receive normal traffic and learn source MACs. Blocking ports do not forward user frames or learn their source MACs, but receive/process BPDUs. Blocking is not administrative shutdown; ports can transition toward forwarding after topology changes.

## Root Bridge and Bridge ID

Elect one root bridge per spanning-tree instance: the switch with the lowest Bridge ID wins. Compare priority first, then MAC address numerically; lowest wins.

| Bridge ID component | Bits |
| --- | ---: |
| Configurable bridge priority | 4 |
| Extended System ID (VLAN ID in PVST) | 12 |
| MAC address | 48 |

The first two components form a 16-bit priority field; total Bridge ID is 64 bits.

- Default configurable priority: `32768`.
- Valid configured priorities: `0–61440` in steps of `4096`; the VLAN ID is then added.
- VLAN1 default total: `32768 + 1 = 32769`. Configured `28672` gives `28673`.
- At equal priority/VLAN, lowest MAC breaks the tie.
- Cisco PVST (Per-VLAN Spanning Tree), including PVST+ for dot1q, runs a separate instance per VLAN. Roots and forwarding/blocking ports may differ by VLAN; do not assume every Cisco platform uses the same STP default.

At startup, each switch assumes it is root. It yields when a superior BPDU advertises a better (lower) root Bridge ID.

In converged classic 802.1D, the root originates periodic configuration BPDUs, default Hello interval `2 seconds`. Non-root switches relay the root's information in updated BPDUs through designated ports; “root only” does not mean only the root physically transmits BPDUs. Topology-change BPDUs and later RSTP behavior are separate topics. Ordinary router interfaces/PCs do not participate in STP.

In the lesson's normal topology, active root-bridge ports are designated and forward; a non-root switch has one root port. These rules apply per instance after convergence.

## Root Cost and Root Port Selection

Root path cost is the sum of link costs toward the root. For a received BPDU, add the local receiving port's cost to the advertised root cost. Count each link once; the root advertises cost `0`.

The lesson uses the classic short path-cost method:

| Link speed | Cost |
| --- | ---: |
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

Other cost methods exist; these are not universal values for all STP configurations.

Each non-root switch selects its root port in this order:

1. Lowest total root path cost.
2. Lowest neighbor (sender) Bridge ID.
3. Lowest neighbor (sender) Port ID.

Port ID contains port priority (default `128`) and port number, commonly displayed as `128.1`. Compare priority, then number; it is not ordinary decimal addition. For parallel links to the same neighbor, compare that neighbor's sending Port IDs, not local interface names. A final local Port ID tie-break can apply on shared segments; the lesson's direct links do not need it.

Example: a direct 1-Gbps link to root costs `4`; a path through another switch over two 1-Gbps links costs `8`. Prefer `4`. If total costs tie via different neighbors, choose the lower neighbor Bridge ID.

## Designated Port Selection

Each LAN segment (called a collision domain in the lesson) has one designated port per instance:

1. Choose the switch advertising the lowest root path cost.
2. If tied, choose the lowest Bridge ID.
3. On a shared segment with ports from the same bridge, lowest sending Port ID breaks a remaining tie.

The designated side forwards. On the lesson's two-switch links, the other side is either a root port or a non-designated blocking port; a port opposite a root port is designated. Host-facing ports are normally designated.

To solve a topology: elect root → select each non-root switch's root port → choose one designated port per segment → block remaining redundant ports. Prefer cost over hop count or interface number.

## Verification

```text
SW1# show spanning-tree [vlan VLAN-ID]     ! root ID, bridge ID, port roles/states/costs
SW1# show spanning-tree detail             ! includes total "cost of root path"
SW1# show spanning-tree summary            ! per VLAN: number of ports blocking/listening/learning/forwarding
```

Reading `show spanning-tree`:

- **Root ID** = the root bridge's info. **Bridge ID** = this switch's own. On the root they match and it says **"This bridge is the root"**.
- `Spanning tree enabled protocol ieee` = classic STP (Cisco PVST), not Rapid STP.
- The Bridge ID priority shows the split, e.g. `24577 (priority 24576 sys-id-ext 1)`.
- Role **Altn** (alternate) is Cisco's name for a **non-designated** port. Roles are `Root`, `Desg`, `Altn`; states `FWD`, `BLK`.
- The **Cost** column is only **that interface's cost**, not the total root cost. Use `show spanning-tree detail` for the total.

STP configuration and transition timers follow in Part 2.
