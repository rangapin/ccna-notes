# Wireless Architectures

## 1. 802.11 frames

Wi-Fi frames use more MAC address fields than Ethernet because traffic can pass through an AP between wireless and wired networks.

| Field | Size |
| --- | ---: |
| Frame Control | 2 bytes |
| Duration/ID | 2 bytes |
| Address 1, 2, 3 | 6 bytes each |
| Sequence Control | 2 bytes |
| Address 4 (optional) | 6 bytes |
| QoS Control (optional) | 2 bytes |
| HT Control (optional) | 4 bytes |
| Frame body | Variable |
| FCS | 4 bytes |

Frame Control includes **To DS** and **From DS** bits, which determine address roles.

| Frame category | Examples |
| --- | --- |
| Management | Beacon, probe, authentication, association |
| Control | RTS, CTS, ACK |
| Data | User traffic |

RTS (Request to Send) and CTS (Clear to Send) help avoid collisions, including the hidden-node problem.

## 2. Joining a WLAN

| Discovery | Process |
| --- | --- |
| Passive scanning | Listen for AP beacon frames |
| Active scanning | Send probe requests and receive probe responses |

A client progresses through three states:

1. Not authenticated, not associated.
2. Authenticated, not associated.
3. Authenticated and associated.

Association establishes the client's relationship with a BSS. Initial 802.11 authentication is distinct from subsequent WPA security authentication/key establishment.

## 3. AP architectures

| Architecture | Management | Client traffic |
| --- | --- | --- |
| Autonomous | Each AP configured independently | Locally switched |
| Lightweight / split-MAC | Central Wireless LAN Controller (WLC) | Usually tunneled to WLC (central switching) |
| Cloud-managed | Central cloud dashboard | Typically locally switched, e.g. Meraki |

Autonomous APs use a trunk when multiple SSIDs map to different VLANs.

A lightweight AP handles time-sensitive radio functions, while the WLC handles centralized management and other MAC functions. This division is the **split-MAC architecture**.

### CAPWAP

**Control and Provisioning of Wireless Access Points (CAPWAP)** connects lightweight APs to the WLC.

| Tunnel | UDP port | Encryption |
| --- | ---: | --- |
| Control | 5246 | DTLS protected |
| Data | 5247 | Not encrypted by default in the course architecture; optional DTLS |

A centrally switched AP typically connects to an **access port** in its management VLAN. The controller places tunneled client traffic onto the appropriate wired VLAN. The WLC's distribution ports typically use a trunk.

FlexConnect can switch client traffic locally at the AP; a trunk may then be required for multiple client VLANs.

## 4. Lightweight AP modes

| Mode | Purpose |
| --- | --- |
| Local (default) | Serves wireless clients; central switching |
| FlexConnect | Serves clients; supports local switching at remote sites |
| Monitor | Scans channels for rogue devices and interference; no client service |
| Sniffer | Captures wireless frames for external analysis |
| Rogue Detector | Monitors the wired network to help identify rogue APs |
| SE-Connect | Spectrum analysis |
| Bridge/Mesh | Wireless backhaul between locations |
| Flex + Bridge | FlexConnect plus mesh functionality |

## 5. WLC deployment models

| Model | Description |
| --- | --- |
| Appliance | Dedicated physical controller |
| Virtual | Controller hosted in a VM |
| Embedded | Controller functionality within a switch/platform |
| Mobility Express | Controller functionality within an AP |

The course's example capacities are approximately 6,000, 3,000, 200 and 100 APs respectively. Actual limits depend on controller platform, software and licensing.

Centralized management does not necessarily mean client traffic passes through the management platform itself.
