# Day 20 — Spanning Tree Protocol (Part 1)

## Layer 2 Loops

Redundant links protect against link failure. If those links form a Layer 2 loop, flooded frames can circulate, duplicate and overwhelm the network. A source MAC can also keep moving between ports as copies arrive from different directions.

**Spanning Tree Protocol (STP)**, historically IEEE **802.1D**, blocks redundant paths while keeping them available for failover. Switches exchange **Bridge Protocol Data Units (BPDUs)** to decide which ports forward.

| Stable role | State | Purpose |
| --- | --- | --- |
| Root | Forwarding | Non-root switch's best path towards the root |
| Designated | Forwarding | Port selected to forward for a segment |
| Non-designated | Blocking | Redundant port held out of the active path |

## Elect the Root Bridge

The switch with the **lowest Bridge ID** becomes root. The 64-bit Bridge ID contains 4 priority bits, 12 extended system ID bits and a 48-bit MAC address.

Cisco PVST maintains an instance per VLAN and uses the VLAN ID as the system ID extension. The default configured priority is **32768**, with increments of **4096**. The lowest MAC address breaks a tie at equal effective priority.

The root originates classic configuration BPDUs every **2 seconds** by default. Designated ports on other switches transmit updated root information.

## Choose Ports

Each non-root switch selects a root port by comparing, in order:

1. Lowest total **path cost** to the root, including the receiving link.
2. Lowest sending switch **Bridge ID**.
3. Lowest sending **Port ID**. Its port priority defaults to **128**.

On each segment, the designated port advertises the lowest root cost. Bridge ID and sending Port ID break ties.

| Link speed | Short path cost |
| --- | ---: |
| 10 Mbps | 100 |
| 100 Mbps | 19 |
| 1 Gbps | 4 |
| 10 Gbps | 2 |

### Example — Three-Switch Triangle

```text
        SW1
       /   \
     SW2───SW3
```

All links are 1 Gbps. At equal priorities, assume Bridge IDs sort SW1, SW2, SW3. SW1 wins root. SW2 and SW3 choose their direct links to it at cost **4** each. On the SW2–SW3 link, both advertise the same cost, so SW2's lower Bridge ID wins designated and SW3 blocks its port.

Use `show spanning-tree vlan VLAN_ID` to check the Root ID, local Bridge ID, path cost, roles and states. A root bridge has a designated forwarding port on each active attached segment.
