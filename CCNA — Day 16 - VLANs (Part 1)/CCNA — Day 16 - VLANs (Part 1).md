# CCNA — Day 16: VLANs (Part 1)

## LANs and Broadcast Domains

A LAN is a single broadcast domain, including all devices in that broadcast domain.

A broadcast domain is the group of devices which will receive a broadcast frame (destination MAC FFFF.FFFF.FFFF) sent by any one of the members.

Routers receive but do not forward these Layer 2 broadcasts. A router-to-router Ethernet link also forms a broadcast domain; adding switches alone does not split one.

```text
PC1 ----\
         \
PC2 ----- SW1 ----- R1
         /
PC3 ----/

Broadcast from PC1
        ↓
SW1 floods it to the other devices
in the same broadcast domain.
```

Large broadcast domains can create two problems:

- Performance: unnecessary broadcast traffic consumes network resources.
- Security: devices in the same Layer 2 broadcast domain can communicate directly without their traffic passing through a router or firewall where security policies could be applied.

Simply assigning devices to different Layer 3 subnets does not separate the Layer 2 broadcast domain if they remain connected through the same Layer 2 network.


## VLANs

A VLAN is a Virtual Local Area Network. VLANs logically divide a switch into separate Layer 2 broadcast domains.

```text
                 SW1
          ________|________
         |        |        |
      VLAN10   VLAN20   VLAN30
      Eng.       HR      Sales
```

Hosts in different VLANs are logically separated even when they connect to the same physical switch.

A Layer 2 switch does not forward traffic directly between VLANs, including broadcast and unknown unicast traffic. Communication between VLANs requires a device capable of inter-VLAN routing, such as a router or multilayer switch.

```text
VLAN10 ----\
            SW1 ---- R1 ---- Inter-VLAN routing
VLAN20 ----/
```

VLANs are configured on switch interfaces. Each access interface is assigned to the VLAN of the connected end host.

### Inter-VLAN Routing with One Router Interface per VLAN

The simplest design connects **one router interface to each VLAN** (one access port per VLAN on the switch). Each router interface's IP is the **default gateway** for its VLAN's subnet:

```text
R1(config)# interface g0/0
R1(config-if)# ip address 10.0.0.62 255.255.255.192      ! VLAN 10 gateway
R1(config-if)# no shutdown
```

- Traffic between VLANs goes **host → switch → router → switch → host**, even when both hosts are on the same switch.
- A broadcast (e.g. a ping to VLAN 10's broadcast address `10.0.0.63`) reaches **only devices in that VLAN**, including the router's VLAN 10 interface.
- This uses one physical link per VLAN, so it doesn't scale. Day 17 covers trunks and router-on-a-stick.


## Default VLANs

The Cisco Catalyst switches used in this course contain these VLANs by default:

```text
VLAN 1
VLAN 1002
VLAN 1003
VLAN 1004
VLAN 1005
```

VLANs 1002–1005 are legacy FDDI/Token Ring VLANs.

These default VLANs cannot be deleted.

Switch interfaces belong to VLAN 1 by default.


## Access and Trunk Ports

An access port is a switchport which belongs to a single VLAN, and usually connects to end hosts like PCs.

Switchports which carry multiple VLANs are called ‘trunk ports’.

| Port type | Purpose |
| --- | --- |
| Access | Carries traffic for one VLAN, typically to an end host |
| Trunk | Carries traffic for multiple VLANs |


## Configuring Access Ports

Configure an interface as an access port and assign it to a VLAN. Syntax: `SW1(config-if)# switchport access vlan VLAN-ID`. The examples use VLAN 10.

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
```

`switchport mode access` explicitly configures the interface as an access port.

`switchport access vlan 10` assigns the access port to VLAN 10. In the lesson's VLAN-editable switch mode, assigning a nonexistent VLAN automatically creates it; VTP client restrictions are covered on Day 19.

Multiple interfaces can be configured together with `interface range`:

```text
SW1(config)# interface range g0/1 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
```


## Creating and Naming VLANs

A VLAN can also be created directly from global configuration mode:

```text
SW1(config)# vlan 10
SW1(config-vlan)# name ENGINEERING
```

The `vlan 10` command creates VLAN 10 (or selects it if present) and enters VLAN configuration mode. Syntax: `SW1(config)# vlan VLAN-ID`, then `SW1(config-vlan)# name VLAN-NAME`; the example uses `10` and `ENGINEERING`. The `name` command assigns a descriptive name.

Use `show vlan brief` to display VLANs and their assigned access ports:

```text
SW1# show vlan brief
```

Trunk ports are not listed as access-port members in this output.
