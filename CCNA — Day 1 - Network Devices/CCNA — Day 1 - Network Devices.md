# Day 01 — Network Devices

## 1. Overview

Network devices work together to let connected devices share resources. This lesson introduces clients, servers, switches, routers, and firewalls, and explains their roles in a simple enterprise network.

## 2. Core Concepts

### Networks and End Hosts

**Computer network:** "A computer network is a digital telecommunications network which allows nodes to share resources"

The transcript initially uses "digital communications network" for this definition and later uses the wording quoted above.

Two PCs connected by a cable form a simple network. Clients, servers, switches, routers, and firewalls are examples of network nodes.

Clients and servers are also called **end hosts** or **endpoints**. A cloud in a network diagram represents the Internet, or a part of the network whose internal details are omitted.

### Clients and Servers

**Client:** "A client is a device that accesses a service made available by a server."

**Server:** "A server is a device that provides functions or services for clients."

These describe a device's role in an exchange. The same PC or smartphone can act as a client in one situation and a server in another.

For example, when PC1 requests `image.jpg` from PC2:

```text
PC1 (client)  -- request -->  PC2 (server)
PC1           <-- file ---   PC2
```

An end host is not necessarily a dedicated server appliance. A phone providing a requested file also acts as a server.

### Switches and LANs

**Switch connectivity:** "Switches provide connectivity to hosts within the same LAN, meaning Local Area Network."

A **LAN** connects devices in a local area, such as a home, an office floor, or a small office. It is a network, not a network device.

Switches aggregate connections from end hosts and forward traffic within the LAN. They typically have many **interfaces**, also called **ports**, usually `24` or more.

The lesson uses Cisco **Catalyst 9200** and **Catalyst 3650** switches. In its introductory network, switches connect hosts within each branch; routers provide connectivity between branches.

### Routers

**Router:** "A router is a device that is designed to connect and forward network traffic between multiple networks."

Routers connect LANs and forward data over the Internet. They generally have fewer interfaces than switches. Cisco examples in the lesson are the **ISR 900**, **ISR 1000**, and **ISR 4000**.

A request between the New York and Tokyo branches follows this path:

```text
PC1 -> SW1 -> R1 -> Internet -> R2 -> SW2 -> SRV1
```

The lesson shows the reply following the reverse path.

### Firewalls

**Firewall:** "Firewalls are specialty network security devices that control network traffic entering and exiting your network."

Security rules determine which traffic is permitted and which is denied. A correctly configured policy permits authorized requests and their replies while blocking unauthorized access.

A firewall can filter traffic **before the router**, **after the router**, or in both locations. Routers also provide some security features, but traffic protection is a firewall's primary role.

**Network firewall:** "Network firewalls are hardware devices that filter traffic between networks."

**Host-based firewall:** "Host-based firewalls are software applications that filter traffic entering and exiting a host machine, like a PC."

The network-firewall definition describes the appliances covered in this lesson. Each PC should also have a host-based firewall as an additional line of defense.

**Next-generation firewall:** "A next-generation firewall combines traditional firewall features with more advanced filtering functionalities."

The lesson names **IPS**, or **Intrusion Prevention System**, as an advanced capability. Its Cisco firewall examples are **ASA 5500-X** (Adaptive Security Appliance) and **Firepower 2100**.
