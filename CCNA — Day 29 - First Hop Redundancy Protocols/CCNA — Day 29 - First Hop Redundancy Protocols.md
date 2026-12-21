# First Hop Redundancy Protocols (FHRPs)

An **FHRP** provides a redundant default gateway. If a router fails, another router takes over without changing the hosts' gateway configuration.

## 1. Virtual gateway

Two routers on the same subnet share a **virtual IP address (VIP)** and a virtual MAC address.

| Device | Address |
| --- | --- |
| R1 | 192.168.1.1/24 |
| R2 | 192.168.1.2/24 |
| Virtual gateway | 192.168.1.254 |
| PCs' default gateway | 192.168.1.254 |

Hosts ARP for the VIP. The active router responds with the virtual MAC, then routes packets.

When the active router fails, the backup takes over the virtual IP/MAC. Gratuitous ARP (unsolicited broadcast ARP) helps update neighboring devices' ARP/MAC information.

<!-- Diagram suggestion: two gateway routers sharing one virtual IP, with hosts below. -->

## 2. Compare FHRPs

| Protocol | Full name | Standard | Roles |
| --- | --- | --- | --- |
| HSRP | Hot Standby Router Protocol | Cisco | Active, Standby |
| VRRP | Virtual Router Redundancy Protocol | Industry standard | Master, Backup |
| GLBP | Gateway Load Balancing Protocol | Cisco | AVG, AVF |

| Protocol | IPv4 multicast | Virtual MAC format |
| --- | --- | --- |
| HSRPv1 | 224.0.0.2 | 0000.0C07.ACXX |
| HSRPv2 | 224.0.0.102 | 0000.0C9F.FXXX |
| VRRP | 224.0.0.18 | 0000.5E00.01XX |
| GLBP | 224.0.0.102 | 0007.B400.XXYY |

XX/XXX = group number in hexadecimal; for GLBP YY = forwarder number.

HSRPv1 supports groups 0–255; v2 supports 0–4095 and IPv6. Use the same version on both routers.

### Load balancing

HSRP and VRRP use one active forwarding router per group. Multiple groups can distribute traffic across routers using different VIPs.

GLBP provides load balancing within a group: one Active Virtual Gateway (AVG) assigns up to four Active Virtual Forwarders (AVFs) and responds to ARP requests with different virtual MAC addresses.

## 3. HSRP election and preemption

1. Highest priority wins (default 100).
2. Highest interface IP address breaks a tie.

HSRP sends periodic Hellos (default 3 seconds, hold timer 10 seconds). If the active router stops sending Hellos, the standby takes over.

**Preemption:** allows a higher-priority router to reclaim the active role after recovery.

- HSRP: disabled by default.
- VRRP: normally enabled by default (unlike HSRP).

## 4. Configure HSRPv2

Example group 1, R1 preferred, R2 backup. Both interfaces are on the same LAN; upstream routes already exist.

```
R1(config)# interface g0/0
R1(config-if)# standby version 2
R1(config-if)# standby 1 ip 192.168.1.254
R1(config-if)# standby 1 priority 110
R1(config-if)# standby 1 preempt

R2(config)# interface g0/0
R2(config-if)# standby version 2
R2(config-if)# standby 1 ip 192.168.1.254
R2(config-if)# standby 1 priority 90
R2(config-if)# standby 1 preempt
```

The real interface IPs (.1 and .2) must already be assigned and enabled. PCs use .254 as the default gateway. Group number and VIP must match on both routers.

## 5. Verify failover

| Command | Check |
| --- | --- |
| `show standby brief` | State, priority, preempt, active/standby IPs, VIP |
| `show standby` | Group details, timers and virtual MAC |
| PC: `arp -a` | VIP mapped to virtual MAC |

Ping a remote network from a PC, shut down the active router's LAN interface, and confirm R2 becomes active and connectivity resumes. Bring R1 back; with higher priority and preemption, it should reclaim active status.

HSRP protects the first hop, not every upstream route. A gateway with a failed uplink may still be active unless tracking is configured.
