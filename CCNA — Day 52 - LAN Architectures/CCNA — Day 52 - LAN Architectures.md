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

## Two-Tier Campus LAN

In a **two-tier** campus, the distribution switches also handle the core’s job of interconnecting access blocks. This combined layer is the **collapsed core**. A larger campus can add a dedicated core to connect several distribution blocks.

```text
       Core-distribution
          /         \
       Access      Access
         |            |
      End hosts    End hosts
```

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

## Three-Tier Campus LAN

Large campus networks can add a dedicated **core layer** above the distribution layer.

```text
             Core
          /        \
   Distribution  Distribution
      /   \          /   \
   Access Access   Access Access
```

The three layers are:

| Layer | Main role |
| --- | --- |
| **Access** | Connect end hosts and apply edge services |
| **Distribution** | Aggregate access switches and provide the L2/L3 boundary |
| **Core** | Connect distribution blocks together using a high-speed Layer 3 backbone |

> **Memory aid:** **Access connects hosts. Distribution connects access switches. Core connects distribution blocks.** In two tiers, the last two jobs combine.

The core focuses on fast, resilient transport between distribution blocks rather than edge functions such as STP, endpoint security, or PoE.

## Spine-Leaf Architecture

**Spine-leaf** is commonly used in data centers, where large amounts of **east-west traffic** flow between servers.

Servers connect to **leaves**.

Every leaf connects to **every spine**.

There are no direct leaf-to-leaf or spine-to-spine links in this design.

### Trace a path between servers

```text
                       ┌─ Spine 1 ─┐
Server A ── Leaf 1 ────┤           ├──── Leaf 2 ── Server B
                       └─ Spine 2 ─┘
```

**Count the links:** four leaves and two spines need 4 × 2 = **8 uplinks**. A fifth leaf needs two more uplinks. Traffic between different leaves still crosses one spine. Two servers on the same leaf can communicate locally.

## SOHO Networks

**SOHO** stands for **Small Office/Home Office**.

A SOHO network normally contains relatively few devices and often uses a single multipurpose **home router / wireless router**.

One device may provide several functions at once, including:

- routing
- Ethernet switching
- wireless access
- security/firewall functions
