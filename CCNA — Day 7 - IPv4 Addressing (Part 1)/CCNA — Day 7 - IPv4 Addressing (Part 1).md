# CCNA — Day 7: IPv4 Addressing (Part 1)

## IPv4 and the Network Layer

The **Network layer (Layer 3)** provides connectivity between end hosts on different networks. It provides logical addressing with **IP addresses** and path selection between source and destination.

**Routers operate at Layer 3.**

---

## IPv4 Address Format

An IPv4 address is **32 bits / 4 bytes** long. It is divided into four **octets**, each containing 8 bits.

```text
192.168.1.254

192      168        1        254
 |        |         |         |
8 bits   8 bits    8 bits    8 bits
```

Each octet can have a decimal value from **0 to 255**.

---

## Binary Values

The eight bit positions in an octet have these values:

```text
128   64   32   16   8   4   2   1
```

To convert binary to decimal, add the values of the positions containing `1`.

```text
10001111

128 + 8 + 4 + 2 + 1 = 143
```

Another example:

```text
11101100

128 + 64 + 32 + 8 + 4 = 236
```

---

## Decimal to Binary

To convert decimal to binary, work from the largest bit value to the smallest. If the value can be subtracted, write `1`; otherwise write `0`.

```text
221

221 - 128 = 93   -> 1
 93 - 64  = 29   -> 1
 29 - 32         -> 0
 29 - 16  = 13   -> 1
 13 - 8   = 5    -> 1
  5 - 4   = 1    -> 1
  1 - 2          -> 0
  1 - 1   = 0    -> 1

221 = 11011101
```

The lowest and highest possible octet values are:

```text
00000000 = 0
11111111 = 255
```

---

## IPv4 Address Classes

Classful IPv4 addressing divides addresses according to the first bits and first-octet value.

| Class | First bits | First-octet range | Default prefix |
| --- | --- | ---: | ---: |
| **A** | `0xxxxxxx` | 0–127 | `/8` |
| **B** | `10xxxxxx` | 128–191 | `/16` |
| **C** | `110xxxxx` | 192–223 | `/24` |
| **D** | `1110xxxx` | 224–239 | — |
| **E** | `1111xxxx` | 240–255 | — |

<br>
**Class D** addresses are used for **multicast**. **Class E** is reserved for experimental purposes.

The `127.0.0.0–127.255.255.255` range is reserved for **loopback addresses**, so the usable Class A first-octet range is normally considered to end at **126**.

A loopback address tests the local device's network software stack without sending traffic to another device.

---

## Network and Host Portions

The prefix length identifies how many bits are in the **network portion** of the address. The remaining bits form the **host portion**.

```text
Class A  /8   -> 8 network bits, 24 host bits
Class B  /16  -> 16 network bits, 16 host bits
Class C  /24  -> 24 network bits, 8 host bits
```

The same prefix lengths can be written as dotted-decimal subnet masks:

| Prefix | Subnet mask |
| ---: | --- |
| `/8` | `255.0.0.0` |
| `/16` | `255.255.0.0` |
| `/24` | `255.255.255.0` |

---

## Network Address

The **network address** identifies the network itself. It has all `0`s in the host portion and **cannot be assigned to a host**.

For `192.168.1.0/24`:

```text
Network portion     Host portion
192.168.1           00000000

Network address = 192.168.1.0
```

The first usable host address is one above the network address:

```text
192.168.1.1
```

---

## Broadcast Address

The **broadcast address** is the final address in the network. It has all `1`s in the host portion and **cannot be assigned to a host**.

For `192.168.1.0/24`:

```text
Host bits = 11111111 = 255

Broadcast address = 192.168.1.255
```

The last usable host address is one below the broadcast address:

```text
192.168.1.254
```

A packet sent to the broadcast address is intended for all hosts on that network.
