# Day 02 — Interfaces and Cables

## 1. Overview

Ethernet standards define how devices connect and communicate over cables. This lesson compares copper UTP and fiber-optic connections, including their signaling, wiring, distance, and cost differences.

## 2. Core Concepts

### Ethernet and Standards

**Ethernet:** "Ethernet is a collection of network protocols/standards, rather than just a single protocol."

Standards let different vendors agree on communication rules and physical requirements, such as connector shape and size. Ethernet standards belong to **IEEE 802.3**; IEEE is the **Institute of Electrical and Electronics Engineers**.

### Bits, Bytes, and Speed

**Bit:** "Well it’s a value represented by either a 0 or a 1."

**Byte:** "8 bits is equal to 1 byte."

Copper links represent bits through variations in electrical signals. Network speeds are measured in **bits per second**, while stored data is commonly measured in bytes. A gigabyte contains eight times as many bits as a gigabit.

| Unit | Number of bits |
| --- | ---: |
| Kilobit | `1,000` |
| Megabit | `1,000,000` |
| Gigabit | `1,000,000,000` |
| Terabit | `1,000,000,000,000` |

### Copper UTP Connections

**UTP** means **Unshielded Twisted Pair**. It contains four twisted pairs: eight wires in total.

- **Unshielded:** no metallic shield, leaving the wires vulnerable to electrical interference.
- **Twisted pairs:** the twists help protect against **EMI**, or **electromagnetic interference**.
- **RJ-45:** the connector used for the copper Ethernet connections shown; RJ means **Registered Jack**. It has `8` pins.

In Ethernet cable names, **BASE** refers to baseband signaling and **T** to twisted pair.

| Ethernet name | Speed | Wire pairs used |
| --- | --- | --- |
| `10BASE-T` | `10 Mbps` — Ethernet | `2` |
| `100BASE-T` | `100 Mbps` — Fast Ethernet | `2` |
| `1000BASE-T` | `1 Gbps` — Gigabit Ethernet | `4` |
| `10GBASE-T` | `10 Gbps` — 10 Gigabit Ethernet | `4` |

The lesson gives a maximum copper cable length of `100 m` for these standards.

### Transmit and Receive Pins

For `10BASE-T` and `100BASE-T`, the two active pairs are pins `1–2` and `3–6`.

| Device | Transmit (Tx) | Receive (Rx) |
| --- | --- | --- |
| PC / server | `1, 2` | `3, 6` |
| Router / firewall | `1, 2` | `3, 6` |
| Switch | `3, 6` | `1, 2` |

**Full-duplex transmission:** "Full-Duplex transmission means that both devices and send data at the same time, and no problems like collisions will occur because they use separate wires to transmit and receive data."

**Transcript correction:** "and send" appears to mean "can send." The explanation here concerns the separate transmit and receive pairs used by `10BASE-T` and `100BASE-T`.

For `1000BASE-T` and `10GBASE-T`, all four pairs are used: `1–2`, `3–6`, `4–5`, and `7–8`. Each pair is **bidirectional**, carrying both transmitted and received data.

### Straight-Through and Crossover Cables

**Straight-through cable:** "A straight-through cable connects pin 1 to pin 1, pin 2 to pin 2, pin 3, to pin 3, etc."

Use it when the devices transmit and receive on opposite pin pairs, such as **PC-to-switch** or **router-to-switch**.

A **crossover cable** connects the transmit pins at one end to the receive pins at the other:

```text
End A       End B
  1 -------- 3
  2 -------- 6
  3 -------- 1
  6 -------- 2
```

Without Auto MDI-X, a crossover cable is needed for connections such as **router-to-router**, **switch-to-switch**, **PC-to-PC**, and **PC-to-router**.

**Auto MDI-X:** "However, Auto MDI-X allows devices to automatically detect which pins their neighbor is transmitting data on, and then adjust which pins they use to transmit and receive data."

With Auto MDI-X enabled, either cable type can work. The manual cable-selection rules remain relevant to older equipment without this feature.

### Fiber-Optic Connections

Fiber carries **light through glass**, instead of electrical signals through copper. An **SFP**, or **small form-factor pluggable**, transceiver fits into the device and provides the fiber connection.

The duplex connection shown uses separate fibers for transmitting and receiving:

```text
Device A Tx ----------------> Device B Rx
Device A Rx <---------------- Device B Tx
```

From the center outward, the cable contains:

1. **Fiberglass core:** carries the light.
2. **Cladding:** reflects light along the core.
3. **Protective buffer:** helps prevent the glass from breaking.
4. **Outer jacket:** surrounds the cable.

### Multimode and Single-Mode Fiber

| Characteristic | Multimode | Single-mode |
| --- | --- | --- |
| Core | Wider | Narrower |
| Light | Multiple angles or modes | Single mode |
| Transmitter described | Often LED-based | Laser-based |
| Distance | Longer than UTP; shorter than single-mode | Longest of the three media |
| Relative cost in the lesson | Lower | Higher |

The lesson illustrates single-mode light traveling straight down the core and attributes its higher cost to the laser-based transmitter.

### Choosing a Medium

- **UTP:** lower cable and port costs; commonly used to connect many nearby end hosts to a switch's RJ-45 ports.
- **Fiber:** longer distances, with more expensive transceivers. Single-mode is used when multimode cannot reach far enough.
- UTP can leak a faint electrical signal outside the cable. The lesson contrasts this with optical transmission; its security comparison concerns that specific leakage risk.

Examples from the lesson: **multimode fiber** connects buildings `150 m` apart at lower cost than single-mode; **single-mode fiber** is needed for the `3 km` office link.

## 3. Key Facts & Values

These are the fiber standards and distances explicitly stated in the transcript.

| Standard | IEEE standard | Speed | Fiber / distance |
| --- | --- | --- | --- |
| `1000BASE-LX` | `802.3z` | `1 Gbps` | Multimode: `550 m`; single-mode: `5 km` |
| `10GBASE-SR` | `802.3ae` | `10 Gbps` | Multimode: up to `400 m` |
| `10GBASE-LR` | `802.3ae` | `10 Gbps` | Single-mode: up to `10 km` |
| `10GBASE-ER` | `802.3ae` | `10 Gbps` | Single-mode: up to `30 km` over the standard connection described |
