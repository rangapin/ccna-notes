# The TCP/IP Model

A **protocol** is a set of rules governing how devices communicate. A **standard** is an agreed specification for how a protocol or technology should work.

Open standards allow equipment and software from different manufacturers to communicate.

- **IEEE (Institute of Electrical and Electronics Engineers):** Defines LAN standards such as Ethernet (802.3) and Wi-Fi (802.11).
- **IETF (Internet Engineering Task Force):** Develops Internet protocols and publishes specifications in RFCs (Requests for Comments).

TCP/IP takes its name from Transmission Control Protocol (TCP) and Internet Protocol (IP). ARPANET adopted the suite in 1983.

## 1. Why use a layered model?

Networking involves several different tasks: creating messages, identifying their destination, selecting a path, delivering them across local links and transmitting signals.

A **layered model** separates these tasks. Each layer performs its own job and uses services provided by the layer below it. The collection of protocols working together is called a **protocol stack**.

## 2. The five layers of TCP/IP

| Layer | Function | Examples |
| --- | --- | --- |
| 5. Application | Creates and interprets messages | HTTP, FTP, DNS |
| 4. Transport | Delivers data between application processes | TCP, UDP |
| 3. Internet | Delivers packets between hosts across networks | IPv4, IPv6, ICMP |
| 2. Local Network | Delivers frames to the next hop on a local network | Ethernet, Wi-Fi |
| 1. Physical | Transmits bits as signals | Copper, fiber, radio |

### Layer 1 — Physical

Defines how bits are represented and transmitted as electrical, optical or radio signals. Cables, connectors and link speeds belong here.

### Layer 2 — Local Network (Data Link)

Provides local delivery using **MAC addresses**. Switches forward frames toward the next hop.

A hop is a step from a host or router to the next host or router. A Layer 2 switch extends the local network and does not count as a routed hop.

### Layer 3 — Internet (Network)

Uses **IP addresses** to identify the source and final destination. Routers examine the destination IP address to choose the next network path.

### Layer 4 — Transport

Uses **port numbers** to identify application processes on each host. For example, a web server may listen on TCP port 80 while an FTP server listens on TCP port 21 on the same host.

TCP provides features such as reliable delivery; UDP is simpler and has lower overhead.

### Layer 5 — Application

Defines the format and meaning of messages exchanged between applications. Examples include HTTP/HTTPS for web traffic, FTP/TFTP for files and SMTP/POP3/IMAP for email.

Ordinary switches and routers forward traffic without needing to interpret the application's message.

## 3. Local delivery vs end-to-end delivery

Consider this path:

```text
PC1 ─ SW1 ─ R1 ─ R2 ─ SW2 ─ SRV1
```

PC1 sends an HTTP request to SRV1.

- **Transport:** The destination TCP port (80) identifies the web service on SRV1.
- **Internet:** The destination IP address identifies SRV1, even though several networks must be crossed.
- **Data Link:** The destination MAC address identifies the next hop, initially R1. At each routed hop, a new frame is built for the next local link.

The destination IP normally stays the same throughout the journey (assuming no NAT); the destination MAC changes at each routed hop.

## 4. Encapsulation and decapsulation

**Encapsulation** is the process of adding control information as data moves down the protocol stack.

| Layer | What is added | Protocol Data Unit (PDU) |
| --- | --- | --- |
| Application | Application message | Data |
| Transport | TCP or UDP header | Segment (TCP) / datagram (UDP) |
| Internet | IP header | Packet |
| Data Link | Ethernet header and FCS trailer | Frame |
| Physical | Encodes the frame as signals | Bits |

Data → Segment/datagram → Packet → Frame → Bits

A **payload** is the content carried inside a PDU, excluding its own header and trailer. A packet carries a segment or datagram; a frame carries a packet.

**Decapsulation** reverses the process at the receiver. Each layer examines and removes its own control information before passing the payload upward.

## 5. How layers interact

- **Adjacent-layer interaction:** A layer uses the layer below it and provides a service to the layer above it on the same device.
- **Same-layer interaction:** A protocol communicates logically with its equivalent layer on another device, such as HTTP with HTTP or TCP with TCP.

Layers are modular. For example, an HTTP application can use Ethernet or Wi-Fi without changing the meaning of its requests.

## 6. TCP/IP vs OSI

The **OSI (Open Systems Interconnection)** reference model was developed by ISO (International Organization for Standardization). Its seven-layer terminology is still widely used even though modern networks primarily use TCP/IP.

| OSI layer | Five-layer TCP/IP model |
| --- | --- |
| 7. Application | Application |
| 6. Presentation | Application |
| 5. Session | Application |
| 4. Transport | Transport |
| 3. Network | Internet |
| 2. Data Link | Local Network |
| 1. Physical | Physical |

The Presentation layer handles representation of data (e.g. encoding); the Session layer manages communication sessions. In TCP/IP, these functions are included with application-layer protocols and software.

The original four-layer TCP/IP model combines Physical and Local Network into a single Link layer. JITL uses the five-layer teaching model. Application is often called Layer 7 when using OSI numbering.
