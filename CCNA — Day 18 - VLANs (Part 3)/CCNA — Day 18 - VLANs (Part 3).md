# VLANs (Part 3)

Inter-VLAN routing can use router subinterfaces (ROAS) or a multilayer switch's VLAN interfaces (SVIs).

## 1. Native VLAN with router-on-a-stick

If a router must route untagged native VLAN traffic, configure it to match the switch's native VLAN.

Option 1: native VLAN on a subinterface.

```
R1(config)# interface g0/0.99
R1(config-subif)# encapsulation dot1q 99 native
R1(config-subif)# ip address 192.168.99.1 255.255.255.0
```

Option 2: place the native VLAN IP on the physical interface instead (without a native subinterface).

```
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.99.1 255.255.255.0
R1(config-if)# no shutdown
```

Choose **one** method. Other VLANs still use tagged subinterfaces. On the switch, set `switchport trunk native vlan 99` and allow VLAN 99 if it carries traffic.

## 2. Multilayer switches

A Layer 2 switch forwards frames using MAC addresses. A **multilayer switch (Layer 3 switch)** can also route IP packets.

| Interface type | Function |
| --- | --- |
| Layer 2 switchport | Access or trunk port; forwards frames |
| SVI (Switch Virtual Interface) | Logical Layer 3 interface associated with a VLAN |
| Routed port | Physical Layer 3 interface, like a router interface |

A Layer 2 switch can have an SVI for management, but this does not mean it can perform inter-VLAN routing.

## 3. Configure inter-VLAN routing with SVIs

Create the VLANs and assign the relevant access/trunk ports as before. Enable IP routing on the multilayer switch and assign an SVI to each VLAN.

```
SW2(config)# ip routing
SW2(config)# interface vlan 10
SW2(config-if)# ip address 10.0.0.62 255.255.255.192
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)# interface vlan 20
SW2(config-if)# ip address 10.0.0.126 255.255.255.192
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)# interface vlan 30
SW2(config-if)# ip address 10.0.0.190 255.255.255.192
SW2(config-if)# no shutdown
```

Each SVI is the default gateway for its VLAN. SW2 learns connected routes to operational SVIs when IP routing is enabled.

### When is an SVI up/up?

- VLAN exists and is active.
- SVI is enabled with `no shutdown` (new SVIs are shut down by default in the course).
- At least one access or trunk port is up and forwarding for that VLAN.

## 4. Replace ROAS with a routed link

The switch can route between its own VLANs directly. A single Layer 3 point-to-point connection to an upstream router handles external traffic.

First remove any old subinterfaces from the router and reset the former trunk on the switch if repurposing existing interfaces.

```
R1(config)# no interface g0/0.10
R1(config)# no interface g0/0.20
R1(config)# no interface g0/0.30
R1(config)# interface g0/0
R1(config-if)# ip address 10.0.1.1 255.255.255.252
R1(config-if)# no shutdown

SW2(config)# default interface g0/1
SW2(config)# interface g0/1
SW2(config-if)# no switchport
SW2(config-if)# ip address 10.0.1.2 255.255.255.252
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)# ip route 0.0.0.0 0.0.0.0 10.0.1.1
```

- `default interface`: resets the old trunk configuration.
- `no switchport`: converts the port to Layer 3; it no longer belongs to a VLAN.
- /30 transit subnet: two usable addresses.

R1 needs return routes to the VLAN networks unless already learned:

```
R1(config)# ip route 10.0.0.0 255.255.255.192 10.0.1.2
R1(config)# ip route 10.0.0.64 255.255.255.192 10.0.1.2
R1(config)# ip route 10.0.0.128 255.255.255.192 10.0.1.2
```

The PC gateways stay the same: their IPs have moved from R1's subinterfaces to SW2's SVIs.

| Switch | Default gateway/route |
| --- | --- |
| Layer 2, IP routing disabled | `ip default-gateway` (management only) |
| Layer 3, IP routing enabled | `ip route 0.0.0.0 0.0.0.0 next-hop` |

## 5. Verify and troubleshoot

| Command | Purpose |
| --- | --- |
| `show ip interface brief` | SVI and routed port addresses/state |
| `show ip route` | Connected VLAN networks, upstream default route |
| `show interfaces g0/1 switchport` | Switchport disabled on routed port |
| `show vlan brief` | VLAN existence and access port membership |
| `show interfaces trunk` | VLANs on remaining Layer 2 trunks |

Test same-VLAN connectivity, then inter-VLAN connectivity, then connectivity to an upstream destination. If local inter-VLAN traffic works but external traffic fails, check the routed link and routes in both directions.
