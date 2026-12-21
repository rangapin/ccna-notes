# TCP and UDP

The Transport Layer (Layer 4) provides communication between applications using **port numbers**. TCP and UDP both encapsulate application data and use source and destination ports.

## 1. Port numbers and session multiplexing

Ports identify applications and distinguish simultaneous communication sessions.

Example: a PC opens an HTTP connection to a server.

| Direction | Source port | Destination port |
| --- | ---: | ---: |
| PC → server | 50000 | 80 |
| Server → PC | 80 | 50000 |

The client normally selects an available ephemeral source port. A second connection can use a different source port. Responses reverse source and destination IPs and ports.

A TCP/UDP flow is identified by the protocol and source/destination IP addresses and ports (five-tuple).

| IANA port range | Category |
| --- | --- |
| 0–1023 | Well-known |
| 1024–49151 | Registered |
| 49152–65535 | Dynamic/private (ephemeral) |

Operating systems can use different ephemeral ranges.

## 2. Transmission Control Protocol (TCP)

TCP is **connection-oriented** and provides reliable, ordered delivery.

| Feature | How it works |
| --- | --- |
| Connection setup | Three-way handshake |
| Sequencing | Byte sequence numbers establish order |
| Reliability | Acknowledgments and retransmission |
| Flow control | Receiver's advertised window prevents overrunning the receiver |

IP protocol number 6. Minimum TCP header = 20 bytes (up to 60 with options).

| Header field | Size |
| --- | ---: |
| Source/destination port | 16 bits each |
| Sequence/acknowledgment number | 32 bits each |
| Data offset (header length) | 4 bits |
| Reserved/flags | Control bits, including SYN, ACK, FIN, RST |
| Window size | 16 bits |
| Checksum | 16 bits |
| Urgent pointer | 16 bits |
| Options/padding | Variable |

### Establish a connection

TCP three-way handshake:

1. Client → Server: SYN
2. Server → Client: SYN-ACK
3. Client → Server: ACK

SYN synchronizes sequence numbers; ACK acknowledges received data or control flags.

### Sequencing and acknowledgment

Sequence numbers count **bytes**, not packets. An acknowledgment is the next sequence number the receiver expects (forward acknowledgment).

Example: a segment starts at sequence 1000 and contains 500 bytes. The receiver acknowledges 1500. Missing data can trigger retransmission; out-of-order data can be reordered.

SYN and FIN each consume one sequence number even without payload.

### Flow control

The **window size** advertises how many bytes the receiver is willing to accept beyond the acknowledged sequence number. The sender can transmit multiple segments before receiving an acknowledgment.

A sliding window advances as acknowledgments arrive and adjusts to the receiver's available capacity.

### Terminate a connection

Normal four-way closure: FIN → ACK → FIN → ACK. Each direction closes independently. FIN and ACK can sometimes be combined; RST aborts a connection.

## 3. User Datagram Protocol (UDP)

UDP is **connectionless**. It sends datagrams without establishing a transport-layer session.

IP protocol number 17. Header = 8 bytes:

| Field | Size |
| --- | ---: |
| Source port | 16 bits |
| Destination port | 16 bits |
| Length (header + data) | 16 bits |
| Checksum | 16 bits |

| Feature | TCP | UDP |
| --- | --- | --- |
| Connection-oriented | Yes | No |
| Reliable/in-order delivery | Yes | No built-in mechanism |
| Acknowledgments/retransmission | Yes | No built-in mechanism |
| Flow control | Yes | No |
| Header overhead | 20+ bytes | 8 bytes |
| Typical applications | Web, SSH, file transfer | Voice/video, DHCP, DNS queries |

UDP can suit real-time applications where retransmission delays are undesirable. Applications may implement their own reliability (e.g. QUIC over UDP).

## 4. Common application ports

| Service | Protocol | Port |
| --- | --- | ---: |
| FTP data (active mode) | TCP | 20 |
| FTP control | TCP | 21 |
| SSH | TCP | 22 |
| Telnet | TCP | 23 |
| SMTP | TCP | 25 |
| DNS | TCP/UDP | 53 |
| DHCP server | UDP | 67 |
| DHCP client | UDP | 68 |
| TFTP | UDP | 69 |
| HTTP | TCP | 80 |
| POP3 | TCP | 110 |
| SNMP agent | UDP | 161 |
| SNMP traps/manager | UDP | 162 |
| HTTPS | TCP | 443 |
| Syslog | UDP | 514 |

These are the standard course port associations. Modern protocols may use other transports (e.g. HTTPS over QUIC/UDP 443); DNS uses both UDP and TCP.
