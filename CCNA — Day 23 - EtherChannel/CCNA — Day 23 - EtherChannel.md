# Day 23 — EtherChannel

## Link Aggregation

**EtherChannel** bundles multiple physical links into one logical **port-channel**. STP treats a Layer 2 bundle as one link. A Layer 3 bundle acts as one routed interface. Traffic can continue over the remaining members after an individual link fails.

A hash based on addresses or other supported fields selects a member for a flow. Four 1-Gbps links provide up to **4 Gbps aggregate** in each direction. One flow normally stays on one member. View the hash policy with `show etherchannel load-balance`; configure it with `port-channel load-balance METHOD` when supported.

## Negotiation Modes

| Method | Working pairs | Overview |
| --- | --- | --- |
| LACP | active/active, active/passive | IEEE standard. Passive/passive does not initiate. |
| PAgP | desirable/desirable, desirable/auto | Cisco proprietary. Auto/auto does not initiate. |
| Static | on/on | Both sides bundle without negotiation. |

A common Catalyst LACP limit is **eight active members plus eight standby**. Check platform limits. The channel-group number identifies the local bundle and can differ between peers.

## Layer 2 Example — LACP Trunk

Set the physical members to compatible speed, duplex and switchport settings. Apply trunk settings to the logical interface and match the native and allowed VLANs at both ends. Create VLANs 10 and 20 where needed.

```text
SW1(config)# interface range g0/0 - 3
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,20
```

Apply matching commands to the peer. The peer can use `active` or `passive`. On dual-encapsulation switches, select `switchport trunk encapsulation dot1q` before enabling trunk mode.

## Layer 3 Template

```text
SW1(config)# ip routing
SW1(config)# interface range MEMBER_INTERFACE_RANGE
SW1(config-if-range)# no switchport
SW1(config-if-range)# channel-group GROUP_NUMBER mode active
SW1(config-if-range)# exit
SW1(config)# interface port-channel GROUP_NUMBER
SW1(config-if)# no switchport
SW1(config-if)# ip address LOCAL_IP SUBNET_MASK
SW1(config-if)# no shutdown
```

Place the IP address on the port-channel. Configure the peer with another address in the same subnet.

## Verify the Bundle

Use `show etherchannel summary` for status, `show etherchannel port-channel` for protocol and member details, and `show interfaces trunk` for a Layer 2 trunk.

| Flags | Meaning |
| --- | --- |
| `SU` / `RU` | Switched / routed port-channel in use |
| `D` | Down |
| `P` | Physical member bundled |
| `s` | Suspended |
| `I` | Stand-alone member |

For unbundled ports, check the physical link, negotiation modes and matching member settings. For a routed bundle, also check addressing with `show ip interface brief`.
