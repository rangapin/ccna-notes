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

<br>
A forwarding port can move directly to blocking because blocking cannot create a loop. A blocking port cannot move directly to forwarding; it must pass through the transitional states first.

---

## STP Timers

| Timer | Default | Purpose |
| --- | ---: | --- |
| **Hello** | 2 seconds | How often the root bridge sends Hello BPDUs |
| **Forward Delay** | 15 seconds | Time spent in Listening and again in Learning |
| **Max Age** | 20 seconds | How long BPDU information can age before STP reevaluates the topology |

The **root bridge's timer values** determine the timers used throughout the STP topology.

A switch receiving BPDUs resets the Max Age timer. If BPDUs stop arriving and the timer reaches zero, STP reevaluates the topology.

A blocked port that must become forwarding can therefore require up to:

```text
Max Age        20 s
Listening      15 s
Learning       15 s
------------------
Maximum        50 s
```

---

## BPDU Forwarding and Destination MAC Addresses

After STP converges, the root bridge originates Hello BPDUs. Other switches forward those BPDUs through their **designated ports**.

BPDU destination MAC addresses differ by STP implementation:

| STP type | Destination MAC |
| --- | --- |
| Standard STP | `0180.c200.0000` |
| Cisco PVST+ | `0100.0ccc.cccd` |

**PVST** supports ISL trunks. **PVST+** supports 802.1Q trunks.

---

## Basic STP Configuration

Configure PVST mode:

```text
SW1(config)# spanning-tree mode pvst
```

Configure a switch as the primary root for a VLAN:

```text
SW1(config)# spanning-tree vlan VLAN-ID root {primary | secondary}     ! syntax
SW1(config)# spanning-tree vlan 10 root primary                        ! example
```

This sets the bridge priority to **24576**, or to **4096 less than the current root's priority** if a lower value is required.

Configure a secondary root:

```text
SW1(config)# spanning-tree vlan 10 root secondary
```

This sets the bridge priority to **28672**.

With default settings, **every VLAN elects the same root** and blocks the same ports. Making different switches root for different VLANs spreads traffic across the redundant links (load balancing). Always include the VLAN: PVST+ settings are per VLAN.

```text
VLAN10: SW1 primary root, SW2 secondary
VLAN20: SW2 primary root, SW1 secondary
```

---

## Interface STP Settings

Change the STP cost of an interface for a VLAN:

```text
SW1(config-if)# spanning-tree vlan VLAN-ID cost COST         ! syntax
SW1(config-if)# spanning-tree vlan 10 cost 10                ! example
```

Change the STP port priority:

```text
SW1(config-if)# spanning-tree vlan VLAN-ID port-priority PRIORITY   ! syntax: 0–240, steps of 16, default 128
SW1(config-if)# spanning-tree vlan 10 port-priority 64              ! example
```

These settings influence STP path and port-role selection.

- Raising a port's **cost** on a switch can change **that switch's** root port, because cost is the first criterion.
- **Port priority** is the **last** tiebreaker (after root cost and neighbor bridge ID). It affects the **neighbor's** root port choice, since the neighbor compares the sender's port ID. If root costs already differ, changing it has no effect.
- A higher number means a **lower** priority: 240 is the least preferred.

---

## PortFast

**PortFast** allows a port to enter the forwarding state immediately, bypassing the Listening and Learning states.

It is intended for ports connected to **end hosts**, where another switch is not expected.

```text
PC ---- SW1
       G0/1
       PortFast
       ↓
Immediate Forwarding
```

<br>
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

Plain `spanning-tree portfast` on a trunk gives a warning that it "will only have effect when the interface is in a non-trunking mode". For a trunk to an end host (e.g. a WLC), use `portfast trunk`.

View detailed STP information for an interface:

```text
SW1# show spanning-tree interface g0/1 detail
```

A PortFast-enabled port still sends BPDUs. If it receives a BPDU and no protective feature prevents it, it stops behaving as an edge PortFast port and operates as a normal STP port.

---

## BPDU Guard

**BPDU Guard** protects edge ports by placing a port into the **err-disabled** state if it receives a BPDU.

```text
PC expected
   |
SW1 G0/1  PortFast + BPDU Guard
   |
Unexpected switch sends BPDU
   ↓
G0/1 err-disabled
```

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

---

## ErrDisable Recovery

**ErrDisable Recovery** can automatically re-enable ports after an err-disable condition.

View its status:

```text
SW1# show errdisable recovery
```

The default recovery interval is **300 seconds (5 minutes)**.

Change the interval:

```text
SW1(config)# errdisable recovery interval SECONDS     ! syntax
SW1(config)# errdisable recovery interval 60          ! example
```

Enable automatic recovery for BPDU Guard violations:

```text
SW1(config)# errdisable recovery cause CAUSE          ! syntax: CAUSE is a keyword such as bpduguard, psecure-violation, dhcp-rate-limit, arp-inspection
SW1(config)# errdisable recovery cause bpduguard      ! example
```

---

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

This applies BPDU Filter to PortFast-enabled ports. If one of those ports receives a BPDU, **PortFast and BPDU Filter are disabled on that port**, and it operates as a normal STP port.

Disable the inherited global setting on one interface with:

```text
SW1(config-if)# spanning-tree bpdufilter disable
```

Suppressing BPDUs removes an important loop-prevention signal, so BPDU Filter must be used only where its behavior is understood.

---

## Root Guard

**Root Guard** prevents an unexpected switch from becoming the root bridge through a protected port.

Enable it on an interface:

```text
SW1(config-if)# spanning-tree guard root
```

If the port receives a **superior BPDU**, it enters the:

```text
Broken (Root Inconsistent)
```

state. The physical interface remains up/up, but STP blocks forwarding.

In `show spanning-tree` output:

```text
BKN       = Broken
ROOT_Inc  = Root Inconsistent
```

When superior BPDUs stop arriving, the port automatically recovers. Root Guard does not require a global default command.

---

## Loop Guard

A **unidirectional link** carries traffic successfully in only one direction. It is often caused by a **Layer 1 problem**, particularly on fiber links.

A unidirectional failure can cause an STP port to stop receiving BPDUs even though the link still appears up. Without additional protection, the switch may eventually move that port toward forwarding and create a loop.

**Loop Guard** prevents this. If a protected port stops receiving expected BPDUs and its Max Age expires, it enters:

```text
Broken (Loop Inconsistent)
```

The interface remains physically up/up, but STP blocks it.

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

---

## Root Guard vs Loop Guard

Root Guard and Loop Guard are **mutually exclusive on the same interface**.

| Feature | Protects against | Typical port behavior being protected |
| --- | --- | --- |
| **Root Guard** | An unexpected superior BPDU changing the root bridge | Prevents a designated port from becoming a root port |
| **Loop Guard** | Loss of expected BPDUs, such as from a unidirectional link | Prevents a root/non-designated port from becoming designated and forwarding |

If both are configured sequentially on the same interface, the later `spanning-tree guard ...` command replaces the earlier one. An interface-level Root Guard setting also overrides globally enabled Loop Guard on that interface.
