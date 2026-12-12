# CCNA — Day 53: WAN Architectures

## WANs

**WAN** stands for **Wide Area Network**.

A WAN extends over a large geographic area and is commonly used to connect geographically separate LANs.

Enterprise WAN connectivity can use dedicated connections, service-provider shared infrastructure, or the public Internet.

## Leased Lines

A **leased line** is a dedicated physical point-to-point connection, typically between two sites.

Traditional leased lines use serial connections with encapsulation such as **PPP** or **HDLC**.

| Standard | Bandwidth |
| --- | ---: |
| **T1** | **1.544 Mbps** |
| **T2** | **6.312 Mbps** |
| **T3** | **44.736 Mbps** |
| **E1** | **2.048 Mbps** |
| **E2** | **8.448 Mbps** |
| **E3** | **34.368 Mbps** |

Modern provider connections can also use Ethernet over fiber rather than traditional serial links.

## MPLS VPNs

**MPLS** stands for **Multi Protocol Label Switching**.

An MPLS provider network is shared infrastructure used by multiple customers.

Customer traffic is kept logically separate through MPLS mechanisms.

Three router roles are used:

| Router | Meaning |
| --- | --- |
| **CE** | Customer Edge |
| **PE** | Provider Edge |
| **P** | Provider / core |

In this design, the CE sends ordinary customer traffic to the PE. The provider’s PE and P routers handle MPLS labels. **Traffic separation doesn’t imply encryption.**

### Which routers exchange routes?

```text
Site A          Provider network          Site B
  CE ────── PE ────── P ────── PE ────── CE
```

| VPN | Routing neighbours | What the customer sees |
| --- | --- | --- |
| Layer 3 MPLS VPN | **CE ↔ PE** | The customer router exchanges routes with the provider |
| Layer 2 MPLS VPN | **CE ↔ CE** | The provider network behaves like a direct link between the customer routers |

**Example:** Branch A advertises `10.10.0.0/16` over a Layer 3 MPLS VPN. Its CE sends the route to the local PE. At Branch B, the CE learns the route from **its own PE**. The two CE routers never need to form a direct adjacency.

## Internet Access Technologies

A **modem (modulator-demodulator)** converts data into a form suitable for the access network.

| Technology | Infrastructure |
| --- | --- |
| DSL (Digital Subscriber Line) | Telephone lines |
| Cable Internet | CATV (Cable Television) network |

## Redundant Internet Connections

| Design | Connections |
| --- | --- |
| **Single homed** | 1 connection to 1 ISP |
| **Dual homed** | 2 connections to 1 ISP |
| **Multihomed** | 1 connection to each of 2 ISPs |
| **Dual multihomed** | 2 connections to each of 2 ISPs |

> **Memory aid:** In this table, **multi** counts providers and **dual** doubles links per provider. Dual multihomed means **2 × 2 = 4** links.

## Internet VPNs

Private WAN services provide traffic separation through dedicated links or provider mechanisms.

The public Internet does not provide this security by default, so **VPNs (Virtual Private Networks)** can be used to secure communication.

A **site-to-site VPN** connects networks.

A **remote-access VPN** connects an individual device to a network.

## Site-to-Site VPNs

A **site-to-site VPN** permanently connects two sites across the Internet.

The VPN tunnel exists between the tunnel endpoints, such as the Internet-facing routers or firewalls.

### How the IPsec tunnel carries a packet

```text
Site A → Encrypt and add tunnel headers → Internet
Internet → Decrypt and recover original packet → Site B
```

In this design, IPsec carries unicast traffic but doesn’t directly carry broadcast or multicast traffic.

## GRE over IPsec

**GRE (Generic Routing Encapsulation)** can tunnel many Layer 3 protocols and supports broadcast and multicast traffic, but GRE does **not** encrypt traffic.

**GRE over IPsec** combines GRE's flexibility with IPsec encryption.

## DMVPN

**DMVPN (Dynamic Multipoint VPN)** is a Cisco-developed solution that allows routers to dynamically create a full mesh of IPsec tunnels without manually configuring every tunnel.

Spoke routers can initially connect to a hub and then dynamically establish direct spoke-to-spoke tunnels when needed.

## Remote-Access VPNs

A **remote-access VPN** provides secure, on-demand access for an individual end device such as a laptop or phone.

Remote-access VPNs typically use **TLS (Transport Layer Security)**.

**Terminology clarification:** TLS succeeded SSL (Secure Sockets Layer).

VPN client software establishes a secure tunnel to a company router or firewall so the remote device can access internal resources.

## Site-to-Site vs Remote Access

| Feature | Site-to-Site | Remote Access |
| --- | --- | --- |
| Typical protocol | **IPsec** | **TLS** |
| Connects | Entire sites | Individual end device |
| Typical use | Permanent inter-site connectivity | On-demand employee access |
