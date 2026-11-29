# Day 19 — DTP and VTP

## Dynamic Trunking Protocol

**DTP** is a Cisco protocol that negotiates whether a switch-to-switch link becomes a trunk. **Dynamic desirable** initiates negotiation. **Dynamic auto** waits for the peer.

| Local / peer | Trunk | Desirable | Auto | Access |
| --- | --- | --- | --- | --- |
| Trunk | Trunk | Trunk | Trunk | Mismatch |
| Desirable | Trunk | Trunk | Trunk | Access |
| Auto | Trunk | Trunk | Access | Access |
| Access | Mismatch | Access | Access | Access |

This table assumes DTP is available and enabled. For a fixed trunk, configure both ends explicitly. For a host-facing port, use `switchport mode access`.

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport nonegotiate
```

Use `switchport mode dynamic desirable` or `switchport mode dynamic auto` when practising negotiation. Check administrative and operational mode with `show interfaces INTERFACE_ID switchport`, and check active trunks with `show interfaces trunk`.

## VLAN Trunking Protocol

**VTP** synchronises VLAN definitions within a Cisco VTP domain. Advertisements travel over trunks. Apply access-port assignments separately.

| Mode | Local VLAN changes | VTP behaviour |
| --- | --- | --- |
| Server | Allowed | Advertises the database. V1/V2 servers can also accept newer databases. |
| Client | Managed through VTP | Accepts newer eligible databases and relays advertisements |
| Transparent | Allowed locally | Maintains its own database. Advertisement forwarding depends on version. |

VTP has versions 1, 2 and 3. In V3, the primary server role is required to originate database changes. Common classic defaults were server mode, version 1, unset domain and revision 0.

```text
SW1(config)# vtp domain CCNA-LAB
SW1(config)# vtp version 2
SW1(config)# vtp mode server
```

Configure the same domain on receiving switches and select the intended mode, such as `vtp mode client`. Verify version, mode, domain and revision with `show vtp status`. Check the actual VLANs with `show vlan brief`.

### VTP V1/V2 Revisions

A higher eligible revision can replace the VLAN database across a domain. Before connecting a reused switch, inspect its intended VLANs and reset its revision using an unused domain or transparent mode. Verify revision **0** while the switch is still isolated.
