# Day 03 — The TCP/IP Model

## 1. Overview

The Internet Protocol Suite, commonly called TCP/IP, provides the protocols used for network communication. A layered model groups those protocols by function and explains how they cooperate to deliver application data.

## 2. Core Concepts

### Protocols and Standards

**Protocol:** "A protocol is a set of rules defining how data should be communicated between devices over a network."

**Standard:** "A standard is an agreed-upon specification that describes how a protocol or technology should work."

Vendor-neutral standards allow different vendors' devices and software to communicate. TCP/IP became widely adopted because its open standards could be implemented by any vendor and could operate over different kinds of networks.

- **IEEE — Institute of Electrical and Electronics Engineers:** develops LAN standards, including Ethernet `802.3` and Wi-Fi `802.11`. These cover physical signaling and message formatting.
- **IETF — Internet Engineering Task Force:** defines Internet protocols, including TCP, IP, UDP, HTTP, and DNS. It publishes standards in **RFCs**, or **Requests for Comments**.

### The Five-Layer Model

Each layer uses the services of the layer below and provides services to the layer above. Protocols mostly fit into one layer, but a model is a description: real protocols do not always fit neatly.

| Layer | Name | Role |
| --- | --- | --- |
| `5` | Application | Formats, sends, and interprets application data |
| `4` | Transport | End-to-end communication between application processes |
| `3` | Internet / Network | End-to-end delivery between hosts across networks |
| `2` | Local Network / Data Link | Hop-to-hop delivery within a local network |
| `1` | Physical | Sends and receives bits as signals |

The four-layer TCP/IP model combines the bottom two layers into a **Link** layer.

### Layer 1 — Physical

The Physical layer sends and receives bits as **electrical**, **optical**, or **radio** signals. It defines cables, connectors, signal levels, and link speeds.

Examples include copper UTP cables, fiber-optic cables, Wi-Fi radios and antennas, and **NICs** (network interface cards).

### Layer 2 — Local Network / Data Link

Layer 2 provides local delivery using **MAC addresses** and switches. MAC means **Media Access Control**; these addresses identify interfaces. Ethernet and Wi-Fi are the key technologies introduced.

**Hop:** "A hop is one step along the path between two devices: from one router or host, to the next router or host in the path."

In the lesson's example:

```text
PC1 -- SW1 -- R1 ------ R2 -- SW2 -- SRV1
     hop 1       hop 2       hop 3
```

Switches extend the LAN and do not count as separate hops in this model. At each hop, the frame is addressed to the receiving interface's MAC address.

### Layer 3 — Internet / Network

Layer 3 uses **IP addresses** and **routers** to deliver messages from the source host to the final destination host. "Internet" here means **internetwork**, or connected networks, not only the public Internet.

**Host:** "a device connected to the network that can send and receive data, such as PC1 and SRV1."

Routers forward messages toward the destination IP address. Protocols introduced at this layer are **IPv4**, **IPv6**, and **ICMP** (Internet Control Message Protocol).

### Layer 4 — Transport

Layer 4 provides **process-to-process**, or **service-to-service**, communication using port numbers. An IP address identifies the destination host; a port number identifies the intended process on that host.

**Transport port:** "Here, a port is just a number used to identify a process running on a host."

The lesson's server uses port `80` for its web service and port `21` for its file service. These logical ports are different from physical network interfaces.

The principal protocols are **TCP** (Transmission Control Protocol) and **UDP** (User Datagram Protocol). Transport communication mainly occurs between the end hosts; routers normally forward based on Layer 3 information.

### Layer 5 — Application

Application protocols define message formats and rules so applications can create and interpret data.

Examples include **HTTP/HTTPS** for web access and **FTP/TFTP** for file transfer. Email also uses application protocols. Routers and switches normally move the messages without interpreting their application content.

### Encapsulation and Decapsulation

**Encapsulation:** "In encapsulation, the sending host adds headers, and a trailer, to the data to prepare it for transmission over the physical medium."

**Decapsulation:** "In decapsulation, the receiving host removes the headers and trailer layer by layer until it gets to the data inside."

The sender works down the stack:

```text
Application   Data
                |
Transport     L4 header + Data
                |
Internet      L3 header + L4 header + Data
                |
Local Network L2 header + L3 header + L4 header + Data + L2 trailer
                |
Physical      Transmit the frame's bits as signals
```

Headers supply information such as port numbers, IP addresses, and MAC addresses. The Layer 2 trailer lets the receiver check for transmission errors. The Layer 2 header is transmitted first, and the trailer last.

At the receiver, Layer 1 receives bits; Layer 2 examines and removes its header and trailer; Layers 3 and 4 examine and remove their headers. The application then interprets the data and can generate a response.

### Protocol Data Units and Payloads

**Segment / datagram:** "The combination of data and a Layer 4 header is called a segment when using TCP, or a datagram when using UDP."

**Packet:** "The combination of a segment or datagram and a Layer 3 header is called a packet."

**Frame:** "Finally, the combination of a packet and a Layer 2 header and trailer is called a frame."

**PDU** means **protocol data unit**. A segment or datagram is an **L4PDU**; a packet is an **L3PDU**; a frame is an **L2PDU**. The frame is transmitted over the physical medium, carrying the higher-layer PDUs inside it.

**Payload:** "The contents of each PDU, that is everything encapsulated by the layer’s header and trailer, are called the payload."

| PDU | Payload |
| --- | --- |
| TCP segment / UDP datagram | Application data |
| IP packet | Segment or datagram, including its Layer 4 header |
| Ethernet frame | Packet, including its Layer 3 header |

### How Layers Interact

**Adjacent-layer interaction:** "Each layer in the stack provides a service to the layer above it, and is serviced by the layer below it. This is called adjacent-layer interaction."

For example, Layer 3 delivers the segment to the destination host, and Layer 4 delivers its data to the correct application.

**Same-layer interaction:** "Each layer communicates with the same layer on other devices, and this is called same-layer interaction."

These are logical relationships between corresponding layers. Actual transmission still proceeds down the sender's stack and up the receiver's.

Layering is **modular**: one layer's protocols can change while the others continue performing their roles. For example, changing Ethernet to Wi-Fi changes the lower layers without requiring a new application protocol.

### The OSI Model

The **ISO** (International Organization for Standardization) developed **OSI** (Open Systems Interconnection), a seven-layer model and matching protocol suite. TCP/IP became dominant in deployed networks; OSI remains a common reference model.

| OSI layer | Corresponding five-layer model |
| --- | --- |
| `7` — Application | Application |
| `6` — Presentation | Application |
| `5` — Session | Application |
| `4` — Transport | Transport |
| `3` — Network | Internet / Network |
| `2` — Data Link | Local Network / Data Link |
| `1` — Physical | Physical |

This is why the TCP/IP Application layer is often called **Layer 7**, even when discussing a five-layer model.
