# CCNA — Day 17: VLANs (Part 2)

## Trunk Ports

Using a separate physical link for every VLAN quickly wastes switch and router interfaces. A **trunk port** carries traffic from multiple VLANs over a single physical interface.

```text
       VLAN10
       VLAN20
       VLAN30

SW1 ================= SW2
        trunk link
```

<br>
Frames sent over a trunk are normally **tagged** so the receiving device knows which VLAN they belong to.

- **Trunk ports** are also called **tagged ports**.
- **Access ports** are also called **untagged ports**.

---

## VLAN Trunking Protocols

Two trunk encapsulation methods are introduced:

| Protocol | Type | Status |
| --- | --- | --- |
| **ISL** — Inter-Switch Link | Cisco proprietary | Legacy |
| **IEEE 802.1Q** — dot1q | Industry standard | Modern standard |

Modern Cisco equipment typically uses **802.1Q**.

---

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

A 12-bit VLAN ID provides **4096 values**, from 0 to 4095. VLAN IDs **0 and 4095 are reserved**, leaving usable VLAN IDs **1–4094**.

| VLAN range | IDs |
| --- | --- |
| **Normal** | 1–1005 |
| **Extended** | 1006–4094 |

---

## Native VLAN

802.1Q uses a **native VLAN**. The default native VLAN on Cisco trunk ports is **VLAN 1**.

Frames belonging to the native VLAN are sent across the trunk **without an 802.1Q tag**.

When a switch receives an untagged frame on a trunk port, it assumes that the frame belongs to the native VLAN.

```text
SW1                          SW2
Native VLAN 10               Native VLAN 10

VLAN10 frame
---------- untagged --------->

SW2 receives an untagged frame
        ↓
Treat it as VLAN10
```

<br>
The native VLAN must match on both ends of the trunk. A mismatch can cause frames to be placed into the wrong VLAN.

---

## Configuring a Trunk

On switches that support both ISL and 802.1Q, configure the encapsulation first:

```text
SW1(config)# interface g0/0
SW1(config-if)# switchport trunk encapsulation dot1q
SW1(config-if)# switchport mode trunk
```

On switches that support only 802.1Q, the encapsulation command is not required.

Confirm trunk interfaces with:

```text
SW1# show interfaces trunk
```

`show vlan brief` displays access-port assignments, not the VLANs carried by trunk ports.

---

## Allowed VLANs on a Trunk

By default, a trunk allows all VLANs. The allowed list can be restricted.

```text
SW1(config-if)# switchport trunk allowed vlan 10,30
```

This replaces the current allowed list with VLANs 10 and 30.

Other useful forms are:

```text
switchport trunk allowed vlan add 20
switchport trunk allowed vlan remove 20
switchport trunk allowed vlan all
switchport trunk allowed vlan except 1-5
switchport trunk allowed vlan none
```

The `add` and `remove` forms modify the current list without replacing it.

---

## Changing the Native VLAN

The native VLAN can be changed with:

```text
SW1(config-if)# switchport trunk native vlan 1001
```

Both ends of the trunk should use the same native VLAN. An **unused VLAN** can be chosen so normal user traffic is not carried untagged.

---

## Router on a Stick

**Router on a Stick (ROAS)** provides inter-VLAN routing using one physical router interface connected to a switch trunk.

The router interface is divided into **subinterfaces**. Each subinterface is associated with a VLAN and receives an IP address that can serve as that VLAN's default gateway.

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

<br>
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

The physical interface itself does not need an IP address. Incoming tagged frames are associated with the matching subinterface, and frames leaving a subinterface are tagged with its configured VLAN ID.
