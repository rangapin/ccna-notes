# CCNA — Day 30: TCP and UDP

## The Transport Layer

**TCP (Transmission Control Protocol)** and **UDP (User Datagram Protocol)** operate at Layer 4, the **Transport layer**.

**Port numbers** identify the applications or services exchanging data.

Different combinations of IP addresses and ports let a host handle multiple conversations at the same time.

## Source and Destination Ports

For an HTTPS connection over TCP, the client chooses a temporary source port. The server listens on 443.

| Direction | Source port | Destination port |
| --- | ---: | ---: |
| Client → server | 53000 | 443 |
| Server → client | 443 | 53000 |

A second connection to the same server can use 53001. The client uses the returning traffic’s destination port to distinguish the two connections.

## Port Number Ranges

| IANA range | Port numbers |
| --- | ---: |
| **Well-known** | `0–1023` |
| **Registered** | `1024–49151` |
| **Ephemeral** | `49152–65535` |

### Common Ports

| Protocol / service | Transport | Port |
| --- | --- | ---: |
| FTP data | TCP | **20** |
| FTP control | TCP | **21** |
| SSH | TCP | **22** |
| Telnet | TCP | **23** |
| SMTP | TCP | **25** |
| DNS | TCP / UDP | **53** |
| DHCP server | UDP | **67** |
| DHCP client | UDP | **68** |
| TFTP | UDP | **69** |
| HTTP | TCP | **80** |
| POP3 | TCP | **110** |
| SNMP agent | UDP | **161** |
| SNMP manager | UDP | **162** |
| HTTPS | TCP | **443** |
| Syslog | UDP | **514** |

> **Memory aid:** Learn the neighbouring ports in groups. **20–21** FTP data/control, **22–23** SSH/Telnet, **67–68** DHCP server/client, **69** TFTP, **161–162** SNMP agent/notifications.

## TCP

TCP is **connection-oriented** and provides reliable delivery.

It uses sequence numbers to keep data in order, acknowledgements to track progress and retransmission to recover missing data.

Flow control limits how much unacknowledged data the sender can send.

These mechanisms add overhead compared with UDP.

## Key TCP Header Fields

The TCP header contains fields used to identify applications and provide reliable communication.

| Field | Purpose |
| --- | --- |
| **Source port** | Identifies the sending application |
| **Destination port** | Identifies the receiving application |
| **Sequence number** | Allows received data to be placed in the correct order |
| **Acknowledgement number** | Indicates the next sequence number expected |
| **SYN / ACK / FIN flags** | Establish and terminate TCP connections |
| **Window Size** | Provides flow control |

TCP chooses an initial sequence number when the connection starts.

## TCP Connection Establishment

TCP establishes a connection with the **three-way handshake**.

```text
Client                               Server
  |                                    |
  |------------- SYN ----------------->|
  |<---------- SYN + ACK ---------------|
  |------------- ACK ----------------->|
  |                                    |
            Connection established
```

## TCP Connection Termination

A TCP connection normally closes using a **four-way handshake**.

```text
Host A                               Host B
  |                                    |
  |------------- FIN ----------------->|
  |<------------ ACK ------------------|
  |<------------ FIN ------------------|
  |------------- ACK ----------------->|
```

## Sequencing and Acknowledgement

TCP uses **sequence numbers** to identify data and put received segments in the correct order.

A **forward acknowledgement** tells the sender the sequence number of the **next data the receiver expects**.

**Count bytes, not segments.** Assume the connection is established and the next expected byte is 1001.

| What arrives | Bytes carried | Receiver replies |
| --- | --- | --- |
| SEQ 1001, 500 bytes | 1001–1500 | ACK 1501 |
| SEQ 2001, 500 bytes, arriving early | 2001–2500 | ACK 1501 again |
| Missing segment arrives | 1501–2000 | ACK 2501 if the later bytes were buffered |

The acknowledgement stays at the first gap. Once TCP fills that gap, one cumulative ACK can cover several segments.

## Flow Control

TCP uses the **Window Size** field for flow control.

If the receiver advertises a **4,000-byte window** and 1,500 bytes remain unacknowledged, the sender has room for another **2,500 bytes** under that limit. As ACKs arrive, the **sliding window** advances. The receiver can also change the advertised size as its buffer fills or empties.

## UDP

UDP is **connectionless**.

It does not establish a session before sending data and does not provide TCP's built-in sequencing, retransmission, or flow control.

Its lower overhead makes it useful when speed and low delay are more important than guaranteed delivery, such as **real-time voice and video**.

| TCP | UDP |
| --- | --- |
| Connection-oriented | Connectionless |
| Reliable delivery | No built-in reliability |
| Sequencing and acknowledgements | No sequencing/acknowledgement mechanism |
| Retransmission | No built-in retransmission |
| Flow control | No TCP-style flow control |
| More overhead | Less overhead |
