# CCNA — Day 1: Network Devices

A **network** connects devices so they can communicate and share resources.

Each participating device is a **node**.

Even two PCs connected by a single cable form a network.

## Clients and servers

A **client** requests a service.

A **server** provides it.

Both are **end hosts**, also called **endpoints**.

```text
PC1 (client)  ── request a file ──→  PC2 (server)
              ←──── send file ─────
```

The role depends on the exchange.

If PC2 requests a file from PC1, their roles reverse.

## Switches and routers

A **LAN (Local Area Network)** connects devices in a local area.

A switch connects hosts within a LAN so each host doesn’t need a direct cable to every other host.

```text
New York LAN                                  Tokyo LAN
PC1 ─────┐
         SW1 ── R1 ── Internet ── R2 ── SW2 ── Server
Printer ─┘
```

| | Layer 2 switch | Router |
| --- | --- | --- |
| Connects | Hosts within the same LAN | Different networks |
| Interfaces (ports) | Often 24 or more | Usually fewer |
| Cisco examples | Catalyst 9200, 3650 | ISR 900, 1000, 4000 |

**PC1 → printer:** SW1 can deliver the traffic locally.

**PC1 → Tokyo server:** R1 forwards traffic beyond the local network.

A cloud in a diagram often represents the Internet or a network whose internal details aren’t shown.

## Firewalls

A **firewall** checks traffic against configured rules to decide what to permit or deny.

| Type | What it protects |
| --- | --- |
| Network firewall | Filters traffic between networks. It can sit on either side of a router. |
| Host-based firewall | Software that filters traffic entering or leaving one device. |

A **next-generation firewall (NGFW)** adds more advanced filtering to traditional firewall functions.

Cisco examples include the **ASA (Adaptive Security Appliance) 5500-X** and **Firepower 2100**.

## Quick self-check

PC1 shares a file with a colleague on the same LAN. Which PC is the server, and does the transfer need a router?

<details>
<summary>Show answer</summary>

PC1 is the server because it provides the file. The switch can deliver it locally. If the colleague shares a file back, the roles reverse.

</details>
