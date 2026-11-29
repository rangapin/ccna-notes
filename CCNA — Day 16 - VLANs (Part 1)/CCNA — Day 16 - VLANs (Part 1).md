# Day 16 — VLANs (Part 1)

## Broadcast Domains

A **VLAN** is a logical Layer 2 broadcast domain. A switch floods broadcasts through forwarding ports in the same VLAN. Multiple VLANs can share one physical switch while keeping their Layer 2 traffic separate.

Each VLAN normally has its own IP subnet. Devices in different VLANs communicate through a router or multilayer switch. With one router interface per VLAN, connect each router interface to an access port in the corresponding VLAN and use its IP as that subnet's gateway.

| Switchport | Carries | Typical connection |
| --- | --- | --- |
| Access | One data VLAN, normally untagged | PC, printer or dedicated router interface |
| Trunk | Multiple VLANs | Switch-to-switch or a router with VLAN subinterfaces |

On common Catalyst switches, ports initially belong to **VLAN 1**. VLANs **1002–1005** are reserved legacy defaults.

## Configure Access Ports

Create VLAN 10 before assigning ports to it. In this example, Engineering uses `192.168.1.0/26`, with `192.168.1.62` as the default gateway.

```text
SW1# configure terminal
SW1(config)# vlan 10
SW1(config-vlan)# name Engineering
SW1(config-vlan)# exit
SW1(config)# interface range g1/0 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# exit
SW1(config)# interface g0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# end
SW1# show vlan brief
```

Connect R1's `G0/0` to SW1's `G0/1`. Configure `ip address 192.168.1.62 255.255.255.192` and `no shutdown` on R1's interface. Repeat the design with a separate VLAN, subnet and router interface for each department. Reserve one usable address per VLAN for its gateway.

Use `show vlan brief` to check active VLANs and access-port membership. Use `show interfaces INTERFACE_ID switchport` to check the mode and access VLAN. If local connectivity works and inter-VLAN traffic fails, check the host gateways and the router's interface states.
