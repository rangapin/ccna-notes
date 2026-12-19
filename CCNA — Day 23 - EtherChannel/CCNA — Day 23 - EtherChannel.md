# EtherChannel

**EtherChannel** combines several physical interfaces into one logical interface (Port-channel or Link Aggregation Group, LAG). STP treats the bundle as one link instead of blocking individual redundant links.

## 1. Bandwidth and load balancing

- Four active 1 Gbps links provide 4 Gbps aggregate bandwidth per direction.
- One physical link can fail without bringing down the bundle if other members remain operational.
- A single traffic flow is normally assigned to one member, so it cannot use all four gigabits.
- STP can still block an entire Port-channel if separate logical paths form a loop.

**Oversubscription:** total access-link capacity exceeds uplink capacity. Excessive oversubscription can cause congestion.

A hash of source/destination addresses selects a member. With source-MAC-only balancing, traffic from the same source uses the same member.

| Criteria | IOS methods |
| --- | --- |
| MAC addresses | `src-mac`, `dst-mac`, `src-dst-mac` |
| IP addresses | `src-ip`, `dst-ip`, `src-dst-ip` |

Supported inputs vary by platform, including Layer 4 ports. On the course switch, IP-based hashing falls back to MAC addresses for non-IP traffic.

```
SW1# show etherchannel load-balance
SW1(config)# port-channel load-balance src-dst-ip
```

## 2. Negotiation protocols

| Method | Initiates | Waits | Working pairs |
| --- | --- | --- | --- |
| PAgP (Cisco Port Aggregation Protocol) | desirable | auto | desirable + desirable/auto |
| LACP (Link Aggregation Control Protocol) | active | passive | active + active/passive |
| Static (no negotiation) | on | — | on + on |

LACP is standardized (originally IEEE 802.3ad, now 802.1AX). Course limits: eight active members; LACP can also have eight standby members.

Two waiting ports, different protocols or static + negotiated modes do not form a working bundle.

## 3. Layer 2 EtherChannel

Members must match speed, duplex, switchport mode, access VLAN or trunk native/allowed VLAN settings.

Example: SW1 G0/1–2 and SW2 G0/3–4 use LACP.

```
SW1(config)# interface range g0/1 - 2
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk

SW2(config)# interface range g0/3 - 4
SW2(config-if-range)# channel-group 2 mode passive
SW2(config-if-range)# exit
SW2(config)# interface port-channel 2
SW2(config-if)# switchport mode trunk
```

- `channel-group` creates the logical Port-channel and adds physical members.
- Group numbers are locally significant; they need not match across the link.
- Configure shared trunk/access settings on the Port-channel (propagated to its members).
- Older dual-encapsulation switches may require `switchport trunk encapsulation dot1q` before trunk mode.

For PAgP, use desirable/auto instead. Static bundles use `channel-group 1 mode on` on both ends. Optional `channel-protocol lacp` or `channel-protocol pagp` on members restricts negotiation to that protocol.

## 4. Layer 3 EtherChannel

A routed bundle between multilayer switches functions as one Layer 3 interface. No STP runs across this routed link.

```
SW1(config)# ip routing
SW1(config)# interface range g0/1 - 2
SW1(config-if-range)# no switchport
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# ip address 10.0.0.1 255.255.255.252
SW1(config-if)# no shutdown
```

Use unused interfaces; peer uses 10.0.0.2/30 and active/passive LACP. For a static routed bundle (as in the lab), use `channel-group 1 mode on` on both ends instead.

Convert members to Layer 3 before grouping; assign the IP on the logical interface only. Add routes toward remote LANs on each multilayer switch.

## 5. Verify the bundle

```
SW1# show etherchannel summary
Group  Port-channel  Protocol  Ports
1      Po1(SU)       LACP      Gi0/1(P) Gi0/2(P)
```

| Flag | Meaning |
| --- | --- |
| S / R | Layer 2 / Layer 3 |
| U | In use |
| P | Physical member bundled |
| D | Down |
| s | Suspended |
| I | Stand-alone |

A working Layer 3 bundle displays RU; Layer 2 displays SU. Check P next to **every intended member**, since a bundle may operate with only some members active.

| Command | Check |
| --- | --- |
| `show etherchannel port-channel` | Members, protocol and mode |
| `show interfaces trunk` | Logical trunk and VLAN list |
| `show spanning-tree` | One logical interface instead of member links |
| `show ip interface brief` | Routed Port-channel IP and state |

Shutting down the logical Port-channel disables the bundle and its members.
