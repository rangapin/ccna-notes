# CCNA — Day 19: DTP and VTP

**DTP (Dynamic Trunking Protocol)** negotiates whether a switch link becomes a trunk.

**VTP (VLAN Trunking Protocol)** distributes VLAN database information over trunks.

## DTP port modes

DTP is a Cisco proprietary protocol enabled by default on the switch interfaces in these examples.

| Command | Behaviour |
| --- | --- |
| `switchport mode access` | Force access mode |
| `switchport mode trunk` | Force trunk mode |
| `switchport mode dynamic desirable` | Actively try to form a trunk |
| `switchport mode dynamic auto` | Wait for the neighbour to initiate trunking |

## DTP Mode Negotiation

| Local mode | Remote mode | Result |
| --- | --- | --- |
| Trunk | Trunk | Trunk |
| Trunk | Dynamic desirable | Trunk |
| Trunk | Dynamic auto | Trunk |
| Trunk | Access | Mismatch — no negotiated trunk |
| Dynamic desirable | Dynamic desirable | Trunk |
| Dynamic desirable | Dynamic auto | Trunk |
| Dynamic desirable | Access | Access |
| Dynamic auto | Dynamic auto | Access |
| Dynamic auto | Access | Access |
| Access | Access | Access |

Older Cisco switches commonly default to **dynamic desirable**.

Newer switches commonly default to **dynamic auto**.

**Auto + auto stays access** because neither end initiates trunking.

A dynamic port connected to a PC or router won’t negotiate a trunk with it.

## Control DTP negotiation

**Port mode and negotiation are different settings.**

`switchport mode access` fixes the port in access mode.

**IOS clarification:** to suppress DTP frames explicitly on a statically configured port, use:

```text
SW1(config-if)# switchport nonegotiate
```

Where both ISL and 802.1Q are supported, DTP can negotiate trunk encapsulation.

The default negotiation setting is:

```text
switchport trunk encapsulation negotiate
```

If both devices support ISL, **ISL is preferred over 802.1Q** during this negotiation.

DTP frames are sent:

- in **VLAN 1** when ISL is used
- in the **native VLAN** when 802.1Q is used

## VTP modes

A server advertises its VLAN database over trunks so clients in the same VTP domain can synchronise.

**VTP distributes VLAN definitions, not port assignments.**

The default settings in these notes are **server mode** and **VTP version 1**.

| Mode | Local VLAN changes | Synchronises its database? | Stores database in NVRAM? |
| --- | --- | --- | --- |
| Server | Yes | Yes, can learn a newer database | Yes |
| Client | No | Yes | No in v1/v2; yes in v3 |
| Transparent | Yes, locally only | No | Yes |

**Server:** increments the revision number when the VLAN database changes and advertises the update.

**Client:** learns the highest applicable revision in the domain and forwards VTP information over trunks.

**Transparent:** forwards same-domain advertisements without advertising its own local VLAN changes.

## VTP Versions and Extended VLANs

| Version | Extended VLANs 1006–4094 |
| --- | --- |
| VTPv1 | No |
| VTPv2 | No |
| VTPv3 | Yes |

The major additional feature introduced by **VTPv2** is support for **Token Ring VLANs**.

## VTP Domains and Revision Numbers

A switch with no VTP domain configured has a **NULL domain**.

If it receives a VTP advertisement with a domain name, it can automatically join that domain.

Within the same VTP domain, a VLAN database with a **higher revision number** is treated as newer.

### Why an old switch can change the network

| Switch | Revision | VLANs |
| --- | ---: | --- |
| Existing network | 5 | 1, 10, 20, 30 |
| Previously used switch | 50 | 1, 99, 220 |

If the domain matches, the old switch’s revision **50** can replace revision **5** in this example.

VTP compares revision numbers, not how recently the switch was used.

Two ways to reset the VTP revision number to **0** are:

- change the VTP domain to an unused domain
- change the VTP mode to transparent
