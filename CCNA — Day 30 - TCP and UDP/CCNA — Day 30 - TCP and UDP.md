# Day 30 — TCP and UDP

## Transport and Ports

Transport ports identify application endpoints. A client normally uses a temporary source port and a known service destination port. In the reply, those port roles reverse. The protocol, endpoint IPs and ports distinguish simultaneous conversations.

| IANA range | Ports |
| --- | --- |
| System / well-known | 0–1023 |
| User / registered | 1024–49151 |
| Dynamic / private | 49152–65535 |

| Service | Common port |
| --- | --- |
| FTP data in active mode / control | TCP 20 / 21 |
| SSH / Telnet / SMTP | TCP 22 / 23 / 25 |
| DNS | UDP and TCP 53 |
| DHCP server / client / TFTP | UDP 67 / 68 / 69 |
| HTTP / POP3 / HTTPS | TCP 80 / 110 / 443 |
| SNMP agent / notifications | UDP 161 / 162 |
| Traditional Syslog | UDP 514 |

## TCP

**Transmission Control Protocol** provides a reliable, ordered byte stream. Its header is at least **20 bytes**. The sequence number tracks byte position. An acknowledgement gives the next byte expected. The advertised receive window limits how much data the sender can have outstanding, providing **flow control**.

### Example — Establishing a Connection

```text
Client -> Server  SYN       seq 100
Server -> Client  SYN/ACK   seq 500, ack 101
Client -> Server  ACK       seq 101, ack 501
```

SYN consumes one sequence number. A segment starting at 101 with 100 bytes of data can be acknowledged with 201. Missing data can be retransmitted, and received data can be reordered. FIN closes one direction; an orderly two-way close commonly uses a FIN and acknowledgement in each direction.

## UDP

**User Datagram Protocol** sends independent datagrams without a transport handshake. Its **8-byte header** contains source port, destination port, length and checksum. UDP provides no built-in acknowledgement, retransmission, ordering or flow control. Applications can supply their own mechanisms.

| Need | Typical choice |
| --- | --- |
| Reliable, ordered application data | TCP |
| Small, independent messages or delay-sensitive traffic | UDP |

Voice or video can favour timely delivery over retransmission. DNS can use UDP or TCP depending on the exchange.
