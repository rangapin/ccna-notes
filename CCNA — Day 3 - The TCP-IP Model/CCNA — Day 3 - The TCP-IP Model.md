# CCNA — Day 3: The TCP/IP Model

## Protocols and Standards

A **protocol** is a set of rules defining how data should be communicated between devices over a network. Protocols are the languages computers use to communicate.

A **standard** is an agreed-upon specification that describes how a protocol or technology should work. Vendor-neutral standards allow devices and software from different vendors to communicate with each other.

---

## The Five-Layer TCP/IP Model

Networking functions can be divided into layers. Each layer has its own role and provides services to the layer above it.

| Layer | Name | Main function |
| ----:  | --- | --- |
| **5** | Application | Provides network services to applications and defines application message formats |
| **4** | Transport | Provides end-to-end communication between application processes using port numbers |
| **3** | Internet / Network | Provides end-to-end delivery between hosts across networks using IP addresses |
| **2** | Local Network / Data Link | Provides hop-to-hop delivery on a local network using MAC addresses |
| **1** | Physical | Sends bits as electrical, optical, or radio signals |

---

## Layer 1 — Physical

The **Physical layer** sends and receives bits as electrical, optical, or radio signals over the physical medium.

It defines physical characteristics such as:

- cables and connectors
- signal levels
- link speeds
- Wi-Fi radios and antennas
- network interface cards (**NICs**)

---

## Layer 2 — Local Network / Data Link

The **Local Network layer** provides **hop-to-hop delivery** on a local network.

A **hop** is one step along the path from one router or host to the next router or host. Switches extend the local network and are not counted as separate hops in this model.

Layer 2 uses **MAC addresses** to identify network interfaces.

Common Layer 2 technologies include:

- **Ethernet — IEEE 802.3**
- **Wi-Fi — IEEE 802.11**

---

## Layer 3 — Internet / Network

The **Internet layer** provides end-to-end delivery between hosts across multiple networks.

It uses **IP addresses** to identify hosts. Routers use the destination IP address to forward traffic toward its final destination.

Protocols at this layer include:

- **IPv4**
- **IPv6**
- **ICMP (Internet Control Message Protocol)**

---

## Layer 4 — Transport

The **Transport layer** provides end-to-end communication between application processes. This is also called **process-to-process** or **service-to-service** communication.

It uses **port numbers** to identify the correct application or service on a host.

Two major Transport-layer protocols are:

- **TCP (Transmission Control Protocol)** — provides more robust features
- **UDP (User Datagram Protocol)** — simpler and more efficient

---

## Layer 5 — Application

The **Application layer** is where network communications meet applications. It defines how application processes format, send, and interpret data.

Examples include:

- **HTTP / HTTPS** — web browsing
- **FTP / TFTP** — file transfer
- **SMTP / POP3 / IMAP** — email

Network infrastructure devices normally forward the data without interpreting the Application-layer content. The communicating end hosts process that data.

---

## Encapsulation

When data is sent, it moves **down** the protocol stack. Each layer adds information needed for its own function.

```text
Application       Data
                    ↓
Transport         L4 Header + Data
                    ↓
Internet          L3 Header + L4 Header + Data
                    ↓
Local Network     L2 Header + L3 Header + L4 Header + Data + L2 Trailer
                    ↓
Physical          Bits transmitted as signals
```

<br>
Headers can include information such as **port numbers, IP addresses, and MAC addresses**. Layer 2 also adds a trailer used to check for transmission errors.

The Layer 2 header is transmitted first and the Layer 2 trailer last.

---

## Decapsulation

The receiving device performs the reverse process. It receives bits at Layer 1, then removes the information added by each layer as the message moves upward.

```text
Physical          Receive bits
                    ↓
Local Network     Remove L2 header/trailer
                    ↓
Internet          Remove L3 header
                    ↓
Transport         Remove L4 header
                    ↓
Application       Deliver the data to the application
```

---

## Protocol Data Units

A **PDU (Protocol Data Unit)** is the name given to the data at a particular layer.

| Layer | PDU |
| ---: | --- |
| Layer 4 | **Segment** for TCP / **Datagram** for UDP |
| Layer 3 | **Packet** |
| Layer 2 | **Frame** |
| Layer 1 | Bits/signals |

<br>
The contents encapsulated by a layer are called its **payload**.

```text
Application data
      ↓
L4 header + data                 = Segment / Datagram
      ↓
L3 header + L4 PDU               = Packet
      ↓
L2 header + L3 PDU + L2 trailer  = Frame
```

---

## Adjacent-Layer and Same-Layer Interaction

Each layer provides a service to the layer above it and receives a service from the layer below it. This is **adjacent-layer interaction**.

- Layer 4 delivers data to the correct application using **port numbers**.
- Layer 3 delivers traffic to the correct destination host using **IP addresses**.
- Layer 2 delivers packets to the next hop using **MAC addresses**.
- Layer 1 sends and receives frames as physical signals.

The same layer on one host logically communicates with the same layer on another host. This is **same-layer interaction**.

Layering is modular: protocols or technologies at one layer can be changed without redesigning the entire networking stack, as long as each layer continues to provide the expected service to adjacent layers.

---

## The OSI Model

The **OSI (Open Systems Interconnection) model** was created by the **ISO (International Organization for Standardization)** as a seven-layer networking model and protocol suite.

TCP/IP became the dominant protocol suite used by real networks, but the OSI model remains a common reference model for describing networking layers.

| Common 5-layer model | OSI 7-layer model |
| --- | --- |
| Application | 7 — Application |
| Application | 6 — Presentation |
| Application | 5 — Session |
| Transport | 4 — Transport |
| Network / Internet | 3 — Network |
| Data Link / Local Network | 2 — Data Link |
| Physical | 1 — Physical |

<br>
Because the top three OSI layers are commonly combined into one Application layer in the five-layer model, the Application layer is often referred to as **Layer 7**.
