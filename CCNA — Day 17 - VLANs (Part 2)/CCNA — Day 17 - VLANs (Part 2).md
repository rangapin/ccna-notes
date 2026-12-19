# VLANs (Part 2)

An access link carries traffic for one data VLAN. A **trunk** carries traffic for multiple VLANs over one physical link.

## 1. IEEE 802.1Q tagging

**802.1Q (dot1q)** identifies a frame's VLAN using a 4-byte tag inserted after the source MAC address.

| Field | Size | Purpose |
| --- | ---: | --- |
| TPID (Tag Protocol Identifier) | 16 bits | Identifies an 802.1Q-tagged frame (0x8100) |
| PCP (Priority Code Point) | 3 bits | Layer 2 priority / class of service |
| DEI (Drop Eligible Indicator) | 1 bit | Indicates preference for dropping traffic during congestion |
| VID (VLAN Identifier) | 12 bits | Identifies the VLAN |

| VLAN ID | Range |
| --- | --- |
| 0, 4095 | Reserved |
| 1–1005 | Normal (1002–1005 legacy reserved) |
| 1006–4094 | Extended |

**ISL (Inter-Switch Link)** is an older Cisco-proprietary trunking protocol. 802.1Q is the industry standard.

## 2. Native VLAN

The **native VLAN** is the VLAN that normally travels untagged on an 802.1Q trunk.

- Outgoing native VLAN frames: untagged.
- Incoming untagged frames: assigned to the native VLAN.
- Default: VLAN 1.

**Both ends must use the same native VLAN.** A mismatch can place traffic into the wrong VLAN and generate CDP warnings. Use an otherwise unused VLAN for the native VLAN.

## 3. Configure a trunk between two switches

Both switches must have the necessary VLANs created, including the native VLAN. Example: VLANs 10, 20 and 30 for users; VLAN 99 for native.

```
SW1(config)# vlan 99
SW1(config-vlan)# name Native
SW1(config-vlan)# exit
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 99
SW1(config-if)# switchport trunk allowed vlan 10,20,30,99

SW2(config)# vlan 99
SW2(config-vlan)# name Native
SW2(config-vlan)# exit
SW2(config)# interface g0/2
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk native vlan 99
SW2(config-if)# switchport trunk allowed vlan 10,20,30,99
```

- Create VLANs 10, 20 and 30 on both switches as well.
- Native VLAN 99 is allowed here; exclude it on both ends if intentionally unused for data.
- Older switches supporting ISL may require `switchport trunk encapsulation dot1q` before forcing trunk mode. 802.1Q-only switches do not have this command.

### Modify the allowed VLAN list

| Command | Effect |
| --- | --- |
| `switchport trunk allowed vlan 10,20` | Replaces the list |
| `switchport trunk allowed vlan add 30` | Adds VLAN 30, preserving existing entries |
| `switchport trunk allowed vlan remove 20` | Removes VLAN 20 |
| `switchport trunk allowed vlan except 99` | Allows every VLAN except 99 |
| `switchport trunk allowed vlan all` | Allows all VLANs (default) |
| `switchport trunk allowed vlan none` | Allows no VLANs |

`show interfaces trunk` displays the trunk's native VLAN and three VLAN lists:
- **Allowed:** permitted by configuration.
- **Allowed and active:** also exist locally and are active.
- **Forwarding and not pruned:** can actually forward data across the trunk.

## 4. Router-on-a-stick (ROAS)

ROAS uses one physical router interface divided into logical **subinterfaces**, each associated with a VLAN and acting as its default gateway.

<!-- Diagram suggestion: one router trunk connected to a switch, with two VLANs and their subinterfaces. -->

Configure the switch interface facing the router as a trunk. The router does not negotiate a switch trunk using DTP.

```
SW2(config)# interface g0/1
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk allowed vlan 10,20,30
```

On R1:

```
R1(config)# interface g0/0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 10.0.0.62 255.255.255.192
R1(config-subif)# exit
R1(config)# interface g0/0.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 10.0.0.126 255.255.255.192
R1(config-subif)# exit
R1(config)# interface g0/0.30
R1(config-subif)# encapsulation dot1q 30
R1(config-subif)# ip address 10.0.0.190 255.255.255.192
```

- `g0/0.10`: the subinterface number is local; matching the VLAN ID is a convention.
- `encapsulation dot1q 10`: assigns VLAN 10.
- `ip address`: the gateway for that VLAN.
- Parent interface: must be enabled; no IP needed here.

R1 receives a frame tagged VLAN 10, routes the packet, then sends it back over the same physical link tagged with the destination VLAN.

## 5. Verify the configuration

| Device | Command | Check |
| --- | --- | --- |
| Switch | `show vlan brief` | VLANs and access ports |
| Switch | `show interfaces trunk` | Trunk mode, allowed/native VLANs |
| Switch | `show interfaces g0/1 switchport` | Administrative and operational mode |
| Router | `show ip interface brief` | Parent and subinterfaces up/up |
| Router | `show ip route` | Connected routes for each VLAN |

Hosts on different switches in the same VLAN should communicate without routing. Hosts in different VLANs should communicate through R1 when ROAS is configured correctly.
