# CCNA — Day 21: Spanning Tree Protocol (Part 2)

## STP Port States

Classic 802.1D STP uses five port states:

| State | BPDUs | Regular traffic | Learns MACs | Type |
| --- | --- | --- | --- | --- |
| **Blocking** | Receives; does not send | No | No | Stable |
| **Listening** | Sends and receives | No | No | Transitional |
| **Learning** | Sends and receives | No | Yes | Transitional |
| **Forwarding** | Sends and receives | Yes | Yes | Stable |
| **Disabled** | No | No | No | Stable |

A **non-designated port** remains in the blocking state.

A root or designated port that is moving toward forwarding progresses through:

```text
Blocking
   ↓
Listening   15 seconds
   ↓
Learning    15 seconds
   ↓
Forwarding
```

A forwarding port can move directly to blocking because blocking cannot create a loop.

A blocking port cannot move directly to forwarding; it must pass through the transitional states first.

## STP Timers

| Timer | Default | Purpose |
| --- | ---: | --- |
| **Hello** | 2 seconds | How often the root bridge sends Hello BPDUs |
| **Forward Delay** | 15 seconds | Time spent in Listening and again in Learning |
| **Max Age** | 20 seconds | How long BPDU information can age before STP reevaluates the topology |

The **root bridge's timer values** determine the timers used throughout the STP topology.

A switch receiving BPDUs resets the Max Age timer.

If BPDUs stop arriving and the timer reaches zero, STP reevaluates the topology.

A blocked port that must become forwarding can therefore require up to:

```text
Max Age        20 s
Listening      15 s
Learning       15 s
---------------
Maximum        50 s
```

## BPDU Forwarding and Destination MAC Addresses

After STP converges, the root bridge originates Hello BPDUs.

Other switches forward those BPDUs through their **designated ports**.

BPDU destination MAC addresses differ by STP implementation:

| STP type | Destination MAC |
| --- | --- |
| Standard STP | `0180.c200.0000` |
| Cisco PVST+ | `0100.0ccc.cccd` |

**PVST** supports ISL trunks.

**PVST+** supports 802.1Q trunks.

## Configure the root bridge

```text
SW1(config)# spanning-tree mode pvst
```

Use different switches for the primary and secondary roles in a VLAN.

| Global configuration command | Bridge priority |
| --- | --- |
| `spanning-tree vlan 10 root primary` | 24576, or 4096 below the current root if needed |
| `spanning-tree vlan 10 root secondary` | 28672 |

To distribute traffic across redundant paths, reverse the preferred root for another VLAN.

| VLAN | Primary | Secondary |
| --- | --- | --- |
| 10 | SW1 | SW2 |
| 20 | SW2 | SW1 |

## Influence port selection

| Interface command | Effect |
| --- | --- |
| `spanning-tree vlan 10 cost 10` | Set the interface cost to 10 for VLAN 10 |
| `spanning-tree vlan 10 port-priority 64` | Set the port priority to 64 for VLAN 10 |

## Choose the right STP feature

| Situation | Feature | Result |
| --- | --- | --- |
| An end host connects | PortFast | Forward immediately |
| A protected edge port receives a BPDU | BPDU Guard | Err-disable the port |
| An err-disabled port needs automatic recovery | ErrDisable Recovery | Retry after the configured interval |
| BPDU transmission should be suppressed | BPDU Filter | Behaviour depends on configuration mode |
| A superior BPDU arrives | Root Guard | Block the port as root-inconsistent |
| Expected BPDUs stop arriving | Loop Guard | Block the port as loop-inconsistent after expiry |

## PortFast

**PortFast** allows a port to enter the forwarding state immediately, bypassing the Listening and Learning states.

It is intended for ports connected to **end hosts**, where another switch is not expected.

Enabling PortFast on a link between switches can allow a temporary or permanent Layer 2 loop.

Configure PortFast on one interface:

```text
SW1(config-if)# spanning-tree portfast
```

On IOS versions supporting the newer syntax, `edge` may also be accepted:

```text
SW1(config-if)# spanning-tree portfast edge
```

Enable PortFast by default on all access ports:

```text
SW1(config)# spanning-tree portfast default
```

A trunk can be explicitly configured for PortFast when appropriate:

```text
SW1(config-if)# spanning-tree portfast trunk
```

View detailed STP information for an interface:

```text
SW1# show spanning-tree interface g0/1 detail
```

A PortFast-enabled port still sends BPDUs.

If it receives a BPDU and no protective feature prevents it, it stops behaving as an edge PortFast port and operates as a normal STP port.

## BPDU Guard

**BPDU Guard** protects edge ports by placing a port into the **err-disabled** state if it receives a BPDU.

Configure it on one interface:

```text
SW1(config-if)# spanning-tree bpduguard enable
```

Enable it by default on all PortFast-enabled interfaces:

```text
SW1(config)# spanning-tree portfast bpduguard default
```

If it was enabled globally, disable it on a particular interface with:

```text
SW1(config-if)# spanning-tree bpduguard disable
```

Manually recover an err-disabled interface after the cause has been corrected:

```text
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

## ErrDisable Recovery

**ErrDisable Recovery** can automatically re-enable ports after an err-disable condition.

View its status:

```text
SW1# show errdisable recovery
```

The default recovery interval is **300 seconds (5 minutes)**.

Change the interval:

```text
SW1(config)# errdisable recovery interval 60
```

Enable automatic recovery for BPDU Guard violations:

```text
SW1(config)# errdisable recovery cause bpduguard
```

## BPDU Filter

**BPDU Filter** prevents a port from sending BPDUs, but its behavior differs depending on how it is configured.

### Interface Configuration

```text
SW1(config-if)# spanning-tree bpdufilter enable
```

In interface configuration mode, the port does not send BPDUs and **ignores received BPDUs**.

### Global PortFast Configuration

```text
SW1(config)# spanning-tree portfast bpdufilter default
```

This applies BPDU Filter to PortFast-enabled ports.

If one of those ports receives a BPDU, **PortFast and BPDU Filter are disabled on that port**, and it operates as a normal STP port.

Disable the inherited global setting on one interface with:

```text
SW1(config-if)# spanning-tree bpdufilter disable
```

Suppressing BPDUs removes an important loop-prevention signal, so BPDU Filter must be used only where its behavior is understood.

## Root Guard

**Root Guard** prevents an unexpected switch from becoming the root bridge through a protected port.

Enable it on an interface:

```text
SW1(config-if)# spanning-tree guard root
```

A **superior BPDU** puts the port in the **root-inconsistent** state.

The physical interface stays up/up, but STP blocks forwarding.

In `show spanning-tree`, look for `BKN` (Broken) and `ROOT_Inc` (Root Inconsistent).

When superior BPDUs stop arriving, the port automatically recovers.

Root Guard does not require a global default command.

## Loop Guard

A **unidirectional link** carries traffic successfully in only one direction.

It is often caused by a **Layer 1 problem**, particularly on fiber links.

A unidirectional failure can cause an STP port to stop receiving BPDUs even though the link still appears up.

Without additional protection, the switch may eventually move that port toward forwarding and create a loop.

**Loop Guard** blocks the port when expected BPDUs disappear and Max Age expires.

The physical link stays up/up, but the port becomes **loop-inconsistent**.

Configure Loop Guard on one port:

```text
SW1(config-if)# spanning-tree guard loop
```

Enable it by default on all ports:

```text
SW1(config)# spanning-tree loopguard default
```

Disable Loop Guard on a specific interface:

```text
SW1(config-if)# spanning-tree guard none
```

In `show spanning-tree` output:

```text
BKN       = Broken
LOOP_Inc  = Loop Inconsistent
```

The port automatically recovers when BPDUs are received again.

Loop Guard is most useful on **root and non-designated ports**, which are expected to receive BPDUs.

## Root Guard vs Loop Guard

Root Guard and Loop Guard are **mutually exclusive on the same interface**.

| Feature | Protects against | Typical port behavior being protected |
| --- | --- | --- |
| **Root Guard** | An unexpected superior BPDU changing the root bridge | Prevents a designated port from becoming a root port |
| **Loop Guard** | Loss of expected BPDUs, such as from a unidirectional link | Prevents a root/non-designated port from becoming designated and forwarding |

If both are configured sequentially on the same interface, the later `spanning-tree guard ...` command replaces the earlier one.

An interface-level Root Guard setting also overrides globally enabled Loop Guard on that interface.
