# OSPF (Part 2)

## 1. OSPF cost

OSPF prefers the path with the lowest cumulative cost (sum of outgoing interface costs along the path). It can load balance across equal-cost paths.

**Interface cost = reference bandwidth / interface bandwidth** (integer, minimum 1).

| Interface | Default reference 100 Mbps | Reference 10,000 Mbps |
| --- | ---: | ---: |
| Ethernet (10 Mbps) | 10 | 1000 |
| FastEthernet (100 Mbps) | 1 | 100 |
| GigabitEthernet (1000 Mbps) | 1 | 10 |
| 10 GigabitEthernet | 1 | 1 |

Loopback cost defaults to 1. The default reference makes all interfaces at 100 Mbps or faster cost 1, so it cannot distinguish their speeds.

```
R1(config)# router ospf 1
R1(config-router)# auto-cost reference-bandwidth 10000
```

Reference bandwidth is in **Mbps**. Configure it consistently on every OSPF router; 10000 makes a FastEthernet link cost 100 (as required in the lab).

### Change an individual interface's cost

| Command (interface mode) | Effect |
| --- | --- |
| `ip ospf cost 50` | Directly sets OSPF cost |
| `bandwidth 100000` | Changes logical bandwidth (kbps), not physical speed |
| `speed 100` | Sets physical speed (Mbps) on supported Ethernet ports |

Use explicit cost to influence OSPF without changing the bandwidth used by other features.

## 2. Discover neighbors

Hello packets discover neighbors and maintain their relationship.

- Ethernet defaults: Hello 10 seconds, Dead 40 seconds.
- All OSPF Routers multicast: 224.0.0.5.
- If the Dead timer expires without a Hello, the neighbor is declared down.

A **neighbor** has exchanged Hellos. An **adjacency** is a relationship that synchronizes LSDBs; not all neighbors become fully adjacent on a broadcast network.

## 3. Neighbor states

| State | What happens |
| --- | --- |
| Down | No Hello received |
| Init | Hello received; own RID not listed |
| 2-Way | Own RID appears in neighbor's Hello; two-way communication established |
| ExStart | Higher RID becomes master for database exchange; initial sequence negotiated |
| Exchange | DBD packets describe LSAs |
| Loading | Request missing/outdated LSAs; receive updates |
| Full | LSDBs synchronized for the adjacency |

DR/BDR elections occur at 2-Way on broadcast networks (Day 28). 2-Way is normal between DROthers.

### OSPF message types

| Type | Name | Purpose |
| ---: | --- | --- |
| 1 | Hello | Discover/maintain neighbors |
| 2 | DBD (Database Description) | Summarize LSDB contents |
| 3 | LSR (Link-State Request) | Request specific LSAs |
| 4 | LSU (Link-State Update) | Carry LSAs |
| 5 | LSAck (Link-State Acknowledgment) | Confirm received LSAs |

An LSA is the information itself; an LSU is the OSPF packet carrying one or more LSAs.

## 4. Interface-level OSPF configuration

Instead of using `network` under the routing process, enable OSPF directly on each intended interface.

```
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# auto-cost reference-bandwidth 10000
R1(config-router)# passive-interface default
R1(config-router)# no passive-interface g0/1
R1(config-router)# exit
R1(config)# interface g0/1
R1(config-if)# ip ospf 1 area 0
R1(config-if)# exit
R1(config)# interface g0/0
R1(config-if)# ip ospf 1 area 0
R1(config-if)# exit
R1(config)# interface loopback0
R1(config-if)# ip ospf 1 area 0
```

G0/1 is the transit link, G0/0 faces hosts. All interfaces are passive by default in this configuration; only transit interfaces are made non-passive. Interface IP addresses and the loopback IP must already be configured.

This configuration advertises the LAN and loopback without sending unnecessary Hellos. Enable other router-facing interfaces similarly.

## 5. Verify cost and adjacency

| Command | Check |
| --- | --- |
| `show ip ospf interface g0/1` | Cost, timers, area, network type |
| `show ip ospf interface brief` | All enabled interfaces and costs |
| `show ip ospf neighbor` | State, neighbor RID and local interface |
| `show ip route ospf` | Installed routes and cumulative costs |
| `show ip ospf` | Process ID, router ID, reference bandwidth |
| `show ip protocols` | Passive interfaces and routing settings |

If two unequal-speed paths have the same cost, check the reference bandwidth before changing physical speed.
