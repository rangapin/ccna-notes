# CCNA — Day 2: Interfaces and Cables

**Ethernet** is a family of networking standards.

The **IEEE (Institute of Electrical and Electronics Engineers)** first standardised Ethernet as **802.3** in 1983.

Shared specifications let equipment from different vendors work together.

## Link speeds

A **bit** is a 0 or 1. **8 bits = 1 byte**.

Link speeds use bits per second (bps), not bytes per second.

| Unit | Bits per second |
| --- | ---: |
| 1 Kbps | 1,000 |
| 1 Mbps | 1,000,000 |
| 1 Gbps | 1,000,000,000 |
| 1 Tbps | 1,000,000,000,000 |

## Copper Ethernet

**UTP (Unshielded Twisted Pair)** uses twisted wire pairs to reduce **EMI (electromagnetic interference)**.

The RJ-45 connector has eight pins.

| Ethernet standard | IEEE | Speed | Maximum reach* |
| --- | --- | ---: | ---: |
| 10BASE-T | 802.3i | 10 Mbps | 100 m |
| 100BASE-TX (Fast Ethernet) | 802.3u | 100 Mbps | 100 m |
| 1000BASE-T (Gigabit Ethernet) | 802.3ab | 1 Gbps | 100 m |
| 10GBASE-T | 802.3an | 10 Gbps | 100 m |

*Assumes suitable cabling for the speed.*

### Which pairs carry traffic?

At **10/100 Mbps**, two pairs carry traffic.

Without automatic pair detection, the usual assignments are:

| Device | Transmit pins | Receive pins |
| --- | --- | --- |
| PC, router, firewall | 1 and 2 | 3 and 6 |
| Switch | 3 and 6 | 1 and 2 |

At **1/10 Gbps** over the copper standards above, all four pairs carry traffic in both directions: 1–2, 3–6, 4–5 and 7–8.

**Full duplex** means both ends can send and receive at the same time.

### Straight-through vs crossover

The sender’s transmit pair must reach the other device’s receive pair.

| 10/100 Mbps connection | Cable without Auto MDI-X | Why |
| --- | --- | --- |
| PC ↔ switch | Straight-through | The devices already transmit on different pairs. |
| PC ↔ router or switch ↔ switch | Crossover | Both transmit on the same pair, so the cable swaps pairs. |

**Auto MDI-X** automatically adjusts transmit and receive pairs, so either cable can work.

## Fiber-optic Ethernet

Fiber carries light instead of electrical signals.

It avoids EMI and supports longer links than UTP, but optical transceivers typically cost more than copper ports.

An **SFP (Small Form-Factor Pluggable)** transceiver fits into a switch or router port.

In the cable, the **core** carries light, the **cladding** keeps it in the core, and the **buffer** and **jacket** protect it.

| | Multimode fiber | Single-mode fiber |
| --- | --- | --- |
| Core | Wider, multiple light paths | Narrower, one propagation mode |
| Reach | Shorter fiber links | Longer fiber links |
| Optics | Can use lower-cost transmitters, including LEDs | Laser transmitters |

### Common fiber standards

| Standard | IEEE | Speed | Fiber | Maximum reach |
| --- | --- | ---: | --- | ---: |
| 1000BASE-LX | 802.3z | 1 Gbps | Multimode | 550 m |
| 1000BASE-LX | 802.3z | 1 Gbps | Single-mode | 5 km |
| 10GBASE-SR | 802.3ae | 10 Gbps | Multimode | 400 m |
| 10GBASE-LR | 802.3ae | 10 Gbps | Single-mode | 10 km |
| 10GBASE-ER | 802.3ae | 10 Gbps | Single-mode | 40 km |

Actual reach depends on the optics and fiber grade. **1000BASE-LX** is a useful example: the same standard supports different distances on different fiber types.

## Quick self-check

Two older 100 Mbps switches have no Auto MDI-X. Why might a straight-through cable fail?

<details>
<summary>Show answer</summary>

Both transmit on the same pair of pins. A crossover cable connects each switch’s transmit pair to the other’s receive pair.

</details>
