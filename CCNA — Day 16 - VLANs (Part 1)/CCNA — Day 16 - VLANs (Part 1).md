# CCNA — Day 16: VLANs (Part 1)

## LANs and Broadcast Domains

A **LAN** is a single **broadcast domain**, including all devices in that broadcast domain.

A **broadcast domain** is the group of devices that will receive a broadcast frame sent by any member of the group. Ethernet broadcast frames use the destination MAC address **FFFF.FFFF.FFFF**.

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

<br>
Large broadcast domains can create two problems:

- **Performance:** unnecessary broadcast traffic consumes network resources.
- **Security:** devices in the same Layer 2 broadcast domain can communicate directly without their traffic passing through a router or firewall where security policies could be applied.

Simply assigning devices to different **Layer 3 subnets** does not separate the **Layer 2 broadcast domain** if they remain connected through the same Layer 2 network.

---

## VLANs

A **VLAN** is a **Virtual Local Area Network**. VLANs logically divide a switch into separate Layer 2 broadcast domains.

```text
                 SW1
          ________|________
         |        |        |
      VLAN10   VLAN20   VLAN30
      Eng.       HR      Sales
```

<br>
Hosts in different VLANs are logically separated even when they connect to the same physical switch.

A Layer 2 switch **does not forward traffic directly between VLANs**, including broadcast and unknown unicast traffic. Communication between VLANs requires a device capable of **inter-VLAN routing**, such as a router or multilayer switch.

```text
VLAN10 ----\
            SW1 ---- R1 ---- Inter-VLAN routing
VLAN20 ----/
```

VLANs are configured on switch interfaces. Each access interface is assigned to the VLAN of the connected end host.

---

## Default VLANs

Cisco switches contain these VLANs by default:

```text
VLAN 1
VLAN 1002
VLAN 1003
VLAN 1004
VLAN 1005
```

These default VLANs cannot be deleted.

Switch interfaces belong to **VLAN 1 by default**.

---

## Access and Trunk Ports

An **access port** is a switchport that belongs to a single VLAN and usually connects to an end host such as a PC.

A **trunk port** carries traffic from multiple VLANs.

| Port type | Purpose |
| --- | --- |
| **Access** | Carries traffic for one VLAN, typically to an end host |
| **Trunk** | Carries traffic for multiple VLANs |

---

## Configuring Access Ports

Configure an interface as an access port and assign it to a VLAN:

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
```

`switchport mode access` explicitly configures the interface as an access port.

`switchport access vlan 10` assigns the access port to **VLAN 10**. If the VLAN does not already exist, the switch can automatically create it when the interface is assigned.

Multiple interfaces can be configured together with `interface range`:

```text
SW1(config)# interface range g0/1 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
```

---

## Creating and Naming VLANs

A VLAN can also be created directly from global configuration mode:

```text
SW1(config)# vlan 10
SW1(config-vlan)# name ENGINEERING
```

The `vlan 10` command creates VLAN 10 and enters VLAN configuration mode. The `name` command assigns a descriptive name.

Use `show vlan brief` to display VLANs and their assigned **access ports**:

```text
SW1# show vlan brief
```

Trunk ports are not listed as access-port members in this output.
