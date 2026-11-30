# CCNA — Day 2: Interfaces and Cables

## Ethernet and Network Standards

**Ethernet** is a collection of network protocols and standards. Ethernet was originally defined in **IEEE 802.3** in **1983**.

**IEEE** stands for **Institute of Electrical and Electronics Engineers**.

Standards allow devices from different vendors to communicate using the same agreed rules, connectors, signaling methods, and cable specifications.

---

## Bits, Bytes, and Network Speeds

A **bit** is a binary `0` or `1`. **8 bits = 1 byte**.

Network speeds are measured in **bits per second**, not bytes per second.

| Unit | Bits |
| --- | ---: |
| **1 Kb** | 1,000 |
| **1 Mb** | 1,000,000 |
| **1 Gb** | 1,000,000,000 |
| **1 Tb** | 1,000,000,000,000 |

---

## Copper Ethernet Standards

Copper Ethernet commonly uses **UTP (Unshielded Twisted Pair)** cabling with an **RJ-45** connector. An RJ-45 connector has **8 pins**.

| Speed | Common name | IEEE standard | Ethernet name | Maximum distance |
| ---: | --- | --- | --- | ---: |
| **10 Mbps** | Ethernet | **802.3i** | **10BASE-T** | **100 m** |
| **100 Mbps** | Fast Ethernet | **802.3u** | **100BASE-T** | **100 m** |
| **1 Gbps** | Gigabit Ethernet | **802.3ab** | **1000BASE-T** | **100 m** |
| **10 Gbps** | 10 Gig Ethernet | **802.3an** | **10GBASE-T** | **100 m** |

---

## UTP Cabling

The wire pairs in a UTP cable are twisted together to protect against **EMI (Electromagnetic Interference)**.

- **10BASE-T** and **100BASE-T** use **2 pairs / 4 wires**: pins **1–2** and **3–6**.
- **1000BASE-T** and **10GBASE-T** use **4 pairs / 8 wires**: pins **1–2**, **3–6**, **4–5**, and **7–8**.

For 10BASE-T and 100BASE-T, different device types use different transmit and receive pins:

| Device | Transmit pins | Receive pins |
| --- | --- | --- |
| Router | 1, 2 | 3, 6 |
| Firewall | 1, 2 | 3, 6 |
| PC | 1, 2 | 3, 6 |
| Switch | 3, 6 | 1, 2 |

<br>
A **full-duplex** connection allows both devices to send and receive at the same time.

---

## Straight-Through and Crossover Cables

A **straight-through cable** connects each pin pair to the same pin pair at the other end. It is used between devices that transmit and receive on opposite pin pairs.

```text
PC / Router / Firewall -------- Switch
        straight-through
```

A **crossover cable** swaps the transmit and receive pairs. It is used between devices that use the same transmit and receive pins.

```text
Router -------- Router
Switch -------- Switch
PC ------------ PC
      crossover
```

<br>
**Auto MDI-X** allows a device to automatically detect which pin pairs should be used for transmitting and receiving. When Auto MDI-X is enabled, either cable type can work.

For **1000BASE-T** and **10GBASE-T**, all four wire pairs are used and each pair is bidirectional.

---

## Fiber-Optic Connections

Fiber-optic cables connect to **SFP (Small Form-Factor Pluggable) transceivers** in routers and switches.

A fiber cable contains:

1. the fiberglass **core**
2. **cladding**, which reflects light back into the core
3. a protective **buffer**
4. the outer **jacket**

### Multimode Fiber

**Multimode fiber** has a wider core and allows multiple angles, or modes, of light to travel through it. It supports longer distances than UTP but shorter distances than single-mode fiber. It is cheaper because it can use less expensive LED-based transmitters.

### Single-Mode Fiber

**Single-mode fiber** has a narrower core. Light travels through it at a single angle using a laser-based transmitter. It supports longer distances than both UTP and multimode fiber, but is more expensive.

---

## Common Fiber Ethernet Standards

| Ethernet standard | IEEE standard | Speed | Fiber type | Maximum distance |
| --- | --- | ---: | --- | ---: |
| **1000BASE-LX** | **802.3z** | 1 Gbps | Multimode | **550 m** |
| **1000BASE-LX** | **802.3z** | 1 Gbps | Single-mode | **5 km** |
| **10GBASE-SR** | **802.3ae** | 10 Gbps | Multimode | **400 m** |
| **10GBASE-LR** | **802.3ae** | 10 Gbps | Single-mode | **10 km** |
| **10GBASE-ER** | **802.3ae** | 10 Gbps | Single-mode | **30 km** |

---

## UTP vs Fiber

| UTP | Fiber-optic |
| --- | --- |
| Lower cost | Higher cost |
| Typically limited to about **100 m** | Supports much longer distances |
| Vulnerable to **EMI** | Not vulnerable to EMI |
| Uses cheaper RJ-45 ports | Uses more expensive SFP ports/transceivers |
| Can leak a faint electrical signal outside the cable | Does not emit a signal outside the cable |
