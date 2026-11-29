# Day 18 — VLANs (Part 3)

## Native VLAN on Router on a Stick

If the switch trunk sends VLAN 10 untagged, configure the matching router subinterface as native.

```text
R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1q 10 native
R1(config-subif)# ip address 192.168.1.62 255.255.255.192
```

On supported IOS routers, the physical interface can instead hold the native VLAN gateway IP. If switching methods, remove the native subinterface before assigning its address to the parent interface. Keep the physical link enabled and the remaining VLANs tagged on their subinterfaces.

## Routing on a Multilayer Switch

| Interface | Purpose | IOS configuration |
| --- | --- | --- |
| Switch virtual interface (SVI) | Logical Layer 3 interface for a VLAN, often its gateway | `interface vlan VLAN_ID` |
| Routed port | Physical Layer 3 interface for a point-to-point link or other routed network | `no switchport` under the port |

Enable IPv4 forwarding with **`ip routing`**. For an SVI to be **up/up**, the VLAN must exist and be active, the SVI must be enabled, and at least one eligible Layer 2 port must be up and forwarding for that VLAN. The member can be an access port or a trunk carrying the VLAN.

## Example — SVI Gateways and a Routed Uplink

```text
SW2(config)# ip routing
SW2(config)# vlan 10
SW2(config-vlan)# exit
SW2(config)# vlan 20
SW2(config-vlan)# exit
SW2(config)# interface vlan 10
SW2(config-if)# ip address 192.168.1.62 255.255.255.192
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)# interface vlan 20
SW2(config-if)# ip address 192.168.1.126 255.255.255.192
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)# interface g0/1
SW2(config-if)# no switchport
SW2(config-if)# ip address 192.168.1.193 255.255.255.252
SW2(config-if)# no shutdown
SW2(config-if)# exit
SW2(config)# ip route 0.0.0.0 0.0.0.0 192.168.1.194
```

Use the SVI addresses as host gateways. The upstream router uses `192.168.1.194/30` and needs return routes to both VLANs.

Check VLAN membership with `show vlan brief`, interface state with `show ip interface brief`, and connected/default routes with `show ip route`. On supported platforms, `default interface INTERFACE_ID` resets the port's configuration to its defaults.
