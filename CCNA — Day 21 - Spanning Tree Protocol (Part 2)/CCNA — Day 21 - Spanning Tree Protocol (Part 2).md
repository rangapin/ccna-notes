# Spanning Tree Protocol (Part 2)

## 1. Classic STP port states

| State | BPDUs | Learns MACs | Forwards data |
| --- | --- | --- | --- |
| Blocking | Receives only | No | No |
| Listening | Sends/receives* | No | No |
| Learning | Sends/receives* | Yes | No |
| Forwarding | Sends/receives* | Yes | Yes |
| Disabled | No | No | No |

*BPDU transmission depends on port role: configuration BPDUs are forwarded out designated ports.

Blocking and Forwarding are stable states. Listening and Learning are transitional.

### STP timers

| Timer | Default | Purpose |
| --- | ---: | --- |
| Hello | 2 s | Interval between configuration BPDUs |
| Forward Delay | 15 s | Time spent in each of Listening and Learning |
| Max Age | 20 s | Time before received BPDU information expires |

The root bridge determines the timers for the spanning tree.

- Blocking → Forwarding: Listening + Learning (30 s); potentially 50 s if Max Age must expire first.
- Forwarding → Blocking: immediate.

Standard STP BPDU destination: 0180.C200.0000. Cisco PVST+ destination: 0100.0CCC.CCCD.

## 2. Configure the root bridge

Choose the root deliberately, typically a distribution switch. Cisco PVST+ creates one tree per VLAN.

```
SW1(config)# spanning-tree mode pvst
SW1(config)# spanning-tree vlan 10 root primary
SW1(config)# spanning-tree vlan 20 root secondary

SW2(config)# spanning-tree vlan 20 root primary
SW2(config)# spanning-tree vlan 10 root secondary
```

| Command | Effect |
| --- | --- |
| `spanning-tree vlan 10 root primary` | Sets priority to 24576, or 4096 below the existing root if necessary |
| `spanning-tree vlan 10 root secondary` | Sets priority to 28672 |
| `spanning-tree vlan 10 priority 4096` | Explicitly sets the base priority |

Root primary/secondary are priority-setting commands, not permanent roles. The normal election rules still apply.

VLAN 10 uses SW1 as its preferred root; VLAN 20 uses SW2. This distributes forwarding across different links.

### Influence port selection

```
SW1(config)# interface g0/1
SW1(config-if)# spanning-tree vlan 10 cost 10
SW1(config-if)# spanning-tree vlan 10 port-priority 64
```

- Cost: influences the preferred path to the root.
- Port priority: influences Port ID tie-breakers. Default 128, configurable in increments of 16.

## 3. STP protection features

| Feature | Trigger / purpose | Result |
| --- | --- | --- |
| PortFast | Endpoint link comes up | Immediately forwards |
| BPDU Guard | Any BPDU received | Err-disabled |
| BPDU Filter | Suppress BPDUs | Behavior depends on configuration |
| Root Guard | Superior BPDU received | Root-inconsistent (blocks) |
| Loop Guard | Expected BPDUs stop arriving | Loop-inconsistent (blocks) |

### PortFast

Skips Listening and Learning so endpoints can communicate immediately. Use on end-host ports, not switch-to-switch links.

```
SW1(config)# interface f0/1
SW1(config-if)# spanning-tree portfast
SW1(config-if)# exit
SW1(config)# spanning-tree portfast default
```

The global command applies to access ports. For an endpoint trunk (e.g. ROAS or a virtualization host), use `spanning-tree portfast trunk`. Override global PortFast with `spanning-tree portfast disable`.

PortFast does not stop BPDUs. If a PortFast port receives one, it returns to normal STP behavior unless BPDU Guard disables it.

### BPDU Guard

Protects edge ports from unexpected switches.

```
SW1(config-if)# spanning-tree bpduguard enable
SW1(config-if)# exit
SW1(config)# spanning-tree portfast bpduguard default
```

The global command applies to PortFast-enabled interfaces. To override it on one port, use `spanning-tree bpduguard disable`.

Recover an err-disabled port after fixing the cause using `shutdown` then `no shutdown`.

### ErrDisable Recovery

Automatically re-enables err-disabled ports after a specified interval. Disabled by default; default interval 300 seconds.

```
SW1(config)# errdisable recovery cause bpduguard
SW1(config)# errdisable recovery interval 300
```

If the cause remains, the port can become err-disabled again.

### BPDU Filter

| Configuration | Behavior |
| --- | --- |
| Global: `spanning-tree portfast bpdufilter default` | PortFast ports send a few initial BPDUs, then stop. Receiving a BPDU disables filtering and PortFast, restoring normal STP. |
| Interface: `spanning-tree bpdufilter enable` | Stops sending and processing BPDUs; effectively disables STP on the port. |

Interface-level filtering can create loops. Prefer the global PortFast-specific behavior if filtering is required. Override with `spanning-tree bpdufilter disable`.

### Root Guard

Prevents an unexpected switch from becoming root through a protected designated port.

```
SW1(config-if)# spanning-tree guard root
```

A superior BPDU causes root-inconsistent blocking (BKN / ROOT_Inc in IOS). Automatically recovers when superior BPDUs stop.

### Loop Guard

Protects root and non-designated ports against missing BPDUs (e.g. a unidirectional link). Without it, a blocking port could incorrectly become designated and forward.

```
SW1(config-if)# spanning-tree guard loop
SW1(config-if)# exit
SW1(config)# spanning-tree loopguard default
```

When Max Age expires, the port becomes loop-inconsistent (BKN); automatically recovers when BPDUs resume.

`spanning-tree guard none` disables the interface guard. Root Guard and Loop Guard are mutually exclusive; an explicit Root Guard overrides global Loop Guard.

Modern IOS may display the keyword `edge` in PortFast commands.

## 4. Verify STP

| Command | Check |
| --- | --- |
| `show spanning-tree vlan 10` | Root ID, costs, roles/states |
| `show spanning-tree interface g0/1 detail` | PortFast, guard status, BPDU counters |
| `show spanning-tree inconsistentports` | Root/loop-inconsistent ports |
| `show interfaces status` | Err-disabled ports |
| `show errdisable recovery` | Enabled causes and timer |
