# CCNA — Day 17: VLANs (Part 2)

## Trunk Ports

Using a separate physical link for every VLAN quickly wastes switch and router interfaces. A trunk port carries traffic from multiple VLANs over a single physical interface.

```text
       VLAN10
       VLAN20
       VLAN30

SW1 ================= SW2
        trunk link
```

Frames sent over a trunk are normally tagged so the receiving device knows which VLAN they belong to.

- Trunk ports are also called tagged ports.
- Access ports are also called untagged ports.


## VLAN Trunking Protocols

Two trunk encapsulation methods are introduced:

| Protocol | Type | Status |
| --- | --- | --- |
| ISL — Inter-Switch Link | Cisco proprietary | Legacy |
| IEEE 802.1Q — dot1q | Industry standard | Modern standard |

IEEE means Institute of Electrical and Electronics Engineers. Modern Cisco equipment typically uses 802.1Q; older devices may lack extended-VLAN support.


## 802.1Q Tag

An 802.1Q tag is inserted into an Ethernet frame after the Source MAC Address field and before the Type/Length field.

```text
Normal Ethernet header

Destination | Source | Type/Length

802.1Q-tagged header

Destination | Source | 802.1Q Tag | Type/Length
```

The 802.1Q tag is 4 bytes (32 bits) long: a 16-bit TPID and 16-bit TCI (Tag Control Information). TCI contains PCP, DEI and VID.

| Field | Size | Purpose |
| --- | ---: | --- |
| TPID — Tag Protocol Identifier | 16 bits | Identifies an 802.1Q-tagged frame; value 0x8100 |
| PCP — Priority Code Point | 3 bits | Class of Service (CoS) traffic priority |
| DEI — Drop Eligible Indicator | 1 bit | Marks traffic that may be dropped during congestion |
| VID — VLAN ID | 12 bits | Identifies the VLAN |

A 12-bit VLAN ID provides 4096 values, from 0 to 4095. VLAN IDs 0 and 4095 are reserved, leaving usable VLAN IDs 1–4094.

| VLAN range | IDs |
| --- | --- |
| Normal | 1–1005 |
| Extended | 1006–4094 |


## Native VLAN

802.1Q uses a native VLAN. The default native VLAN on Cisco trunk ports is VLAN 1.

Frames belonging to the native VLAN are sent across the trunk without an 802.1Q tag.

When a switch receives an untagged frame on a trunk port, it assumes the frame belongs to the native VLAN. This describes default native-VLAN tagging behavior.

```text
SW1                          SW2
Native VLAN 10               Native VLAN 10

VLAN10 frame
---------- untagged --------->

SW2 receives an untagged frame
        ↓
Treat it as VLAN10
```

The native VLAN must match on both ends of the trunk. A mismatch can place untagged frames into the wrong VLAN, causing leakage or failed delivery; it does not necessarily bring the physical link down. Tagged-native handling varies by platform; do not rely on universal discard.


## Configuring a Trunk

On switches that support both ISL and 802.1Q, configure the encapsulation first:

```text
SW1(config)# interface g0/0
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
```

On switches that support only 802.1Q, omit the encapsulation command; it may be unavailable. Older dual-encapsulation switches offer `dot1q`, `isl`, or `negotiate` (automatic); fix encapsulation before forcing trunk mode.

Confirm trunk interfaces with:

```text
SW1# show interfaces trunk
```

`show vlan brief` displays access-port assignments, not the VLANs carried by trunk ports.

In `show interfaces trunk`, check port, mode (`on` = manually forced trunk), encapsulation, status and native VLAN. The VLAN lists distinguish allowed VLANs, allowed VLANs that exist and are active locally, and those forwarding under STP and not pruned. Allowing a VLAN does not create it; create it separately on each required switch.

**Troubleshooting:** if an allowed VLAN doesn't exist on the switch, it's missing from **"Vlans allowed and active in management domain"** and its traffic isn't forwarded over the trunk. Assigning an access port to a VLAN creates it automatically. A VLAN used only on the trunk must be created by hand:

```text
SW2(config)# vlan 30
```


## Allowed VLANs on a Trunk

By default, a trunk allows all VLANs. The allowed list can be restricted.

```text
SW1(config-if)# switchport trunk allowed vlan 10,30
```

This replaces the current allowed list with VLANs 10 and 30.

Allow only the VLANs the far side needs. If no VLAN 20 hosts sit behind a trunk, leave VLAN 20 off it.

Other useful forms are:

```text
SW1(config-if)# switchport trunk allowed vlan add 20
SW1(config-if)# switchport trunk allowed vlan remove 20
switchport trunk allowed vlan all
switchport trunk allowed vlan except 1-5
switchport trunk allowed vlan none
```

The `add` and `remove` forms modify the current list; `all` restores the default, `except` permits all except its list, and `none` blocks all listed-VLAN user traffic. Control protocols are not necessarily suppressed.

Syntax: `SW1(config-if)# switchport trunk allowed vlan {VLAN-LIST | add VLAN-LIST | remove VLAN-LIST | all | none | except VLAN-LIST}` and `SW1(config-if)# switchport trunk native vlan VLAN-ID`. Lists use commas and inclusive hyphenated ranges, such as `10,20,30-40`. Valid VLAN IDs are `1–4094`, subject to reserved/platform restrictions.


## Changing the Native VLAN

The native VLAN can be changed with:

```text
SW1(config-if)# switchport trunk native vlan 1001
```

Both ends of the trunk should use the same native VLAN. An unused VLAN can be chosen so normal user traffic is not carried untagged.


## Router on a Stick

Router on a Stick (ROAS) provides inter-VLAN routing using one physical router interface connected to a switch trunk.

The router interface is divided into subinterfaces. Each subinterface is associated with a VLAN and receives an IP address that can serve as that VLAN's default gateway.

```text
                    R1
                G0/0 trunk
                   |
          -------------------
          |        |        |
       G0/0.10  G0/0.20  G0/0.30
       VLAN10   VLAN20   VLAN30
                   |
                  SW1
```

The subinterface number does not technically have to match the VLAN number, but matching them makes the configuration easier to interpret.

Example:

```text
R1(config)# interface g0/0
R1(config-if)# no shutdown

R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 192.168.1.62 255.255.255.192

R1(config)# interface g0/0.20
R1(config-subif)# encapsulation dot1q 20
R1(config-subif)# ip address 192.168.1.126 255.255.255.192

R1(config)# interface g0/0.30
R1(config-subif)# encapsulation dot1q 30
R1(config-subif)# ip address 192.168.1.190 255.255.255.192
```

Syntax: `R1(config)# interface INTERFACE-ID.SUBINTERFACE-NUMBER` and `R1(config-subif)# encapsulation dot1q VLAN-ID`, as in `g0/0.10` and VLAN `10`. Each IP/mask must belong to that VLAN's distinct subnet, and hosts must use the corresponding gateway.

Verify with `R1# show ip interface brief` and `R1# show ip route`; operational subinterfaces add connected/local routes. For VLAN10 → VLAN30 traffic, the switch sends a VLAN10 frame to the router; the router routes and sends a new VLAN30 frame back over the same physical link.

The physical interface itself does not need an IP address. Incoming tagged frames are associated with the matching subinterface, and frames leaving a subinterface are tagged with its configured VLAN ID.
