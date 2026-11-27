# Day 07 — IPv4 Addressing (Part 1)

## 1. Overview

IPv4 addresses identify hosts and networks at Layer 3. This lesson explains their binary structure, network and host portions, address classes, subnet masks, and network and broadcast addresses.

## 2. Core Concepts

### Layer 3 and Network Boundaries

The **Network layer** provides connectivity between hosts on different networks, logical addressing through IP, and path selection between source and destination. **Routers operate at Layer 3**.

In the lesson, switches expand one LAN; inserting a router separates it into two networks. Each connected router interface needs an IP address in its own network.

```text
192.168.1.0/24                 192.168.2.0/24
PC1 -- SW1 -- R1 G0/0 | G0/1 -- SW2 -- PC3
             .1.254   .2.254
```

An Ethernet broadcast reaches the hosts and router interface on its local LAN. The router does not forward that Layer 2 broadcast into the other LAN.

### IPv4 Address Format

An IPv4 address is `32 bits`, or `4 bytes`, divided into four **octets** of eight bits. **Dotted decimal** writes those octets as decimal numbers separated by dots.

```text
Decimal:  192      .168      .1        .254
Binary:   11000000 .10101000 .00000001 .11111110
```

Each octet ranges from `0` (`00000000`) to `255` (`11111111`).

### Binary Conversion

**Binary:** "Binary is base 2, meaning each digit increases by a factor of 2, it doubles."

From right to left, place values double:

```text
128  64  32  16   8   4   2   1
```

**Binary to decimal:** add the place values whose bits are `1`.

```text
10001111 = 128 + 8 + 4 + 2 + 1 = 143
```

**Decimal to binary:** start at `128` and work downward. If the current value can be subtracted without a negative result, write `1` and subtract it; otherwise write `0`.

```text
221 - 128 = 93  -> 1
 93 -  64 = 29  -> 1
 29 <  32       -> 0
 29 -  16 = 13  -> 1
 13 -   8 =  5  -> 1
  5 -   4 =  1  -> 1
  1 <   2       -> 0
  1 -   1 =  0  -> 1

221 = 11011101
```

### Network and Host Portions

The **prefix length** identifies how many of the address's `32` bits belong to the network. The remaining bits identify the host.

Devices on the same network share the network portion but have different host portions.

| Address | Network portion | Host portion |
| --- | --- | --- |
| `192.168.1.254/24` | `192.168.1` | `254` |
| `154.78.111.32/16` | `154.78` | `111.32` |
| `12.128.251.23/8` | `12` | `128.251.23` |

### Netmasks

**Netmask:** "A netmask is written in dotted decimal like an IP address, where the network portion is all 1s and the host portion is all 0s."

A prefix length and its netmask express the same boundary:

| Prefix | Network bits | Host bits | Netmask |
| --- | --- | --- | --- |
| `/8` | `8` | `24` | `255.0.0.0` |
| `/16` | `16` | `16` | `255.255.0.0` |
| `/24` | `24` | `8` | `255.255.255.0` |

The Cisco interface configuration discussed uses the dotted-decimal mask.

### IPv4 Classes and Loopback

The classful addressing scheme presented in this lesson identifies classes by the first octet.

| Class | Leading bits | First-octet range | Classful prefix / use |
| --- | --- | --- | --- |
| A | `0` | `0–127` | `/8` |
| B | `10` | `128–191` | `/16` |
| C | `110` | `192–223` | `/24` |
| D | `1110` | `224–239` | Multicast |
| E | `1111` | `240–255` | Reserved for experimental use |

Class A has fewer possible networks and more addresses per network; Class C has more networks and fewer addresses per network; Class B is between them.

**Loopback addresses** occupy `127.0.0.0–127.255.255.255`. They test the local device's network stack: traffic is processed back up the stack rather than sent to another device. The lesson demonstrates `127.0.0.1` and `127.23.68.241`.

**Transcript correction:** the closing recap incorrectly calls Class D the loopback class. The earlier explanation identifies Class D as **multicast** and the `127` range as **loopback**.

### Network and Broadcast Addresses

**Network address:** "If the host portion of an IP address is all 0’s, it means it is the Network address, the identifier of the network itself."

**Broadcast address:** "So, the broadcast address is the layer 3 address used to send a packet to all hosts on the local network."

For the networks covered here, the network address is first, with all host bits `0`; the broadcast address is last, with all host bits `1`. Neither is assigned to a host.

```text
Network:       192.168.1.0/24
First usable:  192.168.1.1
Last usable:   192.168.1.254
Broadcast:     192.168.1.255
```

The first usable address is **network address + 1**; the last usable address is **broadcast address − 1**.

An IPv4 broadcast in this LAN is encapsulated with Ethernet destination MAC `FFFF.FFFF.FFFF`.
