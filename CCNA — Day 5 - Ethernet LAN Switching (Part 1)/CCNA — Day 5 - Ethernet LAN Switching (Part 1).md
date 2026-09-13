# CCNA — Day 5: Ethernet LAN Switching (Part 1)

## Ethernet and the OSI Model

Ethernet operates across the **Physical layer (Layer 1)** and **Data Link layer (Layer 2)**.

The Physical layer defines characteristics such as cables, connectors, transmission distances, and signals. The Data Link layer provides node-to-node connectivity, formats data for transmission over the physical medium, detects physical-layer errors, and uses **Layer 2 addresses**.

**Switches operate at Layer 2.**

---

## Ethernet Frames

A **frame** is the Layer 2 PDU.

```text
Preamble | SFD | Destination | Source | Type/Length | Payload | FCS
  7 B      1 B       6 B        6 B       2 B                  4 B
```

### Preamble

The **Preamble** is **7 bytes (56 bits)** of alternating `1`s and `0`s:

```text
10101010 × 7
```

It allows the receiving device to synchronize its receive clock.

### Start Frame Delimiter

The **SFD (Start Frame Delimiter)** is **1 byte (8 bits)**:

```text
10101011
```

It marks the end of the preamble and the beginning of the rest of the frame.

### Destination and Source MAC Addresses

The Destination and Source fields are each **6 bytes (48 bits)**. They contain the **MAC addresses** of the receiving and sending interfaces.

### Type / Length

The Type/Length field is **2 bytes (16 bits)**.

- A value of **1500 or less** indicates the length of the encapsulated packet in bytes.
- A value of **1536 or greater** identifies the type of encapsulated packet.

Common EtherType values:

| Protocol | EtherType |
| --- | --- |
| IPv4 | **0x0800** |
| IPv6 | **0x86DD** |

### Frame Check Sequence

The **FCS (Frame Check Sequence)** is **4 bytes (32 bits)**. It detects corrupted data using a **CRC (Cyclic Redundancy Check)**.

---

## MAC Addresses

A **MAC (Media Access Control) address** is a **6-byte / 48-bit** physical address assigned to a network interface when it is made. It is also called a **BIA (Burned-In Address)**.

MAC addresses are written as **12 hexadecimal characters**, for example:

```text
E8BA.7011.2874
```

The first **24 bits / 3 bytes** are the **OUI (Organizationally Unique Identifier)**, assigned to the manufacturer.

```text
E8BA.70 | 11.2874
  OUI   | Device-specific portion
```

<br>
Hexadecimal uses 16 digits:

```text
0 1 2 3 4 5 6 7 8 9 A B C D E F
                    10 11 12 13 14 15
```

---

## MAC Address Learning

A switch learns MAC addresses by examining the **source MAC address** of frames it receives. It records the source MAC address together with the interface on which the frame arrived.

```text
Frame arrives on F0/1
Source MAC = AAAA.AA00.0001

MAC Address Table
MAC               Interface
AAAA.AA00.0001    F0/1
```

<br>
These dynamically learned MAC addresses are removed after **5 minutes of inactivity**. This process is called **aging**.

---

## Unknown and Known Unicast Frames

A **unicast frame** is destined for one specific host.

If the destination MAC address is **not** in the switch's MAC address table, it is an **unknown unicast**. The switch **floods** it out all interfaces except the interface on which it was received.

```text
Unknown destination
        ↓
      Switch
     /   |   \
 flood flood flood
```

<br>
If the destination MAC address **is** in the MAC address table, it is a **known unicast**. The switch forwards the frame only through the interface associated with that destination MAC address.

```text
Known destination MAC -> F0/2

Frame -> Switch -> F0/2 only
```
