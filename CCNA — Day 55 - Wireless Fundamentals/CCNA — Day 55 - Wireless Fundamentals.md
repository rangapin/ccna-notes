# CCNA — Day 55: Wireless Fundamentals

## Wireless LANs

Wireless LANs are defined by the **IEEE 802.11** family of standards.

The **Wi-Fi Alliance** certifies wireless products for interoperability and markets standards using names such as **Wi-Fi 4, Wi-Fi 5, and Wi-Fi 6**.

Wireless communication is **half-duplex**.

A device cannot transmit and receive on the same channel at the same time.

Wi-Fi uses **CSMA/CA (Carrier-Sense Multiple Access with Collision Avoidance)** to reduce the chance of collisions on the shared wireless medium.

## Radio Frequency

Wireless LANs use radio-frequency electromagnetic waves.

Important characteristics include:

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

## 2.4 GHz and 5 GHz Bands

| Feature | 2.4 GHz | 5 GHz |
| --- | --- | --- |
| Approximate range in the notes | 2.400–2.4835 GHz | 5.150–5.825 GHz |
| Coverage | Longer range | Shorter range |
| Penetration through obstacles | Better | Weaker |
| Interference | Generally more | Generally less |
| Non-overlapping channels | Fewer | More |

## 2.4 GHz channels

Adjacent channels overlap in the lesson’s approximately **22 MHz** channel example.

Use **1, 6 and 11** for three neighbouring access points (APs) to avoid overlapping channels.

```text
AP 1             AP 2             AP 3
Channel 1        Channel 6        Channel 11
```

## Common 802.11 Standards

| Standard | Band | Maximum data rate | Wi-Fi generation |
| --- | --- | ---: | --- |
| **802.11** | 2.4 GHz | 2 Mbps | — |
| **802.11b** | 2.4 GHz | 11 Mbps | — |
| **802.11a** | 5 GHz | 54 Mbps | — |
| **802.11g** | 2.4 GHz | 54 Mbps | — |
| **802.11n** | 2.4 / 5 GHz | 600 Mbps | Wi-Fi 4 |
| **802.11ac** | 5 GHz | 6.93 Gbps | Wi-Fi 5 |
| **802.11ax** | 2.4 / 5 GHz; 6 GHz with 6E | 9.6 Gbps | Wi-Fi 6 / 6E |

> **Memory aid:** **a and g share 54 Mbps** but use 5 and 2.4 GHz respectively. Then **n → ac → ax** maps to **Wi-Fi 4 → 5 → 6**. Both **a** and **ac** use 5 GHz.

**Standards clarification:** the original “about 4×” comparison refers to throughput gains in dense deployments, not four times the theoretical peak rate of 802.11ac.

Wi-Fi 6E extends 802.11ax into the 6 GHz band where supported.

## Service Set Identifiers

**SSID** stands for **Service Set Identifier**.

It is the human-readable name that identifies a wireless service set.

An SSID does **not** have to be globally unique.

## IBSS — Ad Hoc Wireless

An **IBSS (Independent Basic Service Set)** allows wireless devices to communicate directly without an access point.

```text
Client A  <------>  Client B
       no access point
```

This is also called an **ad hoc** wireless network.

## BSS — Infrastructure Wireless

A **BSS (Basic Service Set)** uses an **AP (Access Point)** to connect wireless clients.

```text
Client A ----\
              AP ---- Distribution System
Client B ----/
```

Wireless clients are called **stations**.

In a BSS, stations communicate through the AP rather than directly with each other.

### SSID, BSSID, BSA and DS

| Term | What it identifies |
| --- | --- |
| **SSID** — Service Set Identifier | The network name a user sees |
| **BSSID** — Basic Service Set Identifier | One BSS, based on the AP radio’s MAC address |
| **BSA** — Basic Service Area | The physical area covered by a BSS |
| **DS** — Distribution System | The upstream network connecting the AP to the rest of the network |

> **Memory aid:** **SSID** names the network, **BSSID** identifies the particular BSS, **BSA** is the area it covers. Roaming keeps the name but changes the BSSID.

## ESS — Multiple APs

An **ESS (Extended Service Set)** combines multiple BSSs using the same **SSID (Service Set Identifier)**.

```text
       BSS 1                         BSS 2

Clients ---- AP1 ---- DS ---- AP2 ---- Clients
             \_______ same SSID ______/
```

### Follow a roaming client

| What the laptop sees | At reception | In the meeting room |
| --- | --- | --- |
| SSID | Office | Office |
| BSSID | AP1’s Office radio BSSID | AP2’s Office radio BSSID |
| 2.4 GHz channel | 1 | 6 |

The client keeps the network name but changes its association to a different BSSID. **Coverage overlaps** so the client can hear the next AP before losing the first. **Channels are separated** to limit interference.

The lesson suggests 10–15% coverage overlap as a starting point.

## Mesh BSS

A **MBSS (Mesh Basic Service Set)** uses wireless links between APs.

- A **RAP (Root Access Point)** connects the mesh to the wired network.
- A **MAP (Mesh Access Point)** reaches the network through wireless mesh links.

```text
Wired network ---- RAP ~~~~~ MAP ~~~~~ MAP
```

## Multiple SSIDs and VLANs

An AP can advertise multiple SSIDs.

Each SSID can be mapped to a different VLAN so different wireless networks remain logically separated.

```text
SSID: Internal ---- VLAN 10
SSID: Guest ------- VLAN 20
```

In an autonomous AP deployment, the switch connection can carry multiple VLANs using a trunk.

Other AP operating roles include **repeater**, **workgroup bridge (WGB)**, and **outdoor bridge**.
