# CCNA — Day 18: VLANs (Part 3)

## Native VLAN on Router on a Stick

For **Router on a Stick (ROAS)**, native VLAN traffic crosses the trunk untagged.

Choose **one** place for VLAN 10’s gateway address, `192.168.1.62/26`.

| Interface | How it handles untagged frames |
| --- | --- |
| `g0/0.10` | Mark VLAN 10 as native on the subinterface |
| `g0/0` | Assign the address directly to the physical interface |

### Method 1 — Native VLAN on a Subinterface

Add `native` to the 802.1Q encapsulation command:

```text
R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1q 10 native
R1(config-subif)# ip address 192.168.1.62 255.255.255.192
```

Traffic for VLAN 10 is then sent and received **untagged** on that trunk.

### Method 2 — Native VLAN on the Physical Interface

Assign the native VLAN's IP address directly to the physical router interface:

```text
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.62 255.255.255.192
R1(config-if)# no shutdown
```

No `encapsulation dot1q` command is required for the physical interface because native-VLAN frames are untagged.

## Inter-VLAN routing on a multilayer switch

A **multilayer switch** (Layer 3 switch) switches frames within a VLAN and routes packets between VLANs.

It maintains a routing table, so traffic between VLANs doesn’t have to pass through an external router.

| Layer 3 interface | Where the IP address belongs |
| --- | --- |
| **SVI (Switch Virtual Interface)** | A virtual interface for a VLAN |
| **Routed port** | A physical interface, often connected to another router |

## Configure an SVI

Hosts in each VLAN use their own SVI’s IP address as their **default gateway**.

```text
VLAN 10 hosts ── SVI 10 ──┐
VLAN 20 hosts ── SVI 20 ──┼── SW2 routes between VLANs
VLAN 30 hosts ── SVI 30 ──┘
```

```text
SW2(config)# vlan 10
SW2(config-vlan)# exit
SW2(config)# interface vlan 10
SW2(config-if)# ip address 192.168.1.62 255.255.255.192
SW2(config-if)# no shutdown
```

**`vlan 10`** creates the Layer 2 broadcast domain. **`interface vlan 10`** creates its Layer 3 interface (SVI).

## Troubleshoot an SVI that isn’t up/up

| Command | What to look for |
| --- | --- |
| `show ip interface brief` | If Vlan10 is administratively down, use `no shutdown` on the SVI. |
| `show vlan brief` | VLAN 10 must exist and be active. Check access port membership. |
| `show interfaces status` | Look for a connected access port in VLAN 10. |
| `show interfaces trunk` | A trunk forwarding VLAN 10 can also keep the SVI up. |

> **Memory aid:** An SVI needs **three things up** — the VLAN, the SVI itself and at least one forwarding Layer 2 port in that VLAN.

At least one live Layer 2 port must be forwarding for VLAN 10. If the last such port goes down, the SVI’s line protocol normally goes down too.

## Enabling Layer 3 Routing

An active SVI alone doesn’t enable routing between VLANs.

```text
SW2(config)# ip routing
```

`ip routing` enables forwarding between SVIs and routed ports.

## Routed Ports

A physical switch interface can be converted from a Layer 2 switchport into a **routed port**.

```text
SW2(config)# interface g0/1
SW2(config-if)# no switchport
SW2(config-if)# ip address 192.168.1.194 255.255.255.252
SW2(config-if)# no shutdown
```

The `no switchport` command makes the interface operate as a Layer 3 interface, similar to a router interface.

A routed link can then connect the multilayer switch to another router.

```text
VLANs ---- SW2 ---- 192.168.1.192/30 ---- R1
           L3 switch       routed link
```

## Default Route from a Multilayer Switch

Send traffic with no more specific route to R1 at `192.168.1.193`:

```text
SW2(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.193
```

In `show ip route`, expect a connected route for `192.168.1.192/30`, a local route for `.194/32` and a static default via `.193`. R1 also needs routes back to the VLAN subnets via `.194`.

## Resetting an Interface

An interface can be returned to its default configuration with:

```text
SW2(config)# default interface g0/1
```

This is useful before reconfiguring a switchport as a routed port or changing its role.
