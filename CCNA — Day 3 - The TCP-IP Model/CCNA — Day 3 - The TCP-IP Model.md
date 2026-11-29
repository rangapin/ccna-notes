# Day 03 — The TCP/IP Model

## Protocols and Standards

**Protocol** — A set of rules defining how data should be communicated between devices over a network.

**Standard** — An agreed-upon specification that describes how a protocol or technology should work. Open standards let equipment and software from different vendors communicate.

| Organisation | Examples |
| --- | --- |
| **IEEE** (Institute of Electrical and Electronics Engineers) | Ethernet (802.3) and Wi-Fi (802.11) |
| **IETF** (Internet Engineering Task Force) | Internet protocol standards such as IP, TCP and UDP, published as RFCs (Requests for Comments) |

**TCP/IP** is the Internet protocol suite. ARPANET switched to it on 1 January 1983.

## TCP/IP and OSI Layers

The **Open Systems Interconnection (OSI)** model is a seven-layer reference model developed by the **ISO** (International Organization for Standardization).

| Five-layer model | Main job | Examples | Corresponding OSI layers |
| --- | --- | --- | --- |
| 5 — Application | Defines message formats and rules for applications | HTTP, HTTPS, DNS, FTP, TFTP | 7 Application, 6 Presentation, 5 Session |
| 4 — Transport | Delivers data between processes using port numbers | TCP, UDP | 4 Transport |
| 3 — Internet / Network | Delivers packets between hosts using IP addresses and routers | IPv4, IPv6, ICMP | 3 Network |
| 2 — Local Network / Data Link | Delivers frames across a local link using MAC addresses and switches | Ethernet and Wi-Fi framing | 2 Data Link |
| 1 — Physical | Sends bits as electrical, optical or radio signals | Copper, fibre, radio | 1 Physical |

The **four-layer TCP/IP model** combines the bottom two layers into a single **Link** layer. The Application layer is often called **Layer 7** because of its position in the OSI model.

### How Layers Interact

- **Adjacent-layer interaction** — Each layer uses services from the layer below and provides services to the layer above.
- **Same-layer interaction** — Corresponding layers on different devices communicate logically. The data travels down the sender's stack and up the receiver's stack.
- **Modularity** — Lower-layer technologies can change independently. For example, moving from Ethernet to Wi-Fi leaves HTTP unchanged.

## Encapsulation and Decapsulation

**Encapsulation** adds protocol information as data moves down the sending stack. **Decapsulation** examines and removes that information as data moves up the receiving stack.

A **protocol data unit (PDU)** is the unit of data handled by a layer. Its **payload** is what it carries inside its own header and any trailer.

| Layer | PDU | Payload | Information added |
| --- | --- | --- | --- |
| 4 — Transport | TCP **segment** or UDP **datagram** | Application data | Header with source and destination port numbers |
| 3 — Internet | IP **packet** | Segment or datagram | Header with source and destination IP addresses |
| 2 — Data Link | Ethernet **frame** | IP packet | Header with source and destination MAC addresses, plus a trailer for error detection |

The Physical layer transmits the frame as bits. The Ethernet header goes first and the trailer goes last.

### Example — An HTTP Request Across Two Routers

```text
PC ── LAN ── R1 ── link ── R2 ── LAN ── Web server
    first hop     next hop     final hop
```

- **Transport** — The TCP destination port directs the request to the web service, typically port `80` for HTTP.
- **Internet** — The destination IP identifies the web server and stays the same along this path.
- **Data Link** — The first frame targets R1's MAC address. Each router removes the incoming frame and wraps the IP packet in a new frame for the next link. On the final LAN, the frame targets the server's MAC address.

A **hop** is one step from a host or router to the next host or router. Switches within each LAN forward frames as part of the same hop.
