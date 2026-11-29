# Day 29 — First Hop Redundancy Protocols

## Virtual Default Gateway

A **first hop redundancy protocol (FHRP)** gives hosts a shared default-gateway **virtual IP** and **virtual MAC**. Each physical router keeps its own interface address. Hosts keep using the virtual gateway when an eligible backup takes over. A gratuitous ARP can help switches relearn where to send frames for the virtual MAC.

**Preemption** lets a higher-priority router take the forwarding role when it becomes available. HSRP requires explicit preemption. VRRP normally preempts by default.

| Protocol | Roles | IPv4 multicast | Example virtual MAC |
| --- | --- | --- | --- |
| HSRPv1 | Active / Standby | `224.0.0.2` | Group 1: `0000.0c07.ac01` |
| HSRPv2 | Active / Standby | `224.0.0.102` | Group 1: `0000.0c9f.f001` |
| VRRP | Master / Backup | `224.0.0.18` | Group 200: `0000.5e00.01c8` |
| GLBP | Active Virtual Gateway (AVG) and Active Virtual Forwarders (AVFs) | `224.0.0.102` | Group 1, AVF 1: `0007.b400.0101` |

HSRP and GLBP are Cisco protocols. VRRP is an open standard. GLBP can spread hosts across up to **four AVFs** by giving hosts different virtual MACs for the shared IP through ARP.

HSRP group IDs run **0–255** in v1 and **0–4095** in v2. Priority defaults to **100**. Highest priority wins, with higher interface IP breaking an election tie.

## Example — HSRPv2 Gateway

Use R1 at `10.0.1.253/24` and R2 at `10.0.1.252/24` on the same LAN. Hosts use `10.0.1.254` as their gateway. Both routers need working routes beyond the LAN.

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

R1 is active and R2 takes over if R1 fails. Preemption lets R1 reclaim active status after it returns. Check `show standby brief` for roles and `show standby` for virtual IP, timers and peers. Verify gateway reachability from a host before and after failover. If both routers become active, check shared Layer 2 connectivity and matching version, group and virtual IP.
