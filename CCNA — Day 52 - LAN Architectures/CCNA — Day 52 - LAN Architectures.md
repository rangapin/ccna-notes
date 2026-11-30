# CCNA — Day 52: LAN Architectures

## Common Network Topologies

A **star topology** connects multiple devices to one central device.

```text
   PC1
    |
PC2-SW-PC3
    |
   PC4
```

A **full mesh** connects every device directly to every other device.

A **partial mesh** provides some redundant interconnections, but not every device connects directly to every other device.

---

## Two-Tier Campus LAN

A traditional **two-tier campus LAN** contains:

1. **Access layer**
2. **Distribution layer**

It is also called a **collapsed-core** design because the separate core layer is omitted. The distribution layer may therefore be called the **core-distribution layer**.

### Access Layer

The access layer is where end devices connect, including PCs, printers, cameras, IP phones, and wireless APs.

Typical access-layer functions include:

- large numbers of end-host switchports
- QoS marking
- security features such as port security and DAI
- PoE for devices such as APs and IP phones

### Distribution Layer

The distribution layer:

- aggregates connections from access-layer switches
- is typically the boundary between Layer 2 and Layer 3
- connects the campus toward services such as WAN and Internet connectivity

Connections between distribution switches can be Layer 3 links, with routing protocols such as OSPF exchanging routes.

---

## Three-Tier Campus LAN

Large campus networks can add a dedicated **core layer** above the distribution layer.

```text
             Core
          /        \
   Distribution  Distribution
      /   \          /   \
   Access Access   Access Access
```

<br>
The three layers are:

| Layer | Main role |
| --- | --- |
| **Access** | Connect end hosts and apply edge services |
| **Distribution** | Aggregate access switches and provide the L2/L3 boundary |
| **Core** | Connect distribution blocks together using a high-speed Layer 3 backbone |

The core focuses on fast, resilient transport between distribution blocks rather than edge functions such as STP, endpoint security, or PoE.

---

## Spine-Leaf Architecture

**Spine-leaf** is commonly used in data centers, where large amounts of **east-west traffic** flow between servers.

Rules of the architecture:

- every **leaf** connects to every **spine**
- every **spine** connects to every **leaf**
- leaf switches do **not** connect directly to other leaf switches
- spine switches do **not** connect directly to other spine switches
- end hosts and servers connect to **leaf switches**

```text
        Spine1     Spine2
        /  | \     / |  \
       /   |  \   /  |   \
    Leaf1 Leaf2 Leaf3 Leaf4
      |     |     |     |
   Servers Servers Servers Servers
```

This design provides predictable paths and scales efficiently for data-center traffic.

---

## SOHO Networks

**SOHO** stands for **Small Office/Home Office**.

A SOHO network normally contains relatively few devices and often uses a single multipurpose **home router / wireless router**.

One device may provide several functions at once, including:

- routing
- Ethernet switching
- wireless access
- security/firewall functions
