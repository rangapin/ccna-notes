# Wireless Fundamentals

Wireless LANs (WLANs) use radio waves instead of cables. IEEE **802.11** defines Wi-Fi standards; 802.3 defines Ethernet.

## 1. Wireless communication

Wi-Fi devices share the radio medium and normally operate in **half-duplex**. Only one device should transmit on the same channel in the same contention area at a time.

**CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance):** listen before transmitting, wait if busy, then use a random backoff. Acknowledgments confirm successful reception. Unlike Ethernet's historical CSMA/CD, Wi-Fi cannot reliably detect collisions while transmitting.

| Radio wave property | Meaning |
| --- | --- |
| Amplitude | Signal strength |
| Frequency | Cycles per second, measured in hertz |
| Period | Time for one cycle |
| Wavelength | Distance traveled during one cycle |

Higher frequencies generally have shorter wavelengths and poorer wall penetration.

## 2. Bands and channels

| Band | Characteristics |
| --- | --- |
| 2.4 GHz | Longer range, more congestion, fewer non-overlapping channels |
| 5 GHz | Typically shorter range, more non-overlapping channels |
| 6 GHz | More spectrum; Wi-Fi 6E and later compatible equipment |

A **band** is a frequency range. A **channel** occupies part of that band.

In 2.4 GHz, adjacent channel numbers overlap. Use **1, 6 and 11** as the standard non-overlapping channel plan with conventional channel widths. Adjacent APs should use different channels.

5 GHz offers numerous non-overlapping 20 MHz channels, but wider bonded channels may overlap. Available channels and transmit power depend on the regulatory domain.

## 3. Wi-Fi standards

| Standard | Band | Theoretical maximum |
| --- | --- | ---: |
| 802.11 | 2.4 GHz | 2 Mbps |
| 802.11b | 2.4 GHz | 11 Mbps |
| 802.11a | 5 GHz | 54 Mbps |
| 802.11g | 2.4 GHz | 54 Mbps |
| 802.11n (Wi-Fi 4) | 2.4/5 GHz | 600 Mbps |
| 802.11ac (Wi-Fi 5) | 5 GHz | 6.93 Gbps |
| 802.11ax (Wi-Fi 6/6E) | 2.4/5/6 GHz | 9.6 Gbps |

The lesson describes 802.11ax as targeting roughly four times 802.11ac performance. That is an efficiency/throughput objective in dense deployments, not four times the theoretical PHY maximum. Actual application throughput is lower.

## 4. Wireless service sets

| Term | Meaning |
| --- | --- |
| IBSS (Independent Basic Service Set) | Ad hoc network; clients connect directly without an AP |
| BSS (Basic Service Set) | Infrastructure network; one AP serves associated clients |
| ESS (Extended Service Set) | Multiple connected BSSs sharing an SSID, enabling roaming |
| MBSS (Mesh Basic Service Set) | Mesh APs communicate using wireless links |

For an infrastructure BSS:

- **SSID (Service Set Identifier):** network name seen by the client.
- **BSSID (Basic Service Set Identifier):** typically a MAC address identifying a particular BSS.
- **BSA (Basic Service Area):** physical coverage area.

Multiple APs may advertise the same SSID but use different BSSIDs and channels. This is how a client can roam between APs in an ESS.

The **Distribution System (DS)** connects BSSs to each other and the upstream network, usually over Ethernet.

In a wireless mesh, a root AP (RAP) has wired upstream connectivity; mesh APs (MAPs) can use wireless backhaul.

## 5. Other wireless AP roles

| Role | Function |
| --- | --- |
| Repeater | Receives and retransmits wireless traffic; single-radio repeating reduces available throughput |
| Workgroup bridge (WGB) | Connects wired devices to a wireless network |
| Outdoor bridge | Connects separate wired networks over a wireless link |
