# Day 01 — Network Devices

## Computer Networks

**Computer network** — A digital telecommunications network which allows nodes to share resources.

**Node** — A device participating in a network.

**End host (endpoint)** — A device that sends or receives data, such as a PC or server.

**LAN (Local Area Network)** — A network covering a limited area, such as a home or office.

Two PCs connected by a cable can form a network without Internet access.

## Clients and Servers

| Role | Function |
| --- | --- |
| Client | Accesses a service provided by a server |
| Server | Provides a service to clients |

The same device can play either role, depending on the exchange.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Request file
    S-->>C: Send file
```

## Switches

- A **Layer 2 switch** connects devices within a LAN and forwards traffic between them.
- Access switches provide multiple **ports** for devices such as PCs, servers and printers.
- A **multilayer switch** can also route between networks.

Cisco switch examples include the Catalyst 9200 and 3650.

## Routers

A **router** forwards traffic between networks, including separate LANs and remote networks reached over the Internet.

Routers typically have fewer ports than access switches.

```mermaid
flowchart LR
    subgraph A[LAN A]
        PC1 --- SW1[Switch 1]
    end
    SW1 --- R1[Router 1]
    R1 --- Internet((Internet))
    Internet --- R2[Router 2]
    R2 --- SW2
    subgraph B[LAN B]
        SW2[Switch 2] --- PC2
    end
```

> **Key distinction** — Layer 2 switches forward traffic within a LAN. Routers forward traffic between networks.

Cisco router examples include the ISR 900, 1000 and 4000 series.

## Firewalls

A **firewall** permits or denies traffic according to configured security rules.

| Firewall type | Function |
| --- | --- |
| Network firewall | Filters traffic between networks |
| Host-based firewall | Filters traffic entering or leaving an individual host |
| Next-generation firewall (NGFW) | Adds advanced filtering, such as an **intrusion prevention system (IPS)** |

A network firewall can sit on either side of an edge router.

Cisco firewall examples include the ASA 5500-X and Firepower 2100 series.
