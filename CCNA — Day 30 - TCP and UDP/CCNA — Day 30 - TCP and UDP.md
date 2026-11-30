# CCNA — Day 30: TCP and UDP

## The Transport Layer

**TCP (Transmission Control Protocol)** and **UDP (User Datagram Protocol)** operate at Layer 4, the **Transport layer**.

The Transport layer provides communication between applications running on network hosts. **Port numbers** are Layer 4 addresses and identify the application or service involved in a communication session.

A single host can communicate with many applications at the same time because each flow can use a different combination of IP addresses and port numbers.

---

## Source and Destination Ports

The **destination port** identifies the server-side application being contacted.

The **source port** is normally selected dynamically by the host that initiates the communication.

```text
Client                                      Server
Source port: 53000  -------------------->   Destination port: 443
                                            HTTPS
```

---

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

---

## TCP

TCP is **connection-oriented** and provides reliable communication.

TCP provides:

- reliable data transfer
- error recovery through retransmission
- sequencing
- acknowledgements
- flow control

This reliability creates more overhead than UDP.

---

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

TCP begins a connection with an initial sequence number and uses sequence and acknowledgement numbers throughout the session to track transmitted data.

---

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

---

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

---

## Sequencing and Acknowledgement

TCP uses **sequence numbers** to identify data and put received segments in the correct order.

A **forward acknowledgement** tells the sender the sequence number of the **next data the receiver expects**.

```text
Sender:   Seq 1 --------->
Receiver:       <--------- ACK 2

Sender:   Seq 2 --------->
Receiver:       <--------- ACK 3
```

If expected data is not received, TCP can retransmit the missing data.

---

## Flow Control

TCP uses the **Window Size** field for flow control. The receiving host advertises how much data it is prepared to accept before requiring further acknowledgement.

A **sliding window** dynamically adjusts the amount of unacknowledged data that can be sent.

```text
Small receive capacity → smaller window
Large receive capacity → larger window
```

---

## UDP

UDP is **connectionless**. It does not establish a session before sending data and does not provide TCP's built-in sequencing, retransmission, or flow control.

Its lower overhead makes it useful when speed and low delay are more important than guaranteed delivery, such as **real-time voice and video**.

| TCP | UDP |
| --- | --- |
| Connection-oriented | Connectionless |
| Reliable delivery | No built-in reliability |
| Sequencing and acknowledgements | No sequencing/acknowledgement mechanism |
| Retransmission | No built-in retransmission |
| Flow control | No TCP-style flow control |
| More overhead | Less overhead |
