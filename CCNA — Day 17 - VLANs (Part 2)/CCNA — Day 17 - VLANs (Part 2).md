# Day 17 — VLANs (Part 2)

## 802.1Q Trunks

A **trunk** carries multiple VLANs over one link. **IEEE 802.1Q** (dot1q) inserts a four-byte tag between the source MAC and Type/Length fields. Cisco ISL is a legacy alternative.

| Field | Size | Meaning |
| --- | ---: | --- |
| Tag Protocol Identifier (TPID) | 16 bits | `0x8100` identifies an 802.1Q tag |
| Priority Code Point (PCP) | 3 bits | Class of Service priority |
| Drop Eligible Indicator (DEI) | 1 bit | Marks frames eligible for congestion-related drops |
| VLAN ID (VID) | 12 bits | Identifies the VLAN |

Normal VLAN IDs are **1–1005**, including the legacy reserved VLANs. Extended IDs are **1006–4094**. VID 0 is used for priority tagging, and 4095 is reserved.

The **native VLAN** carries untagged traffic by default and receives incoming untagged frames. Its default is VLAN 1 on Cisco trunks. Match the native VLAN at both ends.

## Configure a Trunk

```text
SW1(config)# interface g0/0
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 1001
SW1(config-if)# switchport trunk allowed vlan 10,20,30
```

Create the required VLANs locally and apply matching settings to the peer port. On switches that support both ISL and dot1q, first enter `switchport trunk encapsulation dot1q`.

The allowed list defaults to all VLANs. A bare list replaces it. Use `add` or `remove` before a list to edit it. The command also accepts `all`, `none` and `except VLAN_LIST`.

## Router on a Stick

**Router on a stick (ROAS)** routes between VLANs using one physical router link. Configure the switch port as a trunk and give each routed VLAN a router subinterface and a gateway address.

```text
R1(config)# interface g0/0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 192.168.1.62 255.255.255.192
R1(config-subif)# exit
R1(config)# interface g0/0.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 192.168.1.126 255.255.255.192
```

The subinterface number is a label. The `encapsulation dot1q` command sets the actual VLAN ID. Allow VLANs 10 and 20 on the switch-to-router trunk and use the corresponding gateway on each host.

Use `show interfaces trunk` to compare the operational mode, native VLAN, allowed VLANs and forwarding list. Check local VLANs with `show vlan brief` and the router's gateways with `show ip interface brief` and `show ip route`.
