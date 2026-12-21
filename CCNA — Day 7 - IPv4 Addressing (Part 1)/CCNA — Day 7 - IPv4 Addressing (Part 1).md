# IPv4 Addressing (Part 1)

An **IP address** is a logical Layer 3 address used to identify an interface and deliver packets across networks. Routers use destination IP addresses to choose paths.

Unlike MAC addresses, IP addresses have a network portion and a host portion. This allows routers to identify entire destination networks instead of maintaining an entry for every individual host.

## 1. IPv4 address structure

An IPv4 address is 32 bits (4 bytes), written as four decimal numbers separated by dots. Each group of eight bits is called an **octet** and ranges from 0 to 255.

Example:

```text
192      .168      .1        .254
11000000  10101000  00000001  11111110
```

### Binary to decimal

Each bit position represents a power of two.

| Bit position | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Decimal value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| Example binary | 1 | 0 | 1 | 0 | 1 | 0 | 0 | 0 |

Add the values whose bits are 1: 128 + 32 + 8 = 168.

### Decimal to binary

Convert 221 by starting at 128 and working down through the powers of two. If a value fits in the remaining number, write 1 and subtract it; otherwise write 0.

221 = 128 + 64 + 16 + 8 + 4 + 1 = `11011101`.

## 2. Network and host portions

The network portion identifies the network; the host portion identifies an individual interface within that network.

The **prefix length** specifies the number of bits in the network portion, starting from the left.

For example, `192.168.1.254/24`:

- Network portion: first 24 bits (192.168.1).
- Host portion: remaining 8 bits (254).
- Network: `192.168.1.0/24`.

A **subnet mask** expresses the same division with 1s for network bits and 0s for host bits.

| Prefix | Subnet mask | Host bits |
| --- | --- | ---: |
| /8 | 255.0.0.0 | 24 |
| /16 | 255.255.0.0 | 16 |
| /24 | 255.255.255.0 | 8 |

A prefix need not end on an octet boundary; more detailed subnetting comes later.

## 3. IPv4 address classes

Historically, IPv4 unicast networks were divided into classes, determined by the leading bits of the first octet.

| Class | First octet | Leading bits | Default prefix | Purpose |
| --- | --- | --- | --- | --- |
| A | 0–127 | 0 | /8 | Large networks |
| B | 128–191 | 10 | /16 | Medium networks |
| C | 192–223 | 110 | /24 | Small networks |
| D | 224–239 | 1110 | — | Multicast |
| E | 240–255 | 1111 | — | Reserved/experimental |

Class A's ordinary first-octet range is 1–126; 0 and 127 are special-use ranges. `127.0.0.0/8` is reserved for loopback. Ping `127.0.0.1` to test the local TCP/IP stack without transmitting traffic through the network.

Modern networks use **CIDR (Classless Inter-Domain Routing)**, where the actual prefix, not the historical class, determines the network and host portions.

For example, `10.1.2.3/24` belongs to the network `10.1.2.0/24`, despite 10 being in the historical Class A range.

## 4. Network and broadcast addresses

In an ordinary IPv4 LAN:

- **Network address:** all host bits are 0. Identifies the network itself.
- **Directed broadcast address:** all host bits are 1. Addresses all hosts on that network.
- Neither is assigned to an individual host on that LAN.

For `192.168.1.0/24`:

| Address | Purpose |
| --- | --- |
| 192.168.1.0 | Network address |
| 192.168.1.1–192.168.1.254 | Usable host addresses |
| 192.168.1.255 | Broadcast address |

An IPv4 broadcast on this local LAN uses the Ethernet broadcast MAC address `FFFF.FFFF.FFFF`.

Routers separate broadcast domains. A broadcast originating on one LAN is not normally forwarded into another LAN.
