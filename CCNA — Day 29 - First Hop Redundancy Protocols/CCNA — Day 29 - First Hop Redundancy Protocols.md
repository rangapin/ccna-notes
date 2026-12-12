# CCNA — Day 29: First Hop Redundancy Protocols

## The Default Gateway Problem

Hosts normally use a single router IP address as their **default gateway**.

If that router or its LAN interface fails, hosts can still communicate within the local subnet but lose access to remote networks.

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

Hosts configure the **virtual IP address** as their default gateway rather than the physical address of either router.

## Virtual IP and Virtual MAC

In the active/standby example, the routers exchange multicast **Hello** messages and elect a forwarder.

| What the host needs | Address it uses |
| --- | --- |
| Default gateway | Virtual IP |
| Destination MAC for a frame sent to the gateway | Virtual MAC returned by the active router’s ARP reply |

If the active router fails, the standby takes over **both virtual addresses**.

The host keeps the same default gateway.

## Gratuitous ARP During Failover

When a backup router becomes active, switches may still associate the virtual MAC with the old router's switchport.

The new active router broadcasts a **gratuitous ARP** reply without receiving a request first.

It uses the **virtual MAC** as the source and `FFFF.FFFF.FFFF` as the destination.

Switches learn the new port from the source MAC.

**What actually moves?** The host keeps the same virtual IP → virtual MAC mapping. The switch changes its virtual MAC → physical port entry from R1’s port to R2’s.

## Preemption

**Failover** happens when the active router fails and the standby takes over.

**Preemption** allows a better candidate to reclaim the active role when it returns.

HSRP has preemption disabled by default.

## HSRP, VRRP, and GLBP

| Protocol | Roles | Multicast IPv4 | Virtual MAC format | Cisco proprietary |
| --- | --- | --- | --- | --- |
| **HSRP v1** | Active / Standby | `224.0.0.2` | `0000.0c07.acXX` | Yes |
| **HSRP v2** | Active / Standby | `224.0.0.102` | `0000.0c9f.fXXX` | Yes |
| **VRRP** | Master / Backup | `224.0.0.18` | `0000.5e00.01XX` | No |
| **GLBP** | AVG / AVFs | `224.0.0.102` | `0007.b400.XXYY` | Yes |

> **Memory aid:** For `224.0.0.x`, HSRP goes from **2** in v1 to **102** in v2. GLBP shares **102**. VRRP stands alone at **18**.

`XX` or `XXX` identifies the FHRP group.

For GLBP, `XX` is the GLBP group and `YY` identifies the AVF.

## HSRP

**HSRP** stands for **Hot Standby Router Protocol**.

HSRP elects one **active** router and one **standby** router.

HSRP version 2 adds IPv6 support and supports more groups than version 1.

HSRP v1 and v2 are **not compatible** on the same group; participating routers must use the same version.

The active router is selected by:

1. highest **HSRP priority**
2. highest interface **IP address**

The default HSRP priority is **100**.

Different routers can be active for different VLANs, allowing load balancing across multiple subnets even though each subnet has one active HSRP router.

## Basic HSRP Configuration

On the two LAN interfaces, use the same HSRP version, group and virtual IP. Both physical interfaces already have unique IPs in the same subnet.

```text
R1(config-if)# standby version 2
R1(config-if)# standby 10 ip 172.16.0.252
R1(config-if)# standby 10 priority 110
R1(config-if)# standby 10 preempt

R2(config-if)# standby version 2
R2(config-if)# standby 10 ip 172.16.0.252
```

Check `show standby brief` on both routers.

| Event | Active | Reason |
| --- | --- | --- |
| Both online | R1 | Priority 110 beats R2’s default 100 |
| R1 fails | R2 | Standby takes over automatically |
| R1 returns | R1 | Higher priority **and** preemption enabled on R1 |

Without `preempt` on R1, a healthy R2 would remain active after R1 returned.

## VRRP

**VRRP** stands for **Virtual Router Redundancy Protocol**.

It is an open standard rather than a Cisco-proprietary protocol.

VRRP uses **master** and **backup** router roles.

As with HSRP, different routers can act as master for different VLANs to distribute traffic across several routers.

## GLBP

**GLBP** stands for **Gateway Load Balancing Protocol**.

Unlike HSRP and VRRP, GLBP can load balance among multiple routers **within the same subnet**.

One **AVG (Active Virtual Gateway)** is elected.

The AVG assigns up to **four AVFs (Active Virtual Forwarders)**.

Each AVF acts as the default gateway for a portion of the hosts.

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
