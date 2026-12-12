# CCNA — Day 1: Network Devices

A **network** lets devices communicate and share resources. Even two PCs connected by a cable form a network. Each participating device is a **node**.

## Clients and servers

A **client** requests a service. A **server** provides it. Both are **end hosts**, also called **endpoints**.

The same device can play both roles. When you download a video from a website, your phone is the **client**. When a friend requests that video directly from your phone and you share it, your phone is the **server**.

## Switches and routers

A **LAN (Local Area Network)** connects devices in a limited area, such as an office. A switch lets each device connect to one central point instead of needing a separate cable to every other device.

```text
New York LAN                                  Tokyo LAN
PC1 ─────┐
         SW1 ── R1 ── Internet ── R2 ── SW2 ── Server
Printer ─┘
```

| What PC1 does | Where the traffic goes |
| --- | --- |
| Prints locally | SW1 forwards the traffic directly to the printer. Both devices are on the same LAN. |
| Downloads a file from Tokyo | SW1 forwards the traffic to R1 because the server is on another network. In Tokyo, R2 forwards it through SW2 to the server. |

**If R1 fails**, PC1 can still print locally. Only the trip to Tokyo needs R1.

| Device | Main job | Typical ports | Cisco examples |
| --- | --- | --- | --- |
| Layer 2 switch | Connect hosts within a LAN | Often 24 or more | Catalyst 9200, 3650 |
| Router | Connect different networks | Usually fewer | ISR 900, 1000, 4000 |

> **Memory aid:** Follow the destination. **Same LAN → switch. Different network → router. Rules about who gets through → firewall.**

A cloud in a diagram often represents the Internet or a network whose internal details aren’t shown.

## Firewalls

A **firewall** uses configured rules to permit or deny traffic. For example, the Tokyo office could allow PC1 to access its web server while blocking access to a private file server.

| Type | Which traffic can it filter? |
| --- | --- |
| Network firewall | Traffic passing through it between networks. It can sit on either side of the router. |
| Host-based firewall | Traffic entering or leaving the device running the firewall software. |

A **next-generation firewall (NGFW)** adds more advanced filtering to traditional firewall functions.

Cisco examples include the **ASA (Adaptive Security Appliance) 5500-X** and **Firepower 2100**.
