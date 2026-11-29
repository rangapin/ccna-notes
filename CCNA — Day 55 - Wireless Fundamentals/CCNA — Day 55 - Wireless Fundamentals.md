# Day 55 — Wireless Fundamentals

## Radio Signals

**Frequency** is the number of cycles per second in hertz. **Period** is the time for one cycle. **Amplitude** describes signal magnitude.

| Behaviour | What happens |
| --- | --- |
| Absorption | A material takes up signal energy |
| Reflection | The signal bounces off a surface |
| Refraction | The signal changes direction across materials |
| Diffraction | The signal bends around an obstacle |
| Scattering | Irregular or small objects disperse the signal |

## Bands and Channels

**2.4 GHz** generally reaches farther through obstacles but has fewer non-overlapping channels. For a 20-MHz 2.4-GHz deployment, **1, 6 and 11** are a common non-overlapping plan where permitted. **5 GHz** offers more channel choices. Available channels and power depend on the regulatory domain.

| IEEE standard | Band | Advertised maximum PHY rate |
| --- | --- | ---: |
| 802.11 | 2.4 GHz | 2 Mbps |
| 802.11b | 2.4 GHz | 11 Mbps |
| 802.11a / g | 5 GHz / 2.4 GHz | 54 Mbps |
| 802.11n (Wi-Fi 4) | 2.4 or 5 GHz | 600 Mbps |
| 802.11ac (Wi-Fi 5) | 5 GHz | About 6.9 Gbps |
| 802.11ax (Wi-Fi 6 / 6E) | 2.4 and 5 GHz, with 6 GHz for 6E | About 9.6 Gbps |

Throughput depends on signal quality, channel width, spatial streams, contention and protocol overhead.

## Wireless Service Sets

| Term | Meaning |
| --- | --- |
| SSID | Human-readable WLAN name |
| BSSID | MAC-format identifier of a specific BSS |
| IBSS | Ad hoc peers communicating directly, without an AP |
| BSS | One AP and its associated clients in infrastructure mode |
| ESS | Multiple connected BSSs offering the same WLAN, allowing roaming |
| Mesh BSS | APs use wireless links to reach each other and the wired network |

An AP can advertise several SSIDs and map them to different VLANs. In an ESS, APs use the same SSID but advertise distinct BSSIDs and can use different channels.
