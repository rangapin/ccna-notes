# CCNA — Day 59: Intro to Network Automation

## Why Network Automation Is Used

Traditional network management often requires engineers to connect to devices individually and enter configurations through the CLI. This approach becomes slow and error-prone as the network grows.

Network automation can:

- reduce human error such as configuration typos
- perform repetitive tasks much faster
- make large networks easier to scale
- enforce standard configurations and reduce configuration drift
- improve consistency across devices
- reduce operational effort and cost

Automation can be implemented with tools and technologies such as **Python scripts, SDN, Ansible, and Puppet**.

---

## Logical Planes of Network Functions

Network-device functions can be divided into three logical planes:

| Plane | Main purpose | Examples |
| --- | --- | --- |
| **Data plane** | Forwards user traffic | Layer 2/3 forwarding, NAT, ACL forwarding/drop decisions |
| **Control plane** | Builds information that controls forwarding | OSPF, STP, ARP, routing/MAC information |
| **Management plane** | Manages and monitors the device | SSH, Telnet, Syslog, SNMP, NTP |

---

## Data Plane

The **data plane**, also called the **forwarding plane**, contains the functions directly involved in forwarding user traffic from one interface to another.

Examples include:

- looking up a destination in the routing or MAC address table
- forwarding or flooding a frame
- adding or removing 802.1Q VLAN tags
- changing addresses with NAT
- forwarding or discarding traffic because of an ACL or port-security decision

### One failed uplink, three planes

| Event | Plane |
| --- | --- |
| OSPF calculates a replacement path and the router updates its forwarding information. | Control |
| The next user packet leaves through the new interface. | Data |
| A Syslog message reports the failure and an engineer checks the route over SSH. | Management |

The **management** session lets the engineer inspect the route. The **control** plane chose it.

---

## Control Plane

The **control plane** contains functions that build information used by the data plane and influence its forwarding decisions.

Examples:

- **OSPF** builds routing information.
- **STP** determines which switch ports should forward or block.
- **ARP** builds mappings between IP addresses and MAC addresses.

```text
Control plane
     |
     | builds / influences
     v
Routing table, MAC table, ARP table, STP state
     |
     v
Data-plane forwarding decisions
```

<br>
In traditional networking, each device has its own control plane, so the control plane is **distributed** throughout the network.

---

## Management Plane

The **management plane** contains protocols used to configure, monitor, and maintain devices. Unlike the control plane, it does not directly determine how normal user traffic is forwarded.

Examples include:

- **SSH / Telnet** — remote CLI management
- **Syslog** — event logging
- **SNMP** — device monitoring
- **NTP** — time synchronization

---

## Hardware Forwarding

Control-plane and management-plane operations are normally processed by the device's **CPU**.

High-speed data-plane forwarding is typically performed by specialized hardware called an **ASIC (Application-Specific Integrated Circuit)**.

Switching and routing tables can be stored in high-speed memory such as **TCAM (Ternary Content-Addressable Memory)**.

The MAC address table is also commonly called the **CAM table**.

```text
Traffic destined to the device
        -> CPU

Transit user traffic
        -> ASIC / hardware forwarding
```

---

## Software-Defined Networking

**SDN** stands for **Software-Defined Networking**.

SDN centralizes control-plane functions into an application called a **controller**, instead of requiring every device to make all control decisions independently.

```text
                  Controller
                Control plane
                     |
              Southbound Interface
                     |
             +-------+-------+
             |               |
            R1              R2
         Data plane      Data plane
```

<br>
The amount of control-plane functionality centralized in the controller depends on the SDN implementation.

SDN can also be described as **controller-based networking** or **software-defined architecture**.

---

## Southbound Interface

The **SBI (Southbound Interface)** is used between the SDN controller and the network devices it controls.

It commonly includes a communication protocol and an **API (Application Programming Interface)** so the controller can retrieve information and program the devices.

Examples of southbound technologies include:

- OpenFlow
- Cisco OpFlex
- Cisco onePK
- NETCONF

---

## Northbound Interface

The **NBI (Northbound Interface)** allows applications and scripts to communicate with the SDN controller.

**Example:** a dashboard requests interface status through the controller’s **northbound REST API**. The controller gathers device information through its **southbound interface** and returns structured data such as JSON to the dashboard.

The direction is named relative to the controller. A response travelling back to the application still uses the northbound API.

---

## Artificial Intelligence and Machine Learning

**AI (Artificial Intelligence)** uses computers to simulate intelligence and perform behaviors normally associated with human intelligence.

**ML (Machine Learning)** is a subset of AI that allows computers to learn from data and improve without being explicitly programmed for every decision.

### Machine-learning approaches

| Type | How it learns |
| --- | --- |
| **Supervised learning** | Trains on labeled data |
| **Unsupervised learning** | Trains on unlabeled data to identify patterns or groupings |
| **Reinforcement learning** | Learns through rewards and penalties while interacting with an environment |
| **Deep learning** | Uses artificial neural networks to learn from large and complex datasets |

> **Memory aid:** **Labels, patterns, rewards** — supervised, unsupervised, reinforcement. Deep learning describes the neural network approach and can overlap with these.

---

## Predictive and Generative AI

**Predictive AI** analyzes historical data to forecast future outcomes, trends, or events.

**Generative AI** learns patterns in existing data and creates new content such as text, images, or audio.

In networking, predictive techniques can be used to anticipate problems such as performance degradation or hardware failures, while generative systems can assist with tasks such as interpreting data or creating configuration-related content.

---

## AI in Cisco Catalyst Center

Cisco Catalyst Center includes several AI-assisted capabilities:

| Feature | Function |
| --- | --- |
| **AI Network Analytics** | Establishes network baselines and provides optimization recommendations |
| **Machine Reasoning Engine (MRE)** | Performs root-cause analysis and recommends or takes corrective actions |
| **AI Endpoint Analytics** | Identifies and classifies endpoints connected to the network |
| **AI-enhanced RRM** | Optimizes wireless performance by adjusting radio settings |

**RRM** stands for **Radio Resource Management**.
