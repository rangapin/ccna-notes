# WAN Architectures

A **Wide Area Network (WAN)** connects geographically separated networks. An Internet service provider (ISP) often supplies the transport.

## 1. WAN services

| Service | Characteristics |
| --- | --- |
| Leased line | Dedicated point-to-point connection, predictable bandwidth |
| Ethernet WAN | Ethernet service over provider infrastructure, often fiber |
| MPLS VPN | Provider separates customer traffic using labels |
| Internet broadband | Shared public infrastructure; VPN can protect private traffic |

Traditional leased-line standards:

| North America | Mbps | Europe | Mbps |
| --- | ---: | --- | ---: |
| T1 | 1.544 | E1 | 2.048 |
| T2 | 6.312 | E2 | 8.448 |
| T3 | 44.736 | E3 | 34.368 |

DSL uses telephone wiring; cable Internet uses coaxial cable with shared local capacity. A modem adapts signals for the access medium. Fiber access typically uses an optical network terminal (ONT).

## 2. MPLS

**Multiprotocol Label Switching (MPLS)** forwards traffic using short labels within the provider network.

| Device | Role |
| --- | --- |
| CE (customer edge) | Customer router |
| PE (provider edge) | Provider router connecting to customers |
| P (provider) | Internal provider router |

| VPN type | Routing relationship |
| --- | --- |
| Layer 2 MPLS VPN | Appears as a Layer 2 connection; CE routers can peer directly |
| Layer 3 MPLS VPN | CE routers exchange routes with their PE routers; provider distributes routes |

A private MPLS service or leased line does not automatically provide encryption.

## 3. WAN redundancy

| Connection design | Links/providers |
| --- | --- |
| Single-homed | One link to one ISP |
| Dual-homed | Multiple links to one ISP |
| Single-multihomed | One link to each of multiple ISPs |
| Dual-multihomed | Multiple links to multiple ISPs |

Redundant links to the same ISP do not protect against a complete ISP outage.

## 4. VPNs

A **Virtual Private Network (VPN)** creates a logical private connection across another network.

| Technology | Purpose |
| --- | --- |
| IPsec | Protects IP traffic with confidentiality, integrity and authentication when configured accordingly |
| GRE (Generic Routing Encapsulation) | Creates an IP tunnel that can carry multicast and other traffic; no encryption |
| GRE over IPsec | Combines GRE's flexibility with IPsec protection |
| DMVPN | Dynamic Multipoint VPN; dynamically establishes spoke-to-spoke tunnels |

Traditional policy-based site-to-site IPsec does not directly transport routing-protocol multicast; GRE over IPsec solves this. Other route-based IPsec implementations also exist.

**Site-to-site VPN:** links networks through VPN gateways. **Remote-access VPN:** connects an individual device to a network, commonly using TLS or IPsec.

## 5. Configure a GRE tunnel

R1 and R2 have reachable WAN addresses 203.0.113.1 and 198.51.100.1. The tunnel has its own /30 network.

```
R1(config)# interface tunnel 0
R1(config-if)# ip address 10.0.0.1 255.255.255.252
R1(config-if)# tunnel source g0/0
R1(config-if)# tunnel destination 198.51.100.1
R1(config-if)# tunnel mode gre ip
R1(config-if)# no shutdown
R1(config-if)# ip ospf 1 area 0

R2(config)# interface tunnel 0
R2(config-if)# ip address 10.0.0.2 255.255.255.252
R2(config-if)# tunnel source g0/0
R2(config-if)# tunnel destination 203.0.113.1
R2(config-if)# tunnel mode gre ip
R2(config-if)# no shutdown
R2(config-if)# ip ospf 1 area 0
```

Advertise each local LAN in OSPF as well. The physical network must already reach the remote **WAN address**, independently of the tunnel. Do not route the tunnel destination through the tunnel itself.

```
show interfaces tunnel 0
show ip ospf neighbor
show ip route
ping 10.0.0.2
```

An operational GRE interface is not proof of encryption or end-to-end reachability.
