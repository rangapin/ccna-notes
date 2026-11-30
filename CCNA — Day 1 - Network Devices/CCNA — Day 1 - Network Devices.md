# CCNA — Day 1: Network Devices

## What Is a Network?

A **computer network** is a digital telecommunications network which allows **nodes** to share resources.

A **node** is a device that participates in the network. Two PCs connected by a single cable form a simple network because they can communicate and share resources.

Common network nodes include **clients, servers, switches, routers, and firewalls**. Clients and servers are also known as **end hosts** or **endpoints**.

---

## Clients and Servers

A **client** is a device that accesses a service made available by a server.

A **server** is a device that provides functions or services for clients.

The role depends on what the device is doing. The same device can be a client in one situation and a server in another.

```text
PC1                              PC2
Client                           Server

        Request a resource
------------------------------->

         Send the resource
<-------------------------------
```

<br>
PC1 is the **client** because it requests the service. PC2 is the **server** because it provides the service.

A cloud in a network diagram often represents the **Internet**, or another part of the network whose internal details are not relevant to the diagram.

---

## Switches and LANs

End hosts are usually not connected directly to every other host. Their connections are aggregated through a **switch**.

A **LAN** is a **Local Area Network**. Devices connected to the same switch can be part of the same LAN.

```text
PC1 ----\
         \
PC2 ----- SW1
         /
Printer -/
```

<br>
A switch:

- has many network **interfaces**, or **ports**, for end hosts to connect to, usually **24 or more**
- provides connectivity between hosts within the **same LAN**
- does not provide connectivity between separate LANs or over the Internet

Cisco **Catalyst** devices are switches. Examples include the **Catalyst 9200** and **Catalyst 3650**.

---

## Routers

A **router** provides connectivity **between different networks**.

Routers normally have fewer network interfaces than switches. They connect separate LANs and are used to send data over the Internet.

```text
New York LAN                              Tokyo LAN

PC1                                         SRV1
 |                                            |
SW1 ---- R1 -------- Internet -------- R2 ---- SW2
```

<br>
Cisco **ISR** devices are routers. Examples include the **ISR 900**, **ISR 1000**, and **ISR 4000**.

---

## Switches vs Routers

| | Switch | Router |
| --- | --- | --- |
| Main role | Connects hosts within the same LAN | Connects different networks |
| Interfaces | Usually many | Usually fewer |
| Internet connectivity | Does not provide it by itself | Used to send data over the Internet |
| Cisco family | Catalyst | ISR |

---

## Firewalls

A **firewall** monitors and controls network traffic based on configured rules. Traffic can be permitted or denied according to those rules.

```text
Internal Network ---- Firewall ---- Internet
                         |
                    Allow / Deny
                  configured traffic
```

<br>
A firewall can be placed **inside** or **outside** the network relative to a router.

| Type | Function |
| --- | --- |
| **Network firewall** | Hardware device that filters traffic between networks |
| **Host-based firewall** | Software application that filters traffic entering and exiting an individual host |

<br>
A **next-generation firewall (NGFW)** combines traditional firewall functions with more advanced filtering capabilities.

Cisco firewall families include **ASA (Adaptive Security Appliance)** and **Firepower**. Examples include the **ASA 5500-X** and **Firepower 2100**.
