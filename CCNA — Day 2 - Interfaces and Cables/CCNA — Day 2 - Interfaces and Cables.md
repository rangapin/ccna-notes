# Interfaces and Cables

**Ethernet** (IEEE 802.3) is a family of networking standards that defines how devices communicate over a wired network. Shared standards allow equipment from different manufacturers to work together.

A network **interface** (or port) is the connection point on a device. A computer connects through its **Network Interface Card (NIC)**.

## 1. Bits, bytes and network speed

A **bit** is a binary value (0 or 1). Eight bits make one byte.

Network speeds are measured in bits per second (lowercase b), not bytes per second (uppercase B).

| Unit | Bits per second |
| --- | ---: |
| 1 Kbps | 1,000 |
| 1 Mbps | 1,000,000 |
| 1 Gbps | 1,000,000,000 |
| 1 Tbps | 1,000,000,000,000 |

For example, a 1 Gbps link can theoretically transfer 125 MB/s before protocol overhead.

## 2. Copper Ethernet

**UTP (Unshielded Twisted Pair)** is a copper cable containing eight wires arranged in four twisted pairs. Twisting the wires reduces **electromagnetic interference (EMI)**, which can disrupt electrical signals.

The cable typically uses an **RJ45 (Registered Jack 45)** connector with eight pins.

<!-- DIAGRAM: Optional small RJ45 connector image alongside the UTP definition; reuse existing asset if available. No full-width image. -->

### Copper Ethernet standards

| Standard | IEEE | Speed | Common name | Pairs |
| --- | --- | --- | --- | ---: |
| 10BASE-T | 802.3i | 10 Mbps | Ethernet | 2 |
| 100BASE-TX | 802.3u | 100 Mbps | Fast Ethernet | 2 |
| 1000BASE-T | 802.3ab | 1 Gbps | Gigabit Ethernet | 4 |
| 10GBASE-T | 802.3an | 10 Gbps | 10 Gigabit Ethernet | 4 |

The conventional maximum channel length is **100 metres** with suitable cabling (e.g. Category 6A for 10GBASE-T).

BASE refers to baseband signalling; T refers to twisted pair. JITL uses 100BASE-T as shorthand for Fast Ethernet over two pairs (100BASE-TX).

## 3. Transmission and reception

**Full-duplex** means two devices can transmit and receive data simultaneously without collisions.

For 10BASE-T and 100BASE-TX, two pairs are used: pins 1–2 and 3–6. One pair transmits (Tx), and the other receives (Rx).

| Device | Transmit (Tx) | Receive (Rx) |
| --- | --- | --- |
| PC / server | 1, 2 | 3, 6 |
| Router / firewall | 1, 2 | 3, 6 |
| Switch | 3, 6 | 1, 2 |

These are the traditional pin assignments without Auto MDI-X.

### Straight-through vs crossover

A **straight-through cable** connects matching pins on both ends (1 to 1, 2 to 2, etc.).

A **crossover cable** swaps the transmit and receive pairs so that each device's Tx pins connect to the other device's Rx pins (1 ↔ 3, 2 ↔ 6).

Without Auto MDI-X:

| Connection | Cable |
| --- | --- |
| PC to switch | Straight-through |
| Router to switch | Straight-through |
| Firewall to switch | Straight-through |
| Switch to switch | Crossover |
| Router to router | Crossover |
| PC to PC | Crossover |
| PC to router | Crossover |

The rule is based on pin assignments, not simply whether the devices are the same type. A PC and a router both transmit on pins 1 and 2, so they require a crossover cable.

**Auto MDI-X (Automatic Medium-Dependent Interface Crossover)** automatically adjusts the interface's transmit and receive assignments to suit the cable. Modern interfaces with this feature can use either cable type.

### Gigabit and 10 Gigabit Ethernet

1000BASE-T and 10GBASE-T use all four pairs: 1–2, 3–6, 4–5 and 7–8.

Each pair is **bidirectional**, carrying data in both directions simultaneously.

## 4. Fiber-optic Ethernet

Fiber-optic cables transmit data using light through glass fibers instead of electrical signals through copper wires.

An **SFP (Small Form-Factor Pluggable) transceiver** is a removable module inserted into a compatible network interface. SFP modules commonly support 1 Gbps; SFP+ modules commonly support 10 Gbps.

A typical duplex fiber connection uses two strands: one for transmission and one for reception. Tx on one end connects to Rx on the other end.

A fiber consists of a glass core that carries light, surrounding cladding that confines the light, a protective buffer and an outer jacket.

### Single-mode vs multimode fiber

| Characteristic | Multimode (MMF) | Single-mode (SMF) |
| --- | --- | --- |
| Core | Wider | Narrower |
| Light propagation | Multiple modes | One mode |
| Light source | LED or laser (often VCSEL) | Laser |
| Typical reach | Shorter | Longer |
| Optics cost | Often lower | Often higher |

Multiple light paths in multimode fiber can arrive at different times, limiting its reach. Single-mode fiber avoids this type of dispersion and is better suited to long-distance links.

### Fiber Ethernet standards

| Standard | IEEE | Speed | Fiber type | Maximum reach |
| --- | --- | --- | --- | --- |
| 1000BASE-LX | 802.3z | 1 Gbps | MMF / SMF | 550 m / 5 km |
| 10GBASE-SR | 802.3ae | 10 Gbps | MMF | 400 m (OM4) |
| 10GBASE-LR | 802.3ae | 10 Gbps | SMF | 10 km |
| 10GBASE-ER | 802.3ae | 10 Gbps | SMF | 30 km in JITL; up to 40 km* |

*Technical clarification: Cisco specifies up to 40 km for 10GBASE-ER, with additional link-design checks beyond 30 km. Actual reach depends on the fiber grade, optics and link loss. [Cisco transceiver specifications](https://www.cisco.com/c/en/us/td/docs/interfaces_modules/transceiver_modules/installation/note/78_15160.html).*

## 5. Choosing the right cable

| Characteristic | Copper UTP | Fiber optic |
| --- | --- | --- |
| Signal | Electrical | Light |
| Distance | Up to 100 m | Hundreds of metres to kilometres |
| EMI | Susceptible | Immune to electromagnetic interference |
| Equipment cost | Generally lower | Generally higher |

Copper can leak electromagnetic signals. Fiber does not radiate those electrical signals, although fiber links can still be physically tapped.

- **PCs on an office floor:** UTP is generally the practical and economical choice.
- **Switches 150 metres apart:** Multimode fiber with compatible optics can cover the distance.
- **Offices 3 kilometres apart:** Single-mode fiber is the appropriate choice among the standards above.

Choose the cable and transceivers according to the required speed, distance and interfaces at both ends.
