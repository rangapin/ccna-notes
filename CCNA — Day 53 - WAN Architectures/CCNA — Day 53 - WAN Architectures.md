# CCNA — Day 53: WAN Architectures

## WANs

**WAN** stands for **Wide Area Network**. A WAN extends over a large geographic area and is commonly used to connect geographically separate LANs.

Enterprise WAN connectivity can use dedicated connections, service-provider shared infrastructure, or the public Internet.

---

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

---

## MPLS VPNs

**MPLS** stands for **Multi Protocol Label Switching**.

An MPLS provider network is shared infrastructure used by multiple customers. Customer traffic is kept logically separate through MPLS mechanisms.

Three router roles are used:

| Router | Meaning |
| --- | --- |
| **CE** | Customer Edge |
| **PE** | Provider Edge |
| **P** | Provider / core |

The **CE router does not run MPLS**. MPLS is used within the service-provider network by PE and P routers.

### Layer 3 MPLS VPN

In a Layer 3 MPLS VPN, CE and PE routers can form routing-protocol neighbor relationships and exchange routes.

```text
CE --- routing peering --- PE === MPLS === PE --- routing peering --- CE
```

### Layer 2 MPLS VPN

In a Layer 2 MPLS VPN, the provider network is transparent to the customer. CE routers can behave as if they are directly connected and can form routing peerings with each other.

---

## Internet Access Technologies

### DSL

**DSL (Digital Subscriber Line)** provides Internet access over telephone lines.

A **modem** — **modulator-demodulator** — converts data into a form suitable for transmission over the phone line.

### Cable Internet

Cable Internet uses **CATV (Cable Television)** infrastructure. A cable modem converts data into a form suitable for the CATV network.

---

## Redundant Internet Connections

| Design | Connections |
| --- | --- |
| **Single homed** | 1 connection to 1 ISP |
| **Dual homed** | 2 connections to 1 ISP |
| **Multihomed** | 1 connection to each of 2 ISPs |
| **Dual multihomed** | 2 connections to each of 2 ISPs |

---

## Internet VPNs

Private WAN services provide traffic separation through dedicated links or provider mechanisms. The public Internet does not provide this security by default, so **VPNs (Virtual Private Networks)** can be used to secure communication.

Two major forms are:

- **site-to-site VPNs**, typically using **IPsec**
- **remote-access VPNs**, typically using **TLS**

---

## Site-to-Site VPNs

A **site-to-site VPN** permanently connects two sites across the Internet. The VPN tunnel exists between the tunnel endpoints, such as the Internet-facing routers or firewalls.

With IPsec:

```text
Original IP packet
      |
    encrypt
      |
VPN header + new IP header
      |
   Internet
      |
    decrypt
      |
Original IP packet
```

<br>
**IPsec** encrypts the original packet before sending it through the tunnel.

Standard IPsec supports unicast traffic but does **not** support broadcast or multicast traffic directly.

---

## GRE over IPsec

**GRE (Generic Routing Encapsulation)** can tunnel many Layer 3 protocols and supports broadcast and multicast traffic, but GRE does **not** encrypt traffic.

**GRE over IPsec** combines GRE's flexibility with IPsec encryption.

### GRE Tunnel Configuration (Not an Exam Topic)

```text
R1(config)# interface tunnel NUMBER
R1(config-if)# tunnel source INTERFACE-ID             ! local WAN interface
R1(config-if)# tunnel destination REMOTE-WAN-IP       ! other router's WAN IP
R1(config-if)# ip address IP-ADDRESS SUBNET-MASK      ! tunnel's own subnet
```

- The tunnel stays **up/down** until the router has a **route to the tunnel destination** (e.g. a default route toward the ISP). Both routers need one.
- Each packet gets **two IP headers**. The inner one carries the tunnel IPs (e.g. 192.168.1.1 → 192.168.1.2). Then comes a **GRE header**. The outer one carries the WAN IPs (e.g. 100.0.0.2 → 200.0.0.2).
- The routers act as if they were directly connected. They can become **OSPF neighbors over the tunnel** and learn each other's LANs via `Tunnel0`.

---

## DMVPN

**DMVPN (Dynamic Multipoint VPN)** is a Cisco-developed solution that allows routers to dynamically create a full mesh of IPsec tunnels without manually configuring every tunnel.

Spoke routers can initially connect to a hub and then dynamically establish direct spoke-to-spoke tunnels when needed.

---

## Remote-Access VPNs

A **remote-access VPN** provides secure, on-demand access for an individual end device such as a laptop or phone.

Remote-access VPNs typically use **TLS (Transport Layer Security)**. TLS was formerly known as **SSL (Secure Sockets Layer)**.

VPN client software establishes a secure tunnel to a company router or firewall so the remote device can access internal resources.

---

## Site-to-Site vs Remote Access

| Feature | Site-to-Site | Remote Access |
| --- | --- | --- |
| Typical protocol | **IPsec** | **TLS** |
| Connects | Entire sites | Individual end device |
| Typical use | Permanent inter-site connectivity | On-demand employee access |
