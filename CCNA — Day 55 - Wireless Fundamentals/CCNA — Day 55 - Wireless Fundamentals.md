# CCNA — Day 55: Wireless Fundamentals

## Wireless LANs

Wireless LANs are defined by the **IEEE 802.11** family of standards. The **Wi-Fi Alliance** certifies wireless products for interoperability and markets standards using names such as **Wi-Fi 4, Wi-Fi 5, and Wi-Fi 6**.

Wireless communication is **half-duplex**. A device cannot transmit and receive on the same channel at the same time.

Wi-Fi uses **CSMA/CA (Carrier-Sense Multiple Access with Collision Avoidance)** to reduce the chance of collisions on the shared wireless medium.

---

## Radio Frequency

Wireless LANs use radio-frequency electromagnetic waves. Important characteristics include:

- **Amplitude:** the strength of the signal.
- **Frequency:** the number of cycles per second, measured in **hertz (Hz)**.
- **Period:** the time required to complete one cycle.

Frequency units:

```text
1 kHz = 1,000 Hz
1 MHz = 1,000,000 Hz
1 GHz = 1,000,000,000 Hz
1 THz = 1,000,000,000,000 Hz
```

The radio-frequency spectrum spans roughly **30 Hz to 300 GHz**.

---

## Wireless Signal Behavior

Wireless signals can change as they travel through an environment.

| Behavior | Description |
| --- | --- |
| **Absorption** | Signal energy is absorbed by a material |
| **Reflection** | Signal bounces off a surface |
| **Refraction** | Signal changes direction as it passes through materials of different densities |
| **Diffraction** | Signal bends around an obstacle |
| **Scattering** | Signal is dispersed in multiple directions by small or irregular objects |

These effects influence signal strength and coverage.

---

## 2.4 GHz and 5 GHz Bands

The main Wi-Fi frequency ranges are approximately:

```text
2.4 GHz band: 2.400 – 2.4835 GHz
5 GHz band:   5.150 – 5.825 GHz
```

Wi-Fi 6 can also operate in the **6 GHz** band where supported.

The **2.4 GHz** band generally provides longer range and better penetration through obstacles, but it is more susceptible to interference and has fewer non-overlapping channels.

The **5 GHz** band generally provides shorter range and weaker penetration but offers more non-overlapping channels and less interference.

---

## 2.4 GHz Channels

2.4 GHz Wi-Fi channels are approximately **22 MHz wide**, so adjacent channels overlap.

The standard non-overlapping channel plan is:

```text
Channel 1        Channel 6        Channel 11
```

Using channels **1, 6, and 11** allows neighboring APs to operate without overlapping each other's channels.

The 5 GHz band provides many more non-overlapping channels.

---

## Common 802.11 Standards

| Standard | Band | Maximum data rate | Wi-Fi generation |
| --- | --- | ---: | --- |
| **802.11** | 2.4 GHz | 2 Mbps | — |
| **802.11b** | 2.4 GHz | 11 Mbps | — |
| **802.11a** | 5 GHz | 54 Mbps | — |
| **802.11g** | 2.4 GHz | 54 Mbps | — |
| **802.11n** | 2.4 / 5 GHz | 600 Mbps | Wi-Fi 4 |
| **802.11ac** | 5 GHz | 6.93 Gbps | Wi-Fi 5 |
| **802.11ax** | 2.4 / 5 / 6 GHz | About 4× 802.11ac | Wi-Fi 6 |

---

## Service Set Identifiers

**SSID** stands for **Service Set Identifier**. It is the human-readable name that identifies a wireless service set. An SSID does **not** have to be globally unique.

---

## IBSS — Ad Hoc Wireless

An **IBSS (Independent Basic Service Set)** allows wireless devices to communicate directly without an access point.

```text
Client A  <------>  Client B
       no access point
```

<br>
This is also called an **ad hoc** wireless network.

---

## BSS — Infrastructure Wireless

A **BSS (Basic Service Set)** uses an **AP (Access Point)** to connect wireless clients.

```text
Client A ----\
              AP ---- Distribution System
Client B ----/
```

<br>
Wireless clients are called **stations**. In a BSS, stations communicate through the AP rather than directly with each other.

The **BSSID (Basic Service Set Identifier)** identifies the BSS and is based on the AP radio's MAC address.

The physical area covered by a BSS is the **BSA (Basic Service Area)**.

The **DS (Distribution System)** is the upstream network that connects the AP to the rest of the network.

---

## ESS — Multiple APs

An **ESS (Extended Service Set)** combines multiple BSSs using the same **SSID (Service Set Identifier)**.

```text
       BSS 1                         BSS 2

Clients ---- AP1 ---- DS ---- AP2 ---- Clients
             \_______ same SSID ______/
```

<br>
Each BSS has its own BSSID, while the APs advertise the same SSID so clients can **roam** between them.

Neighboring BSAs should typically overlap by about **10–15%** to support smooth roaming, and neighboring APs should use different non-overlapping channels.

---

## Mesh BSS

A **MBSS (Mesh Basic Service Set)** uses wireless links between APs.

- A **RAP (Root Access Point)** connects the mesh to the wired network.
- A **MAP (Mesh Access Point)** reaches the network through wireless mesh links.

```text
Wired network ---- RAP ~~~~~ MAP ~~~~~ MAP
```

---

## Multiple SSIDs and VLANs

An AP can advertise multiple SSIDs. Each SSID can be mapped to a different VLAN so different wireless networks remain logically separated.

```text
SSID: Internal ---- VLAN 10
SSID: Guest ------- VLAN 20
```

In an autonomous AP deployment, the switch connection can carry multiple VLANs using a trunk.

Other AP operating roles include **repeater**, **workgroup bridge (WGB)**, and **outdoor bridge**.
