# OSPF (Part 3)

## 1. Loopback interfaces

A loopback is a logical interface, not dependent on a physical link. Commonly used as a stable router ID and reachable management/testing address.

```
R1(config)# interface loopback0
R1(config-if)# ip address 1.1.1.1 255.255.255.255
```

OSPF advertises a loopback as a /32 by default, even if configured with a larger mask. It still needs to be enabled in OSPF.

## 2. OSPF network types

| Type | Default on | Discovery | DR/BDR | Hello/Dead |
| --- | --- | --- | --- | --- |
| Broadcast | Ethernet, FDDI | Automatic | Yes | 10/40 s |
| Point-to-point | PPP, HDLC | Automatic | No | 10/40 s |
| Non-broadcast (NBMA) | Frame Relay, X.25 | Manual | Yes | 30/120 s |

Network type determines OSPF neighbor behavior, not the physical topology itself. Ethernet can be explicitly configured as point-to-point when only two routers share the link.

## 3. DR and BDR elections

On broadcast multiaccess networks, OSPF reduces unnecessary full adjacencies using:

- **DR (Designated Router):** coordinates LSA flooding on the segment.
- **BDR (Backup Designated Router):** takes over if DR fails.
- **DROther:** all remaining routers.

| Neighbor pair | Stable state |
| --- | --- |
| DR ↔ BDR | Full |
| DROther ↔ DR/BDR | Full |
| DROther ↔ DROther | 2-Way |

DROthers send updates toward DR/BDR using 224.0.0.6 (AllDRouters); the DR floods toward all routers via 224.0.0.5. DR/BDR roles do not determine the path used by ordinary data packets.

### Election rules

1. Highest OSPF interface priority (default 1; range 0–255).
2. Highest router ID if tied.

Priority 0 makes the router ineligible. Unlike STP, OSPF prefers the **highest** priority/RID.

```
R1(config)# interface g0/0
R1(config-if)# ip ospf priority 100
```

**Non-preemptive:** changing priority or adding a better router does not automatically replace an existing DR or BDR. If the DR fails, the BDR becomes DR and another BDR is elected.

To trigger a new election, adjacencies must be re-established (disruptive; only do so intentionally in a lab).

## 4. Point-to-point and serial links

On point-to-point links, both routers become fully adjacent without DR/BDR elections.

```
R1(config)# interface g0/1
R1(config-if)# ip ospf network point-to-point
```

Configure the same type at the peer. On serial links, default Cisco encapsulation is HDLC. PPP (Point-to-Point Protocol) is also supported.

| Serial side | Purpose |
| --- | --- |
| DCE (Data Communications Equipment) | Supplies clocking |
| DTE (Data Terminal Equipment) | Receives clocking |

```
R1# show controllers serial 0/0/0
R1(config)# interface s0/0/0
R1(config-if)# ip address 10.0.12.1 255.255.255.252
R1(config-if)# clock rate 128000
R1(config-if)# encapsulation ppp
R1(config-if)# no shutdown
R1(config-if)# ip ospf 1 area 0
```

Configure clock rate (bits/s) only on DCE. Peer uses .2/30 and matching encapsulation. If retaining HDLC, omit `encapsulation ppp`. PPP/HDLC mismatches prevent normal link operation.

## 5. Neighbor and adjacency troubleshooting

| Requirement | Check |
| --- | --- |
| Same area | `show ip ospf interface` |
| Same subnet (broadcast) | Interface IP/mask |
| Unique router IDs | `show ip ospf neighbor`, `show ip ospf` |
| OSPF enabled and not shut down | Process/interface config |
| Non-passive transit interfaces | `show ip protocols` |
| Matching Hello/Dead timers | OSPF interface details |
| Matching authentication | Interface/area authentication settings |
| Compatible network types | OSPF interface details |
| Matching MTU | `show interfaces` |

An MTU mismatch can cause neighbors to stall in ExStart/Exchange. Mismatched network types may allow neighbors to form but prevent correct route learning.

### Correct interface settings

```
R1(config)# interface g0/0
R1(config-if)# ip ospf hello-interval 10
R1(config-if)# ip ospf dead-interval 40
R1(config-if)# ip ospf network broadcast
```

Set matching timers and network type on the peer. If simple authentication is configured, match it on both ends:

```
R1(config-if)# ip ospf authentication
R1(config-if)# ip ospf authentication-key LABKEY
```

This is legacy clear-text OSPF authentication for recognition, not a production security recommendation. Process-level `shutdown` disables OSPF where supported; `no shutdown` re-enables it.

If internal OSPF works but external ping fails, check the ASBR's default route, `default-information originate`, and return routes.

## 6. LSA types

| Type | Name | Origin |
| ---: | --- | --- |
| 1 | Router LSA | Every OSPF router; describes its links within the area |
| 2 | Network LSA | DR of a multiaccess network; lists attached routers |
| 3 | Summary LSA | ABR; advertises inter-area networks |
| 5 | AS-External LSA | ASBR; advertises external destinations |

Use `show ip ospf database` to inspect LSAs and `show ip route ospf` to check learned routes. A 2-Way/DROther neighbor is not necessarily a fault.
