# Day 53 — WAN Architectures

## Provider Connectivity

A **wide area network (WAN)** connects geographically separated sites. A **leased line** is a dedicated point-to-point circuit. Traditional examples include **T1 (1.544 Mbps)**, **T3 (44.736 Mbps)**, **E1 (2.048 Mbps)** and **E3 (34.368 Mbps)**.

With an **MPLS VPN**, the provider carries isolated customer traffic using labels. The **customer edge (CE)** connects to the provider edge (**PE**). Provider core routers (**P**) forward traffic inside the provider network.

| Service | Provider role |
| --- | --- |
| Layer 3 MPLS VPN | PE routers exchange customer routes and route between sites |
| Layer 2 MPLS VPN | Provider extends a Layer 2 service. The customer controls routing between sites. |

Private provider forwarding separates customer traffic. Encryption is a separate service or overlay.

## Internet Access and Redundancy

**DSL** uses telephone copper, typically with a modem and a provider DSLAM. **Cable Internet** uses coaxial access, a cable modem and a provider CMTS. Access capacity and symmetry depend on the service.

| Design | Connections |
| --- | --- |
| Single homed | One link to one ISP |
| Dual homed | Two links to one ISP |
| Multihomed | Links to two ISPs |
| Dual multihomed | Redundant links to both ISPs |

Consider whether redundant links also share equipment, power or a physical path.

## VPNs over the Internet

| VPN type | Endpoints | Typical protection |
| --- | --- | --- |
| Site-to-site | Two gateways joining whole networks | IPsec |
| Remote access | Individual user or device to an organisation | TLS or IPsec |

**GRE** tunnels can carry traffic such as multicast routing updates. **IPsec** adds authentication and encryption. **DMVPN** combines multipoint GRE, NHRP and typically IPsec. The hub helps spokes discover addresses so they can establish direct tunnels when the design permits.
