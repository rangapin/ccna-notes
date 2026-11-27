# CCNA — Day 29: First Hop Redundancy Protocols

## The Default Gateway Problem

Hosts normally use a single router IP address as their **default gateway**. If that router or its LAN interface fails, hosts can still communicate within the local subnet but lose access to remote networks.

**First Hop Redundancy Protocols (FHRPs)** allow multiple routers to provide one logical default gateway.

```text
                 Virtual IP: 172.16.0.252
                          |
                     Virtual MAC
                          |
                +---------+---------+
                |                   |
              R1                    R2
          Active/Master       Standby/Backup
                |                   |
                +---------+---------+
                          |
                        Hosts
```

<br>
Hosts configure the **virtual IP address** as their default gateway rather than the physical address of either router.

---

## Virtual IP and Virtual MAC

The participating routers exchange multicast **Hello** messages and elect the router that currently forwards traffic for the virtual gateway.

The active router answers ARP requests for the virtual IP using the **virtual MAC address**. Hosts therefore send default-gateway frames to the virtual MAC rather than to one router's physical MAC.

If the active router fails, the standby router takes over the virtual IP and virtual MAC.

---

## Gratuitous ARP During Failover

When a backup router becomes active, switches may still associate the virtual MAC with the old router's switchport.

The new active router sends **gratuitous ARP** replies using the virtual MAC as the source. Gratuitous ARP replies are sent without first receiving an ARP request and are broadcast to `FFFF.FFFF.FFFF`.

```text
Old active router fails
        ↓
Standby becomes active
        ↓
New active sends gratuitous ARP
        ↓
Switches relearn the virtual MAC
        ↓
Traffic moves to the new active router
```

---

## Preemption

FHRPs are **non-preemptive by default**. If the original active router returns after a failure, it does not automatically take back the active role.

**Preemption** allows a router with a better election value to reclaim the active role when it becomes available again.

---

## HSRP, VRRP, and GLBP

| Protocol | Roles | Multicast IPv4 | Virtual MAC format | Cisco proprietary |
| --- | --- | --- | --- | --- |
| **HSRP v1** | Active / Standby | `224.0.0.2` | `0000.0c07.acXX` | Yes |
| **HSRP v2** | Active / Standby | `224.0.0.102` | `0000.0c9f.fXXX` | Yes |
| **VRRP** | Master / Backup | `224.0.0.18` | `0000.5e00.01XX` | No |
| **GLBP** | AVG / AVFs | `224.0.0.102` | `0007.b400.XXYY` | Yes |

`XX` or `XXX` identifies the FHRP group. For GLBP, `XX` is the GLBP group and `YY` identifies the AVF.

---

## HSRP

**HSRP** stands for **Hot Standby Router Protocol**.

HSRP elects one **active** router and one **standby** router. HSRP version 2 adds IPv6 support and supports more groups than version 1.

HSRP v1 and v2 are **not compatible** on the same group; participating routers must use the same version. On a mismatch, **both routers become active** and log duplicate address messages.

The active router is selected by:

1. highest **HSRP priority**
2. highest interface **IP address**

The default HSRP priority is **100**.

Different routers can be active for different VLANs, allowing load balancing across multiple subnets even though each subnet has one active HSRP router.

Best practice: make each VLAN's **HSRP active router also its STP root bridge**, and the HSRP standby router the secondary root. For example, priority 0 on the active and 4096 on the standby. Then the Layer 2 path leads straight to the active gateway.

```text
DSW1(config)# spanning-tree vlan 10,99 priority 0        ! HSRP active for VLANs 10, 99
DSW1(config)# spanning-tree vlan 20,40 priority 4096     ! HSRP standby for VLANs 20, 40
```

---

## Basic HSRP Configuration

HSRP is configured **on the interface** facing the hosts (e.g. `interface g0/0`).

Use HSRP version 2 (applies to all groups, so no group number):

```text
R1(config-if)# standby version 2
```

Configure the virtual IP address:

```text
R1(config-if)# standby GROUP-NUMBER ip VIRTUAL-IP
```

Configure HSRP priority:

```text
R1(config-if)# standby GROUP-NUMBER priority PRIORITY
```

Enable preemption:

```text
R1(config-if)# standby GROUP-NUMBER preempt
```

If you leave out `GROUP-NUMBER`, group **0** is used. Matching the group number to the VLAN number is a common habit.

Example from the lab (R1 active, R2 standby):

```text
R1(config)# interface g0/0
R1(config-if)# standby version 2
R1(config-if)# standby 1 ip 10.0.1.254
R1(config-if)# standby 1 priority 200
R1(config-if)# standby 1 preempt

R2(config)# interface g0/0
R2(config-if)# standby version 2
R2(config-if)# standby 1 ip 10.0.1.254
R2(config-if)# standby 1 priority 50
```

Verify the state (Active/Standby) and the other router's address:

```text
R1# show standby
```

On the hosts:

- Set the default gateway to the **virtual IP** (10.0.1.254).
- `arp -a` shows the VIP mapped to the virtual MAC, e.g. `0000.0c9f.f001` for HSRPv2 group 1.
- `tracert` shows the active router's **physical interface IP** (10.0.1.253) as the first hop, not the VIP. Use it to check which router is active.

---

## VRRP

**VRRP** stands for **Virtual Router Redundancy Protocol**. It is an open standard rather than a Cisco-proprietary protocol.

VRRP uses **master** and **backup** router roles. As with HSRP, different routers can act as master for different VLANs to distribute traffic across several routers.

---

## GLBP

**GLBP** stands for **Gateway Load Balancing Protocol**.

Unlike HSRP and VRRP, GLBP can load balance among multiple routers **within the same subnet**.

One **AVG (Active Virtual Gateway)** is elected. The AVG assigns up to **four AVFs (Active Virtual Forwarders)**. Each AVF acts as the default gateway for a portion of the hosts.

```text
                 One virtual gateway
                        AVG
                         |
          +--------------+--------------+
          |              |              |
        AVF1           AVF2           AVF3 ...
          |              |              |
       some hosts      some hosts      some hosts
```
