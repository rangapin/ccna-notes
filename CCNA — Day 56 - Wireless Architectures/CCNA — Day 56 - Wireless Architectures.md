# CCNA — Day 56: Wireless Architectures

## 802.11 Frame Structure

An 802.11 wireless frame can contain the following fields:

| Field | Size |
| --- | ---: |
| Frame Control | 2 bytes |
| Duration / ID | 2 bytes |
| Address 1 | 6 bytes |
| Address 2 | 6 bytes |
| Address 3 | 6 bytes |
| Sequence Control | 2 bytes |
| Address 4 | 6 bytes |
| QoS Control | 2 bytes |
| HT Control | 4 bytes |
| Frame Body | Variable |
| FCS | 4 bytes |

The **Frame Control** field identifies the frame type and subtype.

The address fields can represent different combinations of **DA (Destination Address)**, **SA (Source Address)**, **RA (Receiver Address)**, and **TA (Transmitter Address)** depending on how the frame is being forwarded.

**Sequence Control** helps identify fragments and duplicate frames. **HT Control** was added for high-throughput operation beginning with 802.11n. The **FCS (Frame Check Sequence)** detects transmission errors.

---

## 802.11 Frame Types

Wireless frames are grouped into three main categories:

| Type | Examples |
| --- | --- |
| **Management** | Beacon, probe, authentication, association |
| **Control** | RTS, CTS, ACK |
| **Data** | Carries user data |

Management frames establish and maintain wireless relationships. Control frames help coordinate access to the wireless medium. Data frames carry application traffic.

---

## Discovering a Wireless Network

A client can discover APs using **passive scanning** or **active scanning**.

### Passive scanning

The client listens for periodic **beacon** frames sent by APs.

```text
AP ---- Beacon ----> Client
```

### Active scanning

The client sends a **probe request**, and an AP responds with a **probe response**.

```text
Client ---- Probe Request ----> AP
Client <--- Probe Response ---- AP
```

---

## Authentication and Association States

A wireless client progresses through three basic connection states:

```text
State 1
Not authenticated
Not associated
      |
      v
State 2
Authenticated
Not associated
      |
      v
State 3
Authenticated
Associated
```

<br>
Authentication establishes the client's identity or permission to continue. Association creates the logical connection between the client and AP.

---

## Wireless Deployment Architectures

Three common wireless AP architectures are:

1. **Autonomous AP**
2. **Lightweight AP**
3. **Cloud-based AP**

---

## Autonomous APs

An autonomous AP is a self-contained device. Each AP is individually configured and performs the wireless control functions itself.

```text
Client ---- Autonomous AP ---- Switch
```

<br>
An autonomous AP has its own management IP address and independently handles functions such as:

- RF management
- security
- QoS
- client authentication and association

The switch link commonly carries the wireless VLANs as a **trunk**.

This design becomes difficult to manage as the number of APs grows because configuration and monitoring are performed AP by AP.

---

## Lightweight APs and WLCs

A **lightweight AP** operates with a **WLC (Wireless LAN Controller)** using a **split-MAC architecture**.

Real-time functions remain on the AP, including:

- transmitting and receiving RF frames
- encryption/decryption
- sending beacons and probe responses

Centralized functions are handled by the WLC, including:

- RF management
- security and QoS policies
- client authentication
- association and roaming
- centralized AP configuration

```text
Clients
   |
Lightweight AP
   |
CAPWAP tunnel
   |
  WLC
```

<br>
The AP and WLC authenticate each other using **X.509 certificates**.

---

## CAPWAP

**CAPWAP** stands for **Control and Provisioning of Wireless Access Points**. It is based on the older **LWAPP (Lightweight Access Point Protocol)**.

CAPWAP creates two tunnels between each lightweight AP and its WLC.

| Tunnel | UDP port | Encryption |
| --- | ---: | --- |
| **Control** | **5246** | Encrypted by default |
| **Data** | **5247** | Not encrypted by default; DTLS can be enabled |

Because client traffic is tunneled to the WLC, a lightweight AP normally connects to the switch through an **access port**, not a trunk port.

---

## Lightweight AP Modes

| Mode | Purpose |
| --- | --- |
| **Local** | Default mode; serves clients through the WLC |
| **FlexConnect** | Can locally switch traffic if the WLC connection is unavailable |
| **Sniffer** | Captures wireless traffic for analysis |
| **Monitor** | Monitors RF activity without serving clients |
| **Rogue Detector** | Helps detect unauthorized APs |
| **SE-Connect** | Spectrum analysis |
| **Bridge / Mesh** | Creates wireless bridge or mesh links |
| **Flex+Bridge** | Combines FlexConnect and bridge functions |

---

## Cloud-Based Wireless

In a cloud-based architecture, APs are centrally managed through a cloud service, while client data can be switched directly onto the local wired network instead of being tunneled through a central controller.

**Cisco Meraki** is an example of a cloud-managed wireless platform.

```text
           Cloud management
                 |
                 v
Client ---- AP ---- Local network
```

---

## WLC Deployment Options

WLCs can be deployed in several forms with different scales.

| Deployment | Approximate AP capacity |
| --- | ---: |
| Centralized hardware controller | ~6000 APs |
| Virtual/cloud-based controller | ~3000 APs |
| Controller embedded in a switch | ~200 APs |
| Mobility Express controller in an AP | ~100 APs |
