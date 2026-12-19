# DTP and VTP

**Dynamic Trunking Protocol (DTP):** negotiates trunk links.

**VLAN Trunking Protocol (VTP):** synchronizes VLAN databases between switches.

Both are Cisco proprietary.

## 1. DTP modes

| Mode | Behavior |
| --- | --- |
| access | Forces the interface to be an access port |
| trunk | Forces the interface to be a trunk |
| dynamic desirable | Actively tries to negotiate a trunk |
| dynamic auto | Passively waits for trunk negotiation |

DTP is enabled by default on the course switches. Older switches commonly default to desirable, newer ones to auto. Configure with `switchport mode dynamic desirable` or `switchport mode dynamic auto`.

| SW1 / SW2 | Access | Trunk | Desirable | Auto |
| --- | --- | --- | --- | --- |
| Access | Access | Mismatch | Access | Access |
| Trunk | Mismatch | Trunk | Trunk | Trunk |
| Desirable | Access | Trunk | Trunk | Trunk |
| Auto | Access | Trunk | Trunk | Access |

Assuming negotiation is enabled, **auto + auto = access**. Static trunk + static access = mismatch.

Older switches can negotiate ISL or 802.1Q, preferring ISL. Modern switches generally use only 802.1Q. DTP frames use the native VLAN with 802.1Q, VLAN 1 with ISL.

## 2. Disable trunk negotiation

Configure trunk links explicitly on both ends rather than relying on negotiation.

```
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport nonegotiate

SW2(config)# interface g0/2
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport nonegotiate
```

`switchport nonegotiate` disables DTP frames. It requires a static mode (access or trunk); it does not create a trunk.

For a PC-facing port:

```
SW1(config)# interface f0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# switchport nonegotiate
```

```
SW1# show interfaces g0/1 switchport
```

Check administrative mode, operational mode, and **Negotiation of Trunking** (Off after nonegotiate). `show interfaces trunk` shows actual operational trunks.

## 3. VTP modes and domain

VTP shares VLAN IDs and names over trunk links. It does **not** assign access ports, configure trunk allowed lists or create SVIs.

Requirements: matching domain, compatible version, matching password if configured. Traditional IOS defaults: version 1, server mode.

| Mode | Create/modify/delete VLANs locally? | Synchronizes VLAN database? |
| --- | --- | --- |
| Server | Yes | Yes |
| Client | No | Yes |
| Transparent | Yes | No; local VLAN changes are independent |

**Transparent:** forwards VTP advertisements (version-dependent), but does not synchronize.

**Off:** neither synchronizes nor forwards advertisements, where supported.

## 4. VTP revision number

The **revision number** increases each time a VLAN is created, modified or deleted on a VTP server.

VTP v1/v2 servers and clients accept valid VLAN database advertisements with a higher revision number.

**Risk:** A reused switch with a higher revision number can overwrite the existing VLAN database.

Two ways to reset the revision number to 0 in v1/v2:

- Change the VTP domain to an unused domain.
- Change the VTP mode to transparent.

Check the domain and revision before connecting a reused switch.

### VTP versions

| Feature | VTP v1/v2 | VTP v3 |
| --- | --- | --- |
| VLAN range | Normal | Normal and extended |
| Client saves VLAN database | No | Yes |
| Primary server for changes | No | Yes |

Servers and transparent switches preserve their VLAN database across reboots. VTP v3's primary server reduces the revision-number risk.

## 5. Configure and verify VTP

Example: SW1 server and SW2 client share a domain.

```
SW1(config)# vtp domain CCNA
SW1(config)# vtp version 2
SW1(config)# vtp mode server
SW1(config)# vlan 10
SW1(config-vlan)# name Engineering
SW1(config-vlan)# exit

SW2(config)# vtp domain CCNA
SW2(config)# vtp version 2
SW2(config)# vtp mode client
```

SW2 learns VLAN 10 over the trunk. Assign its access ports locally.

On an independent switch:

```
SW3(config)# vtp mode transparent
SW3(config)# vlan 40
```

VLAN 40 remains local to SW3. If SW3 previously synchronized VLANs, changing to transparent mode does not automatically delete them.

| Command | Check |
| --- | --- |
| `show vtp status` | Version, domain, mode, revision and VLAN count |
| `show vlan brief` | Learned or locally configured VLANs |
| `show interfaces trunk` | Operational trunk between switches |
| `show interfaces switchport` | Access VLAN and trunk negotiation |

DTP and VTP are useful for understanding Cisco switch behavior; manual trunk/access configuration and verification are the main practical priorities.
