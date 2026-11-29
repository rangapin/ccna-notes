# Day 02 — Interfaces and Cables

## Ethernet and Link Speeds

**Ethernet** is a family of networking standards defined by the **IEEE 802.3** working group. The standards specify how devices signal and communicate over media such as copper and fibre.

A **bit** is a binary `0` or `1`. **8 bits = 1 byte.** Link speeds use bits per second (bps). Lowercase `b` means bits and uppercase `B` means bytes.

| Rate | Bits per second |
| --- | ---: |
| 1 kbps | 1,000 |
| 1 Mbps | 1,000,000 |
| 1 Gbps | 1,000,000,000 |
| 1 Tbps | 1,000,000,000,000 |

## Copper Ethernet

**Unshielded twisted pair (UTP)** contains four pairs of copper wires. Twisting helps reduce electromagnetic interference (EMI). Copper Ethernet commonly uses an eight-contact **RJ-45** connector.

| Standard | Speed | IEEE amendment |
| --- | ---: | --- |
| `10BASE-T` | 10 Mbps | 802.3i |
| `100BASE-TX` (Fast Ethernet) | 100 Mbps | 802.3u |
| `1000BASE-T` (Gigabit Ethernet) | 1 Gbps | 802.3ab |
| `10GBASE-T` | 10 Gbps | 802.3an |

These standards support channels up to **100 m** with suitable cabling. Cat 5e supports `1000BASE-T` at that distance. Use Cat 6A for a full-length `10GBASE-T` channel.

**BASE** means baseband signalling. **T** means twisted pair. Both interfaces must support the link speed.

### Wire Pairs and Duplex

- **10/100 Mbps** uses pins 1 and 2 for one pair and pins 3 and 6 for the other. One pair transmits and the other receives.
- **1/10 Gbps** uses all four pairs. Each pair carries signals in both directions.
- **Full duplex** allows both devices to transmit and receive simultaneously.

### Straight-Through and Crossover Cables

Traditional 10/100 Mbps interfaces use these pin assignments with Auto MDI-X disabled or unavailable.

| Interface | Transmit (Tx) | Receive (Rx) |
| --- | --- | --- |
| PC, server, router or firewall | 1, 2 | 3, 6 |
| Switch | 3, 6 | 1, 2 |

- **Straight-through** keeps the pin numbers the same. Use it with opposite assignments, such as PC to switch.
- **Crossover** swaps the transmit and receive pairs. Use it with matching assignments, such as switch to switch or PC to router.

```text
10/100 Mbps crossover
End A pins    End B pins
   1, 2  <-->  3, 6
   3, 6  <-->  1, 2
```

**Auto MDI-X** detects and adjusts the pair assignments so either cable type can work.

## Fibre-Optic Ethernet

**Optical fibre** carries light through a glass core. The **cladding** confines the light. A protective buffer and outer jacket protect the fibre.

An **SFP (Small Form-Factor Pluggable) transceiver** fits into a compatible port. Match the transceivers, fibre type and connectors at both ends. A conventional duplex fibre link uses two strands, with each end's Tx connected to the other end's Rx.

| Fibre type | Core | Light propagation | Typical reach |
| --- | --- | --- | --- |
| Multimode (MMF) | Wider | Multiple modes | Shorter optical links |
| Single-mode (SMF) | Narrower | One mode | Longer optical links |

Different modes can arrive at different times in multimode fibre, limiting its reach at a given speed.

| Optical standard | IEEE amendment | Fibre | Reach |
| --- | --- | --- | --- |
| `1000BASE-LX` (1 Gbps) | 802.3z | MMF or SMF | 550 m on MMF or 5 km on SMF |
| `10GBASE-SR` | 802.3ae | MMF | Up to 400 m on OM4 |
| `10GBASE-LR` | 802.3ae | SMF | Up to 10 km |
| `10GBASE-ER` | 802.3ae | SMF | Up to 40 km, with an engineered link beyond 30 km |

[Cisco optical reach specifications](https://www.cisco.com/c/en/us/products/collateral/interfaces-modules/transceiver-modules/data_sheet_c78-455693.html)

## Choosing Copper or Fibre

| Factor | Copper UTP | Fibre |
| --- | --- | --- |
| Typical use | Short links to end devices | Longer links or electrically noisy areas |
| Cost | Usually lower for short access links | Depends on the optics and fibre type |
| Interference | Susceptible to EMI | Immune to EMI |

For buildings 150 m apart, a 100 m copper channel falls short. Multimode fibre with `10GBASE-SR` optics supports the run if the installed fibre grade is rated for that distance.
