# Day 21 — Spanning Tree Protocol (Part 2)

## Classic STP States and Timers

| State | Forwards data | Learns MACs | BPDU behaviour |
| --- | --- | --- | --- |
| Blocking | No | No | Receives |
| Listening | No | No | Participates in STP |
| Learning | No | Yes | Participates in STP |
| Forwarding | Yes | Yes | Participates in STP |
| Disabled | No | No | None |

**Hello** defaults to **2 seconds**. **Forward Delay** is **15 seconds** in Listening and another **15 seconds** in Learning. **Max Age** is **20 seconds** for aging root information. When a failure must be detected by BPDU timeout, convergence can take about **50 seconds** with the default timers.

Classic configuration BPDUs carry root ID, advertised root path cost, sender Bridge ID, sending Port ID, topology-change flags and timer values. The standard destination is `0180.c200.0000`; Cisco PVST+ uses `0100.0ccc.cccd` for its per-VLAN BPDUs.

## Set the Root and Tune Paths

Cisco PVST+ runs classic STP per VLAN. Select a primary and secondary root for each VLAN. Different root switches can spread traffic across redundant links.

```text
SW1(config)# spanning-tree mode pvst
SW1(config)# spanning-tree vlan 10 root primary
SW2(config)# spanning-tree vlan 10 root secondary
```

The root macros set a priority at configuration time. Common values are **24576** for primary and **28672** for secondary. Use `spanning-tree vlan VLAN_ID priority PRIORITY` for an explicit setting. Bridge priority changes in steps of 4096.

On an interface, `spanning-tree vlan VLAN_ID cost COST` changes the receiving switch's path cost. `spanning-tree vlan VLAN_ID port-priority PRIORITY` affects a neighbour comparing sending Port IDs. Port priority ranges from **0 to 240 in steps of 16**, with a default of **128**.

## Protect STP Ports

| Feature | Behaviour | Interface command |
| --- | --- | --- |
| PortFast | Immediately forwards on an appropriate edge port | `spanning-tree portfast` |
| BPDU Guard | Err-disables the port when it receives a BPDU | `spanning-tree bpduguard enable` |
| Root Guard | Holds the port root-inconsistent while it receives superior BPDUs | `spanning-tree guard root` |
| Loop Guard | Holds an eligible port loop-inconsistent if expected BPDUs stop | `spanning-tree guard loop` |
| BPDU Filter | Interface mode suppresses sending and receiving BPDUs and can allow a loop | `spanning-tree bpdufilter enable` |

Use PortFast and BPDU Guard together on end-host ports. Global `spanning-tree portfast default` enables PortFast on nontrunking ports, and `spanning-tree portfast bpduguard default` adds BPDU Guard to operational PortFast ports. Use PortFast on a trunk only when it is an edge connection, such as to an appropriate host. Some IOS versions use `portfast edge` syntax.

Root Guard fits a designated port where superior BPDUs should never arrive. Loop Guard fits redundant root or non-designated paths expected to receive BPDUs. A port can use only one of these guards.

Global `spanning-tree portfast bpdufilter default` is conditional. An operational PortFast port sends initial BPDUs, then suppresses them. A received BPDU removes operational PortFast and filtering so the port participates in STP.

## Verify and Recover

- `show spanning-tree vlan VLAN_ID` shows the root, costs, roles and states. `show spanning-tree inconsistentports` identifies Root Guard or Loop Guard blocks.
- For BPDU Guard, remove the cause, then use `shutdown` followed by `no shutdown` on the affected interface.
- Optional automatic recovery requires `errdisable recovery cause bpduguard`. The interval defaults to **300 seconds** and can be set with `errdisable recovery interval SECONDS`. Check both settings with `show errdisable recovery`.
