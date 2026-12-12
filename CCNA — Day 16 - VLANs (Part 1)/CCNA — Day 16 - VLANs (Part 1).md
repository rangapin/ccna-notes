# CCNA — Day 16: VLANs (Part 1)

## LANs and broadcast domains

A **broadcast domain** is the set of devices that can receive the same Layer 2 broadcast.

In this example, one LAN forms one broadcast domain.

```text
PC1 ──┐
PC2 ──SW1 ── R1
PC3 ──┘
```

PC1 sends a broadcast to `FFFF.FFFF.FFFF`.

SW1 floods it to the other ports in the same broadcast domain.

| Problem | Why it matters |
| --- | --- |
| Performance | Unnecessary broadcasts consume network resources. |
| Security | Hosts can communicate directly at Layer 2 without crossing a router or firewall. |

**Different IP subnets alone do not create separate Layer 2 broadcast domains.**

## How VLANs separate traffic

A **VLAN (Virtual Local Area Network)** creates a separate Layer 2 broadcast domain on a switch.

```text
                  SW1
          ┌────────┼────────┐
       VLAN 10  VLAN 20  VLAN 30
      Engineering  HR      Sales
```

When an Engineering PC sends an ARP Request, SW1 floods it within VLAN 10. HR and Sales never receive it, even on the same switch. The same boundary applies to unknown unicasts.

To reach HR’s subnet, the PC sends a frame to its **default gateway** in VLAN 10. A router or multilayer switch routes the packet into VLAN 20.

## Default VLANs

Cisco switches have five default VLANs that cannot be deleted: **1, 1002, 1003, 1004 and 1005**.

The default access VLAN is **VLAN 1**.

## Access vs trunk ports

| Port type | Traffic carried |
| --- | --- |
| Access | One data VLAN, usually for an end host |
| Trunk | Multiple VLANs on one link |

> **Memory aid:** **Access assigns, trunk carries, routing crosses.** An access port assigns untagged traffic to a VLAN. A trunk carries multiple VLANs. Routing moves packets between them.

## Configure Engineering access ports

Create the VLAN, then assign the ports. Naming a VLAN alone doesn’t move any devices into it.

```text
SW1# configure terminal
SW1(config)# vlan 10
SW1(config-vlan)# name ENGINEERING
SW1(config-vlan)# exit
SW1(config)# interface range g0/1 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# end
SW1# show vlan brief
```

For one port, use `interface g0/1` instead of the range. On switches that support automatic VLAN creation, assigning a missing VLAN can create it.

## Read the result

```text
VLAN Name                             Status    Ports
10   ENGINEERING                      active    Gi0/1, Gi0/2, Gi0/3
```

`active` describes the VLAN. The **Ports** column confirms access membership. If Gi0/3 still appears under VLAN 1, check its assignment. Trunks don’t appear as access ports here.
