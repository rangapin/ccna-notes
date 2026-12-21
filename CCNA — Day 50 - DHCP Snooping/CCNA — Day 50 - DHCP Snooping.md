# DHCP Snooping

**DHCP snooping** is a Layer 2 security feature that inspects DHCP messages on a switch to protect against rogue DHCP servers and invalid client messages.

| Threat | Effect |
| --- | --- |
| DHCP starvation | Exhausts a server's address pool |
| DHCP poisoning | Rogue server supplies false gateway/DNS settings, potentially enabling MITM |

DHCP snooping blocks unauthorized server replies; rate limiting helps mitigate DHCP flooding.

## 1. Trusted vs untrusted ports

| Port type | Behavior |
| --- | --- |
| Trusted | Accepts DHCP messages without normal snooping validation |
| Untrusted (default) | Blocks server messages, validates client messages |

Trust ports leading **toward the legitimate DHCP server**, not ordinary client ports.

| Client messages | Server messages |
| --- | --- |
| Discover, Request, Release, Decline | Offer, ACK, NAK |

On an untrusted port:

- Offer, ACK and NAK: dropped.
- Discover/Request: normally compare the Ethernet source MAC with DHCP client hardware address.
- Release/Decline: validate IP/interface information against the binding table.

## 2. Configure DHCP snooping

Example topology:

```
PCs — SW1 — SW2 — R1 (DHCP server)
```

All devices are in VLAN 1 for this lab. G0/1 on each switch points toward R1 (adjust interface IDs to the actual links).

```
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 1
SW1(config)# interface g0/1
SW1(config-if)# ip dhcp snooping trust
SW1(config-if)# exit

SW2(config)# ip dhcp snooping
SW2(config)# ip dhcp snooping vlan 1
SW2(config)# interface g0/1
SW2(config-if)# ip dhcp snooping trust
```

Enable globally **and** per VLAN on each switch. For multiple VLANs, e.g. `ip dhcp snooping vlan 10,20`.

SW1's uplink receives server replies from SW2, so it must be trusted. SW2's link toward R1 must also be trusted. The opposite-facing downlink normally remains untrusted.

## 3. Option 82

**DHCP Relay Agent Information Option (Option 82)** carries information about the client's attachment point, such as circuit ID and remote ID.

Cisco switches normally insert Option 82 into inspected DHCP requests. Two common reasons Discover is dropped in a simple lab:

- An upstream switch receives an Option 82-bearing request on an untrusted port.
- The router's DHCP server receives Option 82 from a snooping switch with giaddr 0.0.0.0 and rejects it.

In the course topology, disable insertion on both switches:

```
SW1(config)# no ip dhcp snooping information option
SW2(config)# no ip dhcp snooping information option
```

This does not disable DHCP snooping. Production networks may intentionally use Option 82; configure appropriate trust/relay/server handling rather than disabling it indiscriminately.

## 4. DHCP snooping binding table

When a client successfully obtains a lease through an untrusted port, the switch records the learned binding.

| Field | Example |
| --- | --- |
| MAC address | 0011.2233.4455 |
| IP address | 192.168.1.10 |
| Lease time | Remaining seconds |
| Type | dhcp-snooping |
| VLAN | 1 |
| Interface | Fa0/1 |

`show ip dhcp snooping binding` displays the table. Dynamic ARP Inspection and IP Source Guard can use these bindings.

## 5. Rate limiting

```
SW1(config)# interface range f0/1 - 3
SW1(config-if-range)# ip dhcp snooping limit rate 15
SW1(config-if-range)# exit
SW1(config)# errdisable recovery cause dhcp-rate-limit
```

Rate is DHCP packets per second, not bandwidth. Exceeding it err-disables the port. Configure an appropriate limit for the number of clients; aggregation links carry more traffic than individual host ports.

## 6. DHCP server prerequisites

For the VLAN 1 lab, R1's LAN interface is 192.168.1.1/24.

```
R1(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.9
R1(config)# ip dhcp pool LAB_POOL
R1(dhcp-config)# network 192.168.1.0 255.255.255.0
R1(dhcp-config)# default-router 192.168.1.1
```

With .1–.9 excluded, .10 onward can be leased. The interface must be up and the clients must be in the intended VLAN.

## 7. Troubleshoot DHCP requests

| Command | Check |
| --- | --- |
| `show ip dhcp snooping` | Global/VLAN state, trust and rate limits, Option 82 |
| `show ip dhcp snooping binding` | Valid leases learned on untrusted ports |
| `show ip dhcp snooping statistics` | Dropped messages (where supported) |
| `show interfaces status` | Err-disabled interfaces |
| R1: `show ip dhcp binding` | Server leases |

If DHCP fails after enabling snooping, check VLAN activation, uplink trust at every hop, Option 82 behavior and rate limits. Renew the PC lease and confirm the binding appears. Fix the issue rather than trusting every port.
