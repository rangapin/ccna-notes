# Day 56 — Wireless Architectures

## 802.11 Frames and Association

| Frame type | Examples |
| --- | --- |
| Management | Beacon, probe, authentication and association |
| Control | RTS, CTS and ACK |
| Data | User traffic and related data-frame variants |

The frame includes **Frame Control**, Duration/ID, address fields, Sequence Control where applicable, a body and an FCS. Data frame addresses can include receiver, transmitter, source and destination roles. The To DS and From DS flags determine how to interpret them. A fourth address can appear when both flags are set.

A client discovers APs by listening for **beacons** (passive scanning) or sending **probe requests** (active scanning). It then exchanges 802.11 authentication and association frames. In many deployments, higher-layer identity checks and key establishment follow association.

## AP Architectures

| Deployment | Where functions run |
| --- | --- |
| Autonomous AP | Each AP handles its configuration and forwarding |
| Lightweight AP with WLC | AP handles time-sensitive radio work. The controller manages WLAN, policy and related functions. |
| Cloud-managed AP | Cloud dashboard provides central configuration and monitoring. Client forwarding depends on the design and often stays local. |

A wireless LAN controller (**WLC**) can be a dedicated appliance, virtual controller, embedded controller or AP-hosted controller. Capacity varies by platform.

## CAPWAP

**Control and Provisioning of Wireless Access Points (CAPWAP)** connects lightweight APs to their controllers.

| Channel | UDP port | Typical protection |
| --- | ---: | --- |
| Control | 5246 | DTLS |
| Data | 5247 | DTLS optional |

## Lightweight AP Modes

| Mode | Function |
| --- | --- |
| Local | Serves clients and normally tunnels their traffic to the WLC |
| FlexConnect | Supports local switching for selected WLANs, commonly at branches |
| Monitor / Rogue Detector | Scans RF or helps correlate unauthorised APs with the wired network |
| Sniffer / SE-Connect | Captures 802.11 traffic or analyses spectrum |
| Bridge / Mesh / Flex+Bridge | Extends connectivity across wireless backhaul links |
