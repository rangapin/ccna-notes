# CCNA — Day 18: VLANs (Part 3)

## Native VLAN on Router on a Stick

There are two ways to handle the native VLAN on a router using Router on a Stick. Match the switch trunk's native VLAN (10 in these examples) and keep the parent interface enabled. Use one method for that subnet.

### Method 1 — Native VLAN on a Subinterface

Syntax: `R1(config-subif)# encapsulation dot1q VLAN-ID native`. Add `native` to the subinterface configuration:

```text
R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1q 10 native
R1(config-subif)# ip address 192.168.1.62 255.255.255.192
```

Traffic for VLAN 10 is then sent and received untagged on that trunk.

### Method 2 — Native VLAN on the Physical Interface

When replacing Method 1, remove its subinterface first to avoid overlapping IP networks. Assign the native VLAN's IP address to the physical interface:

```text
R1(config)# no interface g0/0.10
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.62 255.255.255.192
R1(config-if)# no shutdown
```

No `encapsulation dot1q` command is required on the physical interface. Other VLANs retain tagged subinterfaces.

Wireshark example: VLAN20 host `192.168.1.65` pings VLAN10 host `192.168.1.1`. SW2 → R1 carries TPID `0x8100`, VID `20`, PCP/DEI `0`, then inner EtherType `0x0800` (IPv4). R1 → SW2 has no tag because VLAN10 is native; the reverse reply is untagged until R1 routes it into tagged VLAN20. DEI `0` means not marked drop eligible, not guaranteed immunity from congestion loss.


## Multilayer Switches

A multilayer switch is capable of both switching AND routing. It is also called a Layer 3 switch.

It can:

- switch frames within a VLAN
- route packets between VLANs
- use Layer 3 physical interfaces with IP addresses
- create virtual interfaces for VLANs
- maintain a routing table and use routes like a router

This allows inter-VLAN routing to occur directly on the switch instead of sending all traffic to an external router.


## Switch Virtual Interfaces

An SVI is a Switch Virtual Interface. It is a virtual Layer 3 interface associated with a VLAN on a multilayer switch.

Each VLAN can have an SVI with an IP address. End hosts in that VLAN use the SVI address as their default gateway.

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

The lesson platform shows SVIs shutdown by default; explicitly use `no shutdown` and verify rather than assuming every IOS/platform default.

Creating an SVI does not automatically create the corresponding VLAN.


## Conditions for an SVI to Be Up/Up

An SVI can become operational only when all of these conditions are met:

1. The VLAN exists on the switch.
2. At least one active Layer 2 access/trunk port carries the VLAN and is in STP forwarding state (normal autostate behavior).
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


## Enabling Layer 3 Routing

A multilayer switch must have Layer 3 routing enabled:

```text
SW2(config)# ip routing
```

Without `ip routing`, the switch does not perform normal Layer 3 routing between its routed interfaces and SVIs. `show ip route` shows **no routes at all**, not even connected ones, until it is enabled.


## Routed Ports

A physical switch interface can be converted from a Layer 2 switchport into a routed port.

```text
SW2(config)# interface g0/1
SW2(config-if)# no switchport
SW2(config-if)# ip address 192.168.1.194 255.255.255.252
SW2(config-if)# no shutdown
```

The `no switchport` command makes the interface operate as a Layer 3 interface, similar to a router interface. While the port is still a switchport, `ip address` isn't even offered (`ip ?` has no `address` option).

A routed link can then connect the multilayer switch to another router.

```text
VLANs ---- SW2 ---- 192.168.1.192/30 ---- R1
           L3 switch       routed link
```


## Default Route from a Multilayer Switch

If the multilayer switch needs a route to destinations beyond its directly connected networks, a static default route can be configured:

```text
SW2(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.193
```

Connected and local routes for operational SVIs and routed ports appear automatically in `show ip route`.


## Resetting an Interface

An interface can be returned to its default configuration with:

```text
SW2(config)# default interface g0/1
```

This removes the interface's existing settings; reapply its intended configuration. `no interface g0/0.10` deletes a router subinterface; some IOS versions keep it listed as `deleted` until reload.

Verify with `SW2# show ip interface brief`, `SW2# show ip route`, and `SW2# show interfaces status` (`routed` in the VLAN column). ROAS shares a router trunk and may become a bottleneck; SVI routing keeps inter-VLAN traffic inside the multilayer switch. The external router needs return routes to the VLAN subnets for two-way external reachability.
