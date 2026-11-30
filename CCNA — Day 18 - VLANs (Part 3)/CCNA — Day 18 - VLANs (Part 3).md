# CCNA — Day 18: VLANs (Part 3)

## Native VLAN on Router on a Stick

There are two ways to handle the **native VLAN** on a router using Router on a Stick.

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

---

## Multilayer Switches

A **multilayer switch**, also called a **Layer 3 switch**, can perform both **switching and routing**.

It can:

- switch frames within a VLAN
- route packets between VLANs
- use Layer 3 physical interfaces with IP addresses
- create virtual interfaces for VLANs
- maintain a routing table and use routes like a router

This allows inter-VLAN routing to occur directly on the switch instead of sending all traffic to an external router.

---

## Switch Virtual Interfaces

An **SVI** is a **Switch Virtual Interface**. It is a virtual Layer 3 interface associated with a VLAN on a multilayer switch.

Each VLAN can have an SVI with an IP address. End hosts in that VLAN use the SVI address as their **default gateway**.

```text
VLAN10 PCs ----\
                \
VLAN20 PCs ----- SW2  Layer 3 switch
                 |\
VLAN30 PCs -----/ |
                   |
          SVIs route between VLANs
```

Example:

```text
SW2(config)# interface vlan 10
SW2(config-if)# ip address 192.168.1.62 255.255.255.192
SW2(config-if)# no shutdown
```

SVIs are **shutdown by default**, so `no shutdown` is required.

Creating an SVI does **not** automatically create the corresponding VLAN.

---

## Conditions for an SVI to Be Up/Up

An SVI can become operational only when all of these conditions are met:

1. The VLAN exists on the switch.
2. At least one access port in the VLAN is up/up, **or** an up/up trunk port allows that VLAN.
3. The VLAN itself is not shutdown.
4. The SVI is not shutdown.

```text
VLAN exists
     +
Active access/trunk path for VLAN
     +
VLAN not shutdown
     +
SVI no shutdown
     ↓
SVI can become up/up
```

---

## Enabling Layer 3 Routing

A multilayer switch must have Layer 3 routing enabled:

```text
SW2(config)# ip routing
```

Without `ip routing`, the switch does not perform normal Layer 3 routing between its routed interfaces and SVIs.

---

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

---

## Default Route from a Multilayer Switch

If the multilayer switch needs a route to destinations beyond its directly connected networks, a static default route can be configured:

```text
SW2(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.193
```

Connected and local routes for operational SVIs and routed ports appear automatically in `show ip route`.

---

## Resetting an Interface

An interface can be returned to its default configuration with:

```text
SW2(config)# default interface g0/1
```

This is useful before reconfiguring a switchport as a routed port or changing its role.
