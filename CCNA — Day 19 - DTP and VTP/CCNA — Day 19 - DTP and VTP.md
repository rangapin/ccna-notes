# CCNA — Day 19: DTP and VTP

## DTP

**DTP** stands for **Dynamic Trunking Protocol**. It is a Cisco proprietary protocol that allows Cisco switches to dynamically determine whether an interface operates as an **access port** or a **trunk port**.

DTP is enabled by default on Cisco switch interfaces. Static access and trunk configuration uses:

```text
switchport mode access
switchport mode trunk
```

Two dynamic modes are available:

- **dynamic desirable** — actively tries to form a trunk
- **dynamic auto** — waits for the connected switch to initiate trunking

---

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

Older Cisco switches commonly default to **dynamic desirable**. Newer switches commonly default to **dynamic auto**.

DTP does not negotiate a trunk with devices such as routers or PCs; the switchport operates as an access port in that situation.

---

## DTP Configuration

Configure the dynamic modes with:

```text
SW1(config-if)# switchport mode dynamic desirable
SW1(config-if)# switchport mode dynamic auto
```

Disable DTP negotiation with:

```text
SW1(config-if)# switchport nonegotiate
```

Configuring an interface with `switchport mode access` also disables DTP negotiation.

Where both ISL and 802.1Q are supported, DTP can negotiate trunk encapsulation. The default negotiation setting is:

```text
switchport trunk encapsulation negotiate
```

If both devices support ISL, **ISL is preferred over 802.1Q** during this negotiation.

DTP frames are sent:

- in **VLAN 1** when ISL is used
- in the **native VLAN** when 802.1Q is used

---

## VTP

**VTP** stands for **VLAN Trunking Protocol**. It allows VLAN database information to be distributed between Cisco switches.

A central VTP server can create or modify VLANs, and VTP clients in the same domain can synchronize their VLAN databases from VTP advertisements received over trunk links.

VTP synchronizes **VLAN database information**. It does not assign individual switch interfaces to those VLANs.

There are three VTP versions:

```text
VTPv1
VTPv2
VTPv3
```

There are three VTP modes:

```text
Server
Client
Transparent
```

Cisco switches operate in **VTP server mode** and **VTP version 1** by default.

---

## VTP Server Mode

A VTP server:

- can add, modify, and delete VLANs
- stores its VLAN database in **NVRAM**
- increases the **revision number** whenever the VLAN database changes
- advertises the current VLAN database over trunk interfaces
- also behaves as a VTP client and can synchronize to another server with a higher revision number

---

## VTP Client Mode

A VTP client:

- cannot add, modify, or delete VLANs locally
- synchronizes to the highest revision number it receives in the same VTP domain
- forwards and advertises VTP information over trunk ports
- does not store its VLAN database in NVRAM in **VTPv1/v2**
- does store its VLAN database in NVRAM in **VTPv3**

---

## VTP Transparent Mode

A switch in transparent mode does not synchronize its own VLAN database with the VTP domain.

It:

- maintains its own VLAN database in NVRAM
- can create, modify, and delete its own VLANs
- does not advertise those local VLAN changes as the domain database
- forwards VTP advertisements that belong to the same domain

---

## VTP Versions and Extended VLANs

| Version | Extended VLANs 1006–4094 |
| --- | --- |
| VTPv1 | No |
| VTPv2 | No |
| VTPv3 | Yes |

The major additional feature introduced by **VTPv2** is support for **Token Ring VLANs**.

---

## VTP Domains and Revision Numbers

A switch with no VTP domain configured has a **NULL domain**. If it receives a VTP advertisement with a domain name, it can automatically join that domain.

Within the same VTP domain, a VLAN database with a **higher revision number** is treated as newer.

```text
Existing network
Revision 5
VLANs 1,10,20,30
        |
        | connect old switch
        v
Old switch
Revision 50
VLANs 1,99,220
        |
        v
Domain can synchronize to revision 50
```

<br>
A previously used switch with a high revision number can therefore overwrite the expected VLAN database if its VTP domain matches.

Two ways to reset the VTP revision number to **0** are:

- change the VTP domain to an unused domain
- change the VTP mode to transparent
