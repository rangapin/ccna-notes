# CCNA — Day 19: DTP and VTP

## DTP (Dynamic Trunking Protocol)

DTP is a Cisco proprietary protocol that allows Cisco switches to dynamically determine their interface status (access or trunk) without manual configuration.

The lesson's Catalyst switchports enable DTP by default. Older models commonly use dynamic desirable; newer course models use dynamic auto. Defaults/support vary by platform: verify them.

- Dynamic desirable actively tries to form a trunk.
- Dynamic auto accepts a trunk when its neighbor initiates.
- Static access belongs to a configured VLAN; it does not mean MAC-based dynamic VLAN assignment.

Assuming compatible encapsulation and DTP enabled:

| Local / neighbor | Trunk | Desirable | Auto | Access |
| --- | --- | --- | --- | --- |
| Trunk | Trunk | Trunk | Trunk | Mismatch |
| Desirable | Trunk | Trunk | Trunk | Access |
| Auto | Trunk | Trunk | Access | Access |
| Access | Mismatch | Access | Access | Access |

A forced trunk/access mismatch leaves different operational modes; it is not a valid trunk. A dynamic port connected to a router/PC cannot negotiate a trunk: configure ROAS trunks manually.

## DTP Configuration and Verification

Alternative dynamic configurations in interface mode:

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode dynamic desirable
```

Use `SW1(config-if)# switchport mode dynamic auto` instead for passive negotiation.

For a manually configured trunk without DTP:

```text
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport nonegotiate
```

On older dual-encapsulation switches, first use `SW1(config-if)# switchport trunk encapsulation dot1q`. They also offer `isl` or automatic `negotiate`; negotiation favors ISL if both support it. Modern dot1q-only switches omit this command.

`switchport mode trunk` alone still sends DTP. `switchport mode access` disables negotiation; `switchport nonegotiate` explicitly suppresses DTP on a static access/trunk port. Manually configure both ends when negotiation is disabled.

The lesson places DTP frames in VLAN1 for ISL and the native VLAN for dot1q (default native VLAN1).

Verify: `SW1# show interfaces g0/1 switchport`. Administrative mode is configured intent; operational mode is actual access/trunk behavior. Check administrative/operational encapsulation and `Negotiation of Trunking` on/off. `SW1# show interfaces trunk` lists operational trunks.

## VTP (VLAN Trunking Protocol)

VTP allows you to configure VLANs on a central VTP server switch, and other switches (VTP clients) will synchronize their VLAN database to the server.

VTP is Cisco proprietary. Advertisements travel over trunks; it synchronizes VLAN definitions, not port assignments or trunk formation. Configure access ports separately. The lesson recommends avoiding unnecessary VTP use because database mistakes can spread.

Versions: 1, 2 and 3. The lesson's default is server mode, version 1, NULL (unset) domain, revision 0. These defaults are not universal across Cisco platforms.

## VTP Modes and Versions

| Mode | Local VLAN changes | Synchronization | Advertisement behavior |
| --- | --- | --- | --- |
| Server | Add/modify/delete | V1/V2 servers also accept higher revisions | Advertise database over trunks |
| Client | Cannot add/modify/delete | Accept newer database within domain | Advertise/relay over trunks |
| Transparent | Add/modify/delete local VLANs | Does not synchronize | Relays advertisements; does not advertise local changes |

Persistence: servers and transparent switches retain VLAN configuration in nonvolatile storage; V3 clients persist their database. The lesson contrasts these with nonpersistent V1/V2 clients, but actual client persistence and storage location depend on platform/release. “NVRAM” in the cards is shorthand: Catalyst IOS commonly uses `vlan.dat` in flash, not necessarily startup-config NVRAM.

V1/V2 distribute normal-range VLANs `1–1005`; V3 supports extended `1006–4094`. V1/V2 transparent switches may still configure extended VLANs locally where supported. V2 adds Token Ring support and changes transparent forwarding; domain checking varies with version/platform. The lesson demonstrates same-domain forwarding in V1; do not apply that restriction universally.

V3 server updates require a primary server role; this qualifies the V1/V2 table without expanding into V3 configuration.

## Domains, Revisions and Commands

In V1/V2, each VLAN change increases the revision by 1 (creating VLANs 10, 20 and 30 takes it from 0 to 3). Eligible switches in the same domain accept the higher revision as newer, including servers. A NULL-domain switch can learn a domain from received advertisements.

A reused switch with matching domain and higher revision can replace the domain's intended database and remove needed VLANs. Reset its revision before connection: change to an unused domain or transparent mode, then verify revision 0.

Examples in global configuration mode (alternative settings):

```text
SW1(config)# vtp domain CCNA-LAB
SW1(config)# vtp mode server
SW1(config)# vtp version 2
```

`vtp domain CCNA-LAB` sets the domain; `vtp mode client` selects client behavior; `vtp mode transparent` selects local VLAN management and resets the V1/V2 revision. `vtp version 2` selects V2 on supported hardware; the lesson demonstrates propagation to compatible peers.

Syntax: `SW1(config)# vtp domain DOMAIN-NAME`, `SW1(config)# vtp mode {server | client | transparent}`, `SW1(config)# vtp version {1 | 2 | 3}`. Use the exact intended domain name and a supported version `1`, `2`, or `3`.

Verify with `SW1# show vtp status` (supported/running version, mode, domain, revision, VLAN counts; the count includes the 5 default VLANs, and "VTP version 2" with "V2 mode disabled" means V1 is actually running) and `SW1# show vlan brief` (actual VLAN database).
