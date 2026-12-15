# CCNA — Day 2: Interfaces and Cables

**Ethernet** is a family of networking standards.

The **IEEE (Institute of Electrical and Electronics Engineers)** first standardised Ethernet as **802.3**.

Shared specifications let equipment from different vendors work together.

## Link speeds

A **bit** is a 0 or 1. **8 bits = 1 byte**. Divide a link speed in bits per second by 8 to get bytes per second.

A **100 Mbps** link can carry at most **12.5 MB/s** before protocol overhead.

| Unit | Bits per second |
| --- | ---: |
| 1 Kbps | 1,000 |
| 1 Mbps | 1,000,000 |
| 1 Gbps | 1,000,000,000 |
| 1 Tbps | 1,000,000,000,000 |

## Copper Ethernet

**UTP (Unshielded Twisted Pair)** uses twisted wire pairs to reduce **EMI (electromagnetic interference)**.

The RJ-45 connector has eight pins.

| Ethernet standard | Speed | Maximum reach* |
| --- | ---: | ---: |
| 10BASE-T | 10 Mbps | 100 m |
| 100BASE-TX (Fast Ethernet) | 100 Mbps | 100 m |
| 1000BASE-T (Gigabit Ethernet) | 1 Gbps | 100 m |
| 10GBASE-T | 10 Gbps | 100 m |

> **Memory aid:** Copper speeds climb **10 → 100 → 1,000 → 10,000 Mbps**. The distance stays **100 m** with suitable cable.

*Assumes suitable cabling for the speed.*

### Which pairs carry traffic?

At **10/100 Mbps**, two pairs carry traffic.

Without automatic pair detection, PCs and routers transmit on different pairs from switches.

At **1/10 Gbps**, all four pairs carry traffic in both directions.

**Full duplex** means both ends can send and receive at the same time.

### Straight-through vs crossover

Straight-through cables connect complementary transmit and receive pairs. Crossover cables swap the pairs for devices with matching assignments.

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

| Standard | Speed | Fiber | Maximum reach |
| --- | ---: | --- | ---: |
| 1000BASE-LX | 1 Gbps | Multimode | 550 m |
| 1000BASE-LX | 1 Gbps | Single-mode | 5 km |
| 10GBASE-SR | 10 Gbps | Multimode | 400 m |
| 10GBASE-LR | 10 Gbps | Single-mode | 10 km |
| 10GBASE-ER | 10 Gbps | Single-mode | 40 km |

> **Memory aid:** **1G LX has two reaches** — multimode **550 m**, single-mode **5 km**.
>
> **10G SR → LR → ER** goes short **400 m**, long **10 km**, extended **40 km**. In this trio only SR uses multimode.

**Example:** For a 2 km link at 1 Gbps, 1000BASE-LX works over single-mode fiber. Its 550 m multimode limit falls short. Check both the optics and fiber grade when comparing distances.

## Shared media vs point-to-point

A hub provides shared Ethernet media. A switched Ethernet link connects two interfaces directly and normally operates in full duplex.
