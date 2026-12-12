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

The address fields can represent different roles depending on how the frame is forwarded.

| Address | Meaning |
| --- | --- |
| **SA** — Source Address | Original sender |
| **DA** — Destination Address | Final destination |
| **TA** — Transmitter Address | Device transmitting this wireless frame |
| **RA** — Receiver Address | Device receiving this wireless frame |

> **Memory aid:** **SA/DA** follow the original sender and final destination. **TA/RA** follow the radios transmitting and receiving this wireless hop.

**Sequence Control** helps identify fragments and duplicate frames.

**HT Control** supports high-throughput operation beginning with 802.11n.

**FCS (Frame Check Sequence)** detects transmission errors.

## 802.11 Frame Types

| Type | Purpose | Examples |
| --- | --- | --- |
| **Management** | Establish and maintain wireless relationships | Beacon, probe, authentication, association |
| **Control** | Coordinate access to the wireless medium | RTS, CTS, ACK |
| **Data** | Carry user traffic | Application data |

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

## Authentication and Association States

| State | Authenticated? | Associated? |
| --- | --- | --- |
| 1 | No | No |
| 2 | Yes | No |
| 3 | Yes | Yes |

**Authentication** allows the client to proceed.

**Association** establishes the logical connection to the AP.

## Wireless deployment architectures

| Architecture | Who manages the AP? |
| --- | --- |
| Autonomous | Each AP is configured individually |
| Lightweight | A Wireless LAN Controller (WLC) |
| Cloud-based | A central cloud service |

## Autonomous APs

An autonomous AP is a self-contained device.

Each AP is individually configured and performs the wireless control functions itself.

```text
Client ---- Autonomous AP ---- Switch
```

An autonomous AP has its own management IP address and independently handles functions such as:

- RF management
- security
- QoS
- client authentication and association

The switch link commonly carries the wireless VLANs as a **trunk**.

This design becomes difficult to manage as the number of APs grows because configuration and monitoring are performed AP by AP.

## Lightweight APs and WLCs

A **lightweight AP** operates with a **WLC (Wireless LAN Controller)** using a **split-MAC architecture**.

### Split-MAC: who does what?

| AP: real-time functions | WLC: centralised functions |
| --- | --- |
| Send and receive radio frames | Manage radio frequencies |
| Encrypt and decrypt frames | Apply security and QoS policies |
| Send beacons and probe responses | Manage authentication, association and roaming |
| | Configure APs centrally |

```text
Client ── Lightweight AP ══ CAPWAP tunnel ══ WLC
```

The AP and WLC authenticate each other using **X.509 certificates**.

## CAPWAP

**CAPWAP** stands for **Control and Provisioning of Wireless Access Points**.

It is based on the older **LWAPP (Lightweight Access Point Protocol)**.

CAPWAP creates two tunnels between each lightweight AP and its WLC.

| Tunnel | UDP port | Encryption |
| --- | ---: | --- |
| **Control** | **5246** | Encrypted by default |
| **Data** | **5247** | Not encrypted by default; DTLS can be enabled |

> **Memory aid:** **Control comes first** — UDP **5246** for control, **5247** for data. Control is encrypted by default.

### Which switch link needs a trunk?

Follow a guest frame until it enters its wired VLAN.

| Deployment | Where client traffic enters the wired VLAN |
| --- | --- |
| Central switching | The AP tunnels the frame to the WLC. The AP can use an access port. The WLC’s switch link carries the client VLANs. |
| FlexConnect local switching | The AP forwards locally. Its switch link typically needs a trunk for multiple VLANs. |
| Autonomous AP | The AP handles forwarding itself and typically trunks multiple VLANs to the switch. |

## Lightweight AP Modes

| Mode | Purpose |
| --- | --- |
| **Local** | Default mode; serves clients through the WLC |
| **FlexConnect** | Can switch traffic locally even while connected to the WLC |
| **Sniffer** | Captures wireless traffic for analysis |
| **Monitor** | Monitors RF activity without serving clients |
| **Rogue Detector** | Helps detect unauthorized APs |
| **SE-Connect** | Spectrum analysis |
| **Bridge / Mesh** | Creates wireless bridge or mesh links |
| **Flex+Bridge** | Combines FlexConnect and bridge functions |

## Cloud-Based Wireless

In a cloud-based architecture, APs are centrally managed through a cloud service, while client data can be switched directly onto the local wired network instead of being tunneled through a central controller.

**Cisco Meraki** is an example of a cloud-managed wireless platform.

```text
           Cloud management
                 |
                 v
Client ---- AP ---- Local network
```

## WLC Deployment Options

These are approximate capacities for the examples in the notes, not universal controller limits.

| Deployment | Approximate AP capacity |
| --- | ---: |
| Centralized hardware controller | ~6000 APs |
| Virtual/cloud-based controller | ~3000 APs |
| Controller embedded in a switch | ~200 APs |
| Mobility Express controller in an AP | ~100 APs |
