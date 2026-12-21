# Spanning Tree Protocol (Part 1)

**Spanning Tree Protocol (STP)** prevents Layer 2 loops by blocking redundant paths. If an active link fails, STP can bring a backup path into use.

## 1. Why Layer 2 loops are dangerous

Ethernet frames have no TTL. Broadcasts and flooded unknown unicasts can circulate indefinitely in a Layer 2 loop.

| Problem | Effect |
| --- | --- |
| Broadcast storm | Repeated flooded frames consume bandwidth and processing capacity |
| MAC address flapping | A switch repeatedly learns the same source MAC on different ports |
| Duplicate frames | More than one copy of a frame can reach the destination |

## 2. Elect the root bridge

Classic STP (IEEE 802.1D) is enabled by default on the course switches. Switches exchange **Bridge Protocol Data Units (BPDUs)** to determine the topology.

The **root bridge** is the switch with the lowest Bridge ID (BID).

| BID component | Size |
| --- | ---: |
| Bridge priority | 4 bits |
| Extended system ID (VLAN ID) | 12 bits |
| MAC address | 48 bits |

Election order:

1. Lowest priority (including VLAN ID).
2. Lowest MAC address if tied.

The configurable priority defaults to **32768**, in increments of 4096 (0–61440). Displayed priority includes the VLAN ID: 32769 for VLAN 1, 32778 for VLAN 10.

**PVST+ (Per-VLAN Spanning Tree):** one STP instance per VLAN. Different VLANs can have different root bridges.

### BPDUs

- Initially, every switch assumes it is the root.
- A superior BPDU replaces the local root information.
- In classic STP the root originates configuration BPDUs every 2 seconds (default Hello timer); non-root switches propagate updated information.

## 3. Choose STP port roles

| Role | Meaning | Normal stable state |
| --- | --- | --- |
| Root port (RP) | Best path toward the root bridge | Forwarding |
| Designated port (DP) | Best port on a network segment toward the root | Forwarding |
| Non-designated | Redundant port not selected for forwarding | Blocking |

- Every non-root switch: one root port per STP instance.
- Root bridge: no root port; its ordinary point-to-point links are designated.
- Each collision domain: one designated port.

### STP path cost

The root cost is the sum of incoming port costs along a path to the root. Higher-speed links normally have lower costs.

| Link speed | Default short STP cost |
| --- | ---: |
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

These are the classic short path costs used in the course; switches can also use the long path cost method.

### Elect the root port

Choose in this order:

1. Lowest total root path cost (neighbor's advertised cost + receiving port's cost).
2. Lowest upstream neighbor Bridge ID.
3. Lowest upstream neighbor Port ID.
4. Lowest local Port ID, if all received information is identical.

**Port ID = port priority (default 128) + port number.** Lower wins.

The third tie-breaker compares the **neighbor's sending port**, not the local receiving port.

### Elect the designated port on each segment

Compare the switches on that segment:

1. Lowest root path cost.
2. Lowest Bridge ID.
3. Lowest sending Port ID if needed.

A port that is neither root nor designated becomes non-designated (blocking in classic STP).

## 4. Apply the election rules

Consider three switches in a triangle, all connected using 1 Gbps links.

- SW1 has the lowest Bridge ID: it becomes root.
- SW2 and SW3 each choose their direct link to SW1 as root port (cost 4 instead of 8 via the other switch).
- SW1's ports toward SW2 and SW3 are designated.
- On the SW2–SW3 segment, both have root cost 4. If SW2 has the lower Bridge ID, its port becomes designated and SW3's port blocks.

<!-- Diagram suggestion: compact triangle showing root bridge, root ports, designated ports and one blocked port. -->

**Election order:** root bridge → root ports → designated ports → remaining ports block.

## 5. Verify STP

```
SW1# show spanning-tree
SW1# show spanning-tree vlan 1
```

| Field | Meaning |
| --- | --- |
| Root ID | Elected root bridge priority and MAC |
| Bridge ID | Local switch priority and MAC |
| Cost | Local switch's path cost to root |
| Role | Root, Desg, Altn (output may use alternate for a blocking redundant port) |
| Sts | FWD (forwarding), BLK (blocking), or transitional state |
| Cost (port table) | Individual interface cost |
| Prio.Nbr | Port priority and port number |

If Root ID matches the local Bridge ID, the switch is root and typically displays “This bridge is the root.”

Compare predicted roles with `show spanning-tree` for the same VLAN. A physically up link can still be blocking; this is normal.
