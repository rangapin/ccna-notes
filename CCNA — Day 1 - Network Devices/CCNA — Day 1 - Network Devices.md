# Network Devices

A **computer network** is a digital telecommunications network that allows connected devices to share resources and exchange data.

A **node** is a device connected to a network. Two computers connected by a cable form a simple network.

## 1. Clients and Servers

Clients and servers are also known as **end hosts** or **endpoints**.

**Client:** A device that accesses a service made available by a server.

**Server:** A device that provides functions or services to clients.

A device can function as both a client and a server. Its role depends on whether it is accessing or providing a service.

For example, your computer acts as a client when streaming a video from a YouTube server. When sharing a file with another computer, it can act as a server.

## 2. Switches

A **Local Area Network (LAN)** is a network covering a limited area, such as a home or office.

**Switch:** A network device that connects hosts and forwards traffic within a LAN.

- Switches typically have many network interfaces (ports), commonly 24 or 48.
- They allow connected devices, such as computers, servers and printers, to communicate.
- A Layer 2 switch forwards traffic within a LAN rather than between different networks.

An office with 30 wired computers needs at least 30 available switch ports, plus any ports required for uplinks.

Cisco enterprise switches include the **Catalyst 9200 and 3650** series.

## 3. Routers

**Router:** A network device that connects different networks and forwards traffic between them.

- Routers provide connectivity between LANs.
- They are used to forward traffic across the Internet.
- They typically have fewer physical interfaces than access switches.

Cisco **Integrated Services Router (ISR)** families include the 900, 1000 and 4000 series.

### Switches and routers working together

<!-- DIAGRAM: Compact topology showing PC1 and PC2 connected to SW1, then R1, Internet cloud, R2, SW2 and SRV1. Reuse existing device icons. -->

When PC1 communicates with PC2 on the same LAN, traffic passes through SW1.

When PC1 communicates with SRV1 on a different network, traffic passes through SW1, R1, the Internet, R2 and SW2.

The switch provides local connectivity; the router provides connectivity between networks.

A **cloud** symbol in a network diagram represents the Internet or a network whose internal details are not shown.

## 4. Firewalls

**Firewall:** A device or software that monitors and controls network traffic based on configured security rules.

A firewall determines which traffic is permitted and which traffic is denied.

### Network firewalls

A **network firewall** filters traffic passing between networks.

It can be placed before or after a router, or in both locations, depending on the network design.

For example, a firewall can permit an employee's connection to an Internet server and the corresponding return traffic while blocking unauthorised incoming connections.

### Host-based firewalls

A **host-based firewall** is software that filters traffic entering and leaving an individual host, such as a computer.

It provides an additional layer of protection, including against traffic from other devices on the same LAN that does not pass through the network firewall.

### Next-generation firewalls

A **Next-Generation Firewall (NGFW)** combines traditional firewall capabilities with more advanced traffic inspection and filtering features.

These can include an **Intrusion Prevention System (IPS)**, which detects and blocks malicious network traffic.

Cisco firewall families include the **Adaptive Security Appliance (ASA) 5500-X** and **Firepower 2100** series.
