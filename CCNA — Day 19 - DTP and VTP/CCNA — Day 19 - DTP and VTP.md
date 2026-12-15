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

## Predict the link mode

Assume both switches support DTP and negotiation is enabled.

| Local / remote | Access | Auto | Desirable | Trunk |
| --- | --- | --- | --- | --- |
| **Access** | Access | Access | Access | Mismatch |
| **Auto** | Access | Access | Trunk | Trunk |
| **Desirable** | Access | Trunk | Trunk | Trunk |
| **Trunk** | Mismatch | Trunk | Trunk | Trunk |

> **Memory aid:** **Desirable asks. Auto waits.** Two waiting ports stay in access mode.

**Auto + auto stays access** because neither end initiates trunking.

## Control DTP negotiation

**Port mode and negotiation are different settings.**

For a router-on-a-stick link, configure a permanent trunk on the switch. The router won’t negotiate one. This example assumes an 802.1Q-only switch.

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport nonegotiate
```

## VTP modes

A server advertises its VLAN database over trunks so clients in the same VTP domain can synchronise.

**Example:** if the server creates VLAN 20 (HR), a synchronised client learns its ID and name. Gi0/3 stays in its current VLAN until you assign it locally.

| Mode | Local VLAN changes | Synchronises its database? |
| --- | --- | --- |
| Server | Yes | Yes, can learn a newer database |
| Client | No |
| Transparent | Yes, locally only | No | Yes |

> **Memory aid:** **Server edits and shares. Client learns. Transparent edits locally and passes advertisements along.**

**Server:** increments the revision number when the VLAN database changes and advertises the update.

**Client:** learns the highest applicable revision in the domain and forwards VTP information over trunks.

**Transparent:** forwards VTP advertisements without advertising its own local VLAN changes.

## VTP Versions and Extended VLANs

VTPv3 supports extended VLANs (1006–4094); VTPv1/v2 do not.

## VTP Domains and Revision Numbers

A switch without a configured VTP domain can learn one from a received advertisement.

For **VTPv1/v2**, check `show vtp status` for the domain, operating mode and configuration revision. In the same domain, participating switches treat a higher revision as newer.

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
