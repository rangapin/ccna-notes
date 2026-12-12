# CCNA — Day 62: Software-Defined Networking

## SDN Architecture

Software-defined networking separates network functions into layers and allows software to centrally control and automate network behavior.

A common SDN architecture has three layers:

| Layer | Contains |
| --- | --- |
| **Application layer** | Applications and scripts that interact with the controller |
| **Control layer** | SDN controller |
| **Infrastructure layer** | Physical and virtual network devices |

```text
Application Layer
Apps / Scripts
      |
 Northbound API
      |
Control Layer
SDN Controller
      |
 Southbound Interface
      |
Infrastructure Layer
Network Devices
```

---

## Cisco SDN Solutions

Cisco uses different SDN platforms for different parts of the network:

| Environment | Cisco solution |
| --- | --- |
| Campus LAN | **SD-Access** |
| Data center | **ACI** |
| WAN | **SD-WAN** |

**Cisco DNA** stands for **Digital Network Architecture**.

**Cisco ACI** stands for **Application-Centric Infrastructure**.

---

## Cisco SD-Access

**Cisco SD-Access** is Cisco's SDN solution for automating campus LANs.

Cisco DNA Center acts as the controller in an SD-Access deployment and can centrally manage configuration, policy, software versions, and monitoring.

SD-Access separates the network into an **underlay** and an **overlay**.

---

## Underlay, Overlay, and Fabric

The **underlay** is the physical network of devices and connections that provides IP connectivity.

The **overlay** is the virtual network built on top of the underlay.

The **fabric** is the combination of the underlay and overlay.

```text
        Overlay
   VXLAN virtual tunnels
  ========================
   SW1                SW2
     \                /
      \   Underlay   /
       Physical IP network

Underlay + Overlay = Fabric
```

<br>
SD-Access uses **VXLAN (Virtual Extensible LAN)** tunnels for its overlay.

---

## SD-Access Switch Roles

SD-Access defines three important switch roles:

| Role | Function |
| --- | --- |
| **Edge node** | Connects end hosts to the fabric |
| **Border node** | Connects the SD-Access domain to external networks such as the WAN |
| **Control node** | Uses LISP for control-plane functions and endpoint-location information |

---

## SD-Access Underlay

The underlay exists to provide reliable IP connectivity for the overlay's VXLAN tunnels.

A new **greenfield** deployment can be configured with an optimized underlay in which:

- switches operate at Layer 3
- links between switches are routed links
- **IS-IS** is used as the routing protocol
- STP is not required between the Layer 3 links
- edge nodes can act as the default gateways for connected endpoints

A **brownfield** deployment adds SD-Access to an existing compatible network. The existing underlay does not necessarily have to be rebuilt by the controller.

---

## SD-Access Overlay

Three technologies provide key functions in the SD-Access overlay:

| Function | Technology |
| --- | --- |
| **Control plane** | **LISP** |
| **Data plane** | **VXLAN** |
| **Policy control** | **Cisco TrustSec** |

> **Memory aid:** **LISP locates, VXLAN carries, TrustSec controls access.**

**LISP** stands for **Locator ID Separation Protocol**. It maps endpoint identifiers to routing locators so the fabric can determine where an endpoint is reachable.

**VXLAN** carries traffic between fabric nodes. **CTS (Cisco TrustSec)** applies group-based access policy.

### Follow a packet between two edge nodes

1. A laptop sends traffic to a printer on another edge node. If the mapping isn’t cached, the ingress edge uses **LISP** to find the printer’s edge node through the control plane.
2. The ingress edge wraps the frame in **VXLAN**. The routed underlay forwards it to the remote edge.
3. The remote edge removes the encapsulation and delivers the frame if policy permits.

The control node supplies location information. A **border node** is needed when traffic leaves the fabric, for example to reach the WAN.

---

## Cisco DNA Center

Cisco DNA Center can serve two major roles:

- the SDN controller in an SD-Access network
- a centralized network-management platform in a traditional network

It provides a **REST API** for applications and scripts.

Its southbound communications can use protocols such as **NETCONF** and **RESTCONF**, as well as traditional management protocols such as SSH, Telnet, and SNMP.

---

## Intent-Based Networking

**IBN** stands for **Intent-Based Networking**.

Instead of manually configuring each device, the administrator defines the desired network behavior or policy. The controller then determines and applies the device-level configurations needed to implement that intent.

```text
Administrator intent
        |
        v
   DNA Center
        |
  Device-specific
 configurations
        |
        v
 Network devices
```

<br>
Centralized management can reduce manual configuration, improve policy consistency, automate software management, and speed up deployment of new devices.
