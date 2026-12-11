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

A broadcast from Engineering stays in VLAN 10.

A Layer 2 switch doesn’t forward frames directly between VLANs, even when it floods an unknown unicast.

**Inter-VLAN routing** requires a router or multilayer switch.

## Default VLANs

Cisco switches have five default VLANs that cannot be deleted: **1, 1002, 1003, 1004 and 1005**.

The default access VLAN is **VLAN 1**.

## Access vs trunk ports

| Port type | Traffic carried |
| --- | --- |
| Access | One data VLAN, usually for an end host |
| Trunk | Multiple VLANs on one link |

## Configuring Access Ports

Configure an interface as an access port and assign it to a VLAN:

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
```

`switchport mode access` explicitly configures the interface as an access port.

`switchport access vlan 10` assigns the access port to **VLAN 10**.

If the VLAN does not already exist, the switch can automatically create it when the interface is assigned.

Multiple interfaces can be configured together with `interface range`:

```text
SW1(config)# interface range g0/1 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
```

## Create and name a VLAN

```text
SW1(config)# vlan 10
SW1(config-vlan)# name ENGINEERING
```

`vlan 10` creates or selects VLAN 10 and enters VLAN configuration mode.

`name ENGINEERING` gives it a descriptive name.

**Creating a VLAN and assigning ports to it are separate operations.**

## Verify access port membership

```text
SW1# show vlan brief
```

Check that VLAN 10 is named ENGINEERING and lists the intended access ports.

Trunks aren’t listed as access-port members in this output.
