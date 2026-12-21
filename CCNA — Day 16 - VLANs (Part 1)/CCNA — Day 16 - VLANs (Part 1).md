# VLANs (Part 1)

A **Virtual Local Area Network (VLAN)** divides a Layer 2 network into separate logical broadcast domains. Hosts can belong to different VLANs even when connected to the same physical switch.

## 1. Why VLANs are needed

By default, a switch floods broadcasts out all other ports in the same VLAN. Without VLAN separation, all devices on a switched LAN share the same broadcast domain.

A **broadcast domain** is the group of devices that can receive an Ethernet broadcast (destination MAC FFFF.FFFF.FFFF).

VLANs:
- Reduce the number of devices receiving each broadcast.
- Separate groups of users or devices (e.g. Engineering, HR, Sales).
- Allow network policies to be applied when traffic is routed between groups.

| Concept | Layer |
| --- | --- |
| VLAN: broadcast domain | 2 |
| IP subnet: network of IP addresses | 3 |

Normally, each VLAN has its own subnet. **Inter-VLAN communication requires routing**, even if hosts are mistakenly assigned addresses in the same subnet.

## 2. Access ports

An **access port** belongs to one data VLAN and normally sends and receives untagged Ethernet frames. It connects an end host to that VLAN.

| VLAN | Name | Subnet | Gateway (last usable) |
| --- | --- | --- | --- |
| 10 | Engineering | 10.0.0.0/26 | 10.0.0.62 |
| 20 | HR | 10.0.0.64/26 | 10.0.0.126 |
| 30 | Sales | 10.0.0.128/26 | 10.0.0.190 |

All three networks use 255.255.255.192.

## 3. Create VLANs and assign interfaces

```
SW1(config)# vlan 10
SW1(config-vlan)# name Engineering
SW1(config-vlan)# exit
SW1(config)# vlan 20
SW1(config-vlan)# name HR
SW1(config-vlan)# exit
SW1(config)# vlan 30
SW1(config-vlan)# name Sales
SW1(config-vlan)# exit
SW1(config)# interface range f0/1 - 2
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
```

Repeat the access port configuration on the appropriate interfaces for VLANs 20 and 30. The same VLAN can contain several switch ports.

- Default access VLAN: **1**.
- Default VLANs: 1 and 1002–1005 (legacy reserved VLANs).
- Assigning a nonexistent normal-range VLAN to a port can create it automatically on common IOS switches; create and name it explicitly for clarity.

### Verify VLAN membership

```
SW1# show vlan brief
SW1# show interfaces f0/1 switchport
```

`show vlan brief` displays VLAN IDs, names, status and assigned access ports. `show interfaces ... switchport` shows the administrative/operational mode and access VLAN of a specific interface.

## 4. Route between VLANs using separate interfaces

Legacy inter-VLAN routing uses **one physical router interface per VLAN**. The switch port facing each router interface must be an access port in that VLAN.

```
SW1(config)# interface g0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
R1(config)# interface g0/0
R1(config-if)# ip address 10.0.0.62 255.255.255.192
R1(config-if)# no shutdown
```

Repeat for the other VLANs with separate router interfaces and their gateway IPs. Each PC uses the router interface in its own VLAN as its default gateway.

R1 learns all three connected routes automatically. The disadvantage: one router interface and switch port per VLAN. Router-on-a-stick solves this using a trunk.

## 5. Broadcasts and verification

A broadcast in VLAN 10 is flooded only within VLAN 10, not into VLANs 20 or 30. Routers do not normally forward Layer 2 broadcasts between VLANs.

Test using ping between hosts in the same VLAN and then between VLANs. If inter-VLAN ping fails, verify access port membership, IP addresses, masks, gateway addresses and router interfaces.
