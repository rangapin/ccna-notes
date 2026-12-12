# CCNA — Day 3: The TCP/IP Model

A **protocol** defines how devices communicate.

A **standard** documents agreed specifications so different vendors can implement compatible devices and software.

## The five-layer TCP/IP model

Each layer handles one part of communication and provides a service to the layer above it.

| Layer | Main job | Examples |
| --- | --- | --- |
| 5 — Application | Define how applications exchange messages | HTTP, HTTPS, FTP, SMTP |
| 4 — Transport | Deliver data to the right process using ports | TCP, UDP |
| 3 — Internet / Network | Deliver packets between hosts across networks using IP addresses | IPv4, IPv6, ICMP |
| 2 — Local Network / Data Link | Deliver frames to the next hop using MAC addresses | Ethernet (802.3), Wi-Fi (802.11) |
| 1 — Physical | Send bits as electrical, optical or radio signals | Cables, connectors, radios, antennas |

> **Memory aid:** **All Tigers Need Daily Practice** gives layers 5 to 1 — Application, Transport, Network, Data Link, Physical.

Layer 1 also defines signal levels and link speeds.

A **NIC (Network Interface Card)** connects a device to the network.

## Next hop vs final destination

```text
PC1 ── SW1 ── R1 ── SW2 ── Server
└── first hop ─┘└── second hop ──┘
```

PC1 opens an HTTPS connection to the server over TCP. Three pieces of information guide delivery at different stages.

| Layer | Destination on the first link | What happens at R1 |
| --- | --- | --- |
| 2 — Ethernet | R1’s LAN MAC | R1 builds a new frame addressed to the server’s MAC. |
| 3 — IP | Server’s IP address | R1 uses this address to choose the outgoing interface. |
| 4 — TCP | Port 443 | The port stays the same so the server can deliver the request to its HTTPS service. |

SW1 and SW2 forward frames within each LAN. Only R1 moves the packet between networks.

**TCP (Transmission Control Protocol)** provides reliable, ordered delivery by tracking data and retransmitting missing segments. **UDP (User Datagram Protocol)** has less overhead and leaves recovery to the application.

**ICMP (Internet Control Message Protocol)** operates at Layer 3, not Layer 4.

At Layer 5, HTTP/HTTPS support web browsing, FTP/TFTP transfer files, and SMTP/POP3/IMAP handle email.

End hosts interpret these messages; ordinary forwarding doesn’t require reading their contents.

## Encapsulation and decapsulation

**Encapsulation** adds headers as data moves down the sender’s stack.

A **PDU (Protocol Data Unit)** is the unit of data at a given layer.

Its **payload** is what it carries.

```text
L5  Application data
L4  Transport header + data                 = TCP segment / UDP datagram
L3  IP header + segment or datagram         = Packet
L2  Ethernet header + packet + trailer      = Frame
L1  Bits transmitted as signals
```

**Payload depends on the layer.** Ethernet carries the entire IP packet. IP carries the TCP segment or UDP datagram.

**Decapsulation** reverses the process.

The receiver reconstructs the frame from bits, checks and removes the Ethernet header and trailer, then processes the IP and transport headers to deliver the data to the application.

## How layers interact

| Interaction | Example |
| --- | --- |
| Adjacent layers on one device | IP passes a packet to Ethernet for delivery over a local link. |
| Same layer on different devices | The browser and web server interpret messages using the same HTTP rules. |

Layering lets one technology change without redesigning the rest.

A web application can use the same HTTP messages over Ethernet or Wi-Fi.

## TCP/IP vs OSI

The **ISO (International Organization for Standardization)** developed the **OSI (Open Systems Interconnection)** reference model.

TCP/IP is the protocol suite used in practice; OSI layer numbers are common in networking discussions.

| Five-layer TCP/IP model | Seven-layer OSI model |
| --- | --- |
| 5 — Application | 7 — Application, 6 — Presentation, 5 — Session |
| 4 — Transport | 4 — Transport |
| 3 — Internet | 3 — Network |
| 2 — Local Network | 2 — Data Link |
| 1 — Physical | 1 — Physical |

This is why **Layer 7** usually means the application layer, even though it’s Layer 5 in the five-layer model.
