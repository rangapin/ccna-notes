# CCNA — Day 17: VLANs (Part 2)

A **trunk** carries multiple VLANs over one physical link.

Without trunking, each VLAN would need a separate link between the switches.

```text
SW1 ════════ trunk ════════ SW2
         VLANs 10, 20, 30
```

| Port | Data VLANs | Frame format |
| --- | --- | --- |
| Access | One | Normally untagged |
| Trunk | Multiple | Normally tagged so the receiver can identify the VLAN |

## Trunk encapsulation methods

| Protocol | Type | Status |
| --- | --- | --- |
| **ISL** — Inter-Switch Link | Cisco proprietary | Legacy |
| **IEEE 802.1Q** — dot1q | Industry standard | Modern standard |

Modern Cisco equipment typically uses **802.1Q**.

## 802.1Q Tag

An 802.1Q tag is inserted into an Ethernet frame **after the Source MAC Address field and before the Type/Length field**.

```text
Normal Ethernet header

Destination | Source | Type/Length

802.1Q-tagged header

Destination | Source | 802.1Q Tag | Type/Length
```

The 802.1Q tag is **4 bytes (32 bits)** long.

| Field | Size | Purpose |
| --- | ---: | --- |
| **TPID** — Tag Protocol Identifier | 16 bits | Identifies an 802.1Q-tagged frame; value **0x8100** |
| **PCP** — Priority Code Point | 3 bits | Class of Service (CoS) traffic priority |
| **DEI** — Drop Eligible Indicator | 1 bit | Marks traffic that may be dropped during congestion |
| **VID** — VLAN ID | 12 bits | Identifies the VLAN |

A 12-bit VLAN ID provides **4096 values**, from 0 to 4095.

VLAN IDs **0 and 4095 are reserved**, leaving usable VLAN IDs **1–4094**.

| VLAN range | IDs |
| --- | --- |
| **Normal** | 1–1005 |
| **Extended** | 1006–4094 |

## Native VLAN

The **native VLAN** determines how the trunk handles untagged traffic.

Cisco trunks use **VLAN 1** as the native VLAN by default.

| Direction | Default 802.1Q behaviour |
| --- | --- |
| Sending | Send native VLAN frames without a tag. |
| Receiving | Assign untagged frames to the local native VLAN. |

```text
SW1 (native 10) ── untagged frame ──→ SW2 (native 10)
VLAN 10 out                           VLAN 10 in
```

**Both ends must agree.**

If the native VLANs differ, the receiving switch can place an untagged frame in the wrong VLAN.

## Configuring a Trunk

On switches that support both ISL and 802.1Q, configure the encapsulation first:

```text
SW1(config)# interface g0/0
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
```

On switches that support only 802.1Q, the encapsulation command is not required.

| Verification command | What it shows |
| --- | --- |
| `show interfaces trunk` | Operational trunks and their VLANs |
| `show vlan brief` | VLANs and access-port assignments |

## Allowed VLANs on a Trunk

A trunk allows all VLANs by default.

**Without `add`, a new list replaces the old one.**

```text
SW1(config-if)# switchport trunk allowed vlan 10,30
SW1(config-if)# switchport trunk allowed vlan add 20
```

The first command allows only VLANs 10 and 30.

The second adds VLAN 20, leaving **10, 20 and 30** allowed.

| Command | Result |
| --- | --- |

| `switchport trunk allowed vlan remove 20` | Remove only VLAN 20 |
| `switchport trunk allowed vlan all` | Allow all VLANs |
| `switchport trunk allowed vlan except 1-5` | Allow all except VLANs 1 through 5 |
| `switchport trunk allowed vlan none` | Allow no VLANs |

## Changing the Native VLAN

The native VLAN can be changed with:

```text
SW1(config-if)# switchport trunk native vlan 1001
```

Both ends of the trunk should use the same native VLAN.

An **unused VLAN** can be chosen so normal user traffic is not carried untagged.

## Router on a Stick

**Router on a Stick (ROAS)** provides inter-VLAN routing using one physical router interface connected to a switch trunk.

The router interface is divided into **subinterfaces**.

Each subinterface is associated with a VLAN and receives an IP address that can serve as that VLAN's default gateway.

```text
R1 G0/0 ─────── 802.1Q trunk ─────── SW1
   ├─ G0/0.10   VLAN 10 gateway
   ├─ G0/0.20   VLAN 20 gateway
   └─ G0/0.30   VLAN 30 gateway
```

**`encapsulation dot1q 10` associates the subinterface with VLAN 10.**

The `.10` in `g0/0.10` is a naming convenience, not the VLAN assignment.

### Configure the three gateways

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
R1(config-subif)# exit

R1(config)# interface g0/0.30
R1(config-subif)# encapsulation dot1q 30
R1(config-subif)# ip address 192.168.1.190 255.255.255.192
```

The physical interface itself does not need an IP address.

Incoming tagged frames are associated with the matching subinterface, and frames leaving a subinterface are tagged with its configured VLAN ID.
