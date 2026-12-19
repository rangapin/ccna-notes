# LAN Architectures

## 1. Network topologies

| Topology | Characteristics |
| --- | --- |
| Star | End devices connect to a central device |
| Full mesh | Every device connects directly to every other device |
| Partial mesh | Some, but not all, devices have direct connections |

A full mesh of n devices needs n(n − 1)/2 links (four devices need six links). Redundancy increases availability but also cost and complexity.

## 2. Campus LAN hierarchy

| Layer | Role |
| --- | --- |
| Access | Connects PCs, phones and APs; VLANs, port security, PoE and QoS marking |
| Distribution | Aggregates access switches; inter-VLAN routing, policy, redundancy and FHRP |
| Core | Fast, resilient Layer 3 transport between distribution blocks |

The **two-tier** architecture combines distribution and core responsibilities into a **collapsed core**. It suits smaller campuses.

The **three-tier** architecture separates access, distribution and core. It scales better when a campus has many buildings or distribution blocks.

<!-- Diagram suggestion: compact side-by-side two-tier and three-tier topologies. -->

## 3. Align STP and HSRP

The STP root determines Layer 2 forwarding paths; the HSRP active router forwards traffic for the virtual default gateway. These roles should normally align for a VLAN to avoid unnecessary inter-switch traffic.

Example with two multilayer distribution switches:

| VLAN | STP root | HSRP active | Virtual gateway |
| --- | --- | --- | --- |
| 10 | DSW1 | DSW1 | 192.168.10.254 |
| 20 | DSW2 | DSW2 | 192.168.20.254 |

On DSW1:
```
DSW1(config)# spanning-tree vlan 10 root primary
DSW1(config)# spanning-tree vlan 20 root secondary
DSW1(config)# interface vlan 10
DSW1(config-if)# standby 10 ip 192.168.10.254
DSW1(config-if)# standby 10 priority 110
DSW1(config-if)# standby 10 preempt
```

Configure the same virtual address/group on DSW2's VLAN 10 SVI with lower priority. Reverse the root and HSRP priorities for VLAN 20 on both switches. Each SVI needs its own real IP address, and multilayer switches need `ip routing`.

| Command | Check |
| --- | --- |
| `show spanning-tree vlan 10` | Root bridge and forwarding ports |
| `show standby brief` | Active/standby roles and virtual IP |

Both roles must be checked independently. Changing STP priority does not change HSRP priority.

## 4. Spine-leaf architecture

Common in data centers, where servers frequently communicate with other servers.

- Every **leaf** switch connects to every **spine** switch.
- Servers connect to leaves; no direct links between spines or between leaves in the basic design.
- Traffic between different leaves crosses one spine.
- Equal-cost multipath (ECMP) allows multiple paths of equal cost.

| Traffic direction | Meaning |
| --- | --- |
| North-south | Between the data center and external networks |
| East-west | Between devices within the data center |

Spine-leaf provides predictable hop counts and many parallel paths for east-west traffic.

## 5. SOHO networks

**Small office/home office (SOHO)** networks usually combine routing, switching, DHCP, NAT, firewall and Wi-Fi AP functions in one device. The modem may be separate or integrated.

A home router's LAN ports act as a switch; its WAN interface connects the LAN to the ISP.
