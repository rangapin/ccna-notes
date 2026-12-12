# CCNA — Day 7: IPv4 Addressing (Part 1)

The **Network layer (Layer 3)** uses IP addresses to identify hosts across networks.

Routers operate at Layer 3 and select a path towards the destination.

## IPv4 address format

An IPv4 address contains **32 bits = 4 bytes = 4 octets**.

Each octet has 8 bits and ranges from **0** (`00000000`) to **255** (`11111111`).

```text
Decimal:  192        168        1          254
Binary:   11000000   10101000   00000001   11111110
```

## Binary to decimal

Add the values of the positions containing a `1`.

```text
Bit value    128  64  32  16   8   4   2   1
10001111       1   0   0   0   1   1   1   1
11101100       1   1   1   0   1   1   0   0
```

**10001111** → 128 + 8 + 4 + 2 + 1 = **143**

**11101100** → 128 + 64 + 32 + 8 + 4 = **236**

## Decimal to binary

Work left to right. If a bit value fits into the remainder, write 1 and subtract it. Otherwise write 0 and keep the remainder.

| Bit value | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bit chosen for 221 | 1 | 1 | 0 | 1 | 1 | 1 | 0 | 1 |
| Remainder | 93 | 29 | 29 | 13 | 5 | 1 | 1 | 0 |

**221 = `11011101`**. A quick check is to subtract the missing values from an all-ones octet. Here, 255 − 32 − 2 = 221.

## IPv4 address classes

The leading bits of the first octet identify the historical address class. **When a prefix is given, use it** to find the network boundary. For example, `10.1.2.3/24` has 24 network bits even though Class A defaults to `/8`.

| Class | First bits | First-octet range | Default prefix |
| --- | --- | ---: | ---: |
| **A** | `0xxxxxxx` | 0–127 | `/8` |
| **B** | `10xxxxxx` | 128–191 | `/16` |
| **C** | `110xxxxx` | 192–223 | `/24` |
| **D** | `1110xxxx` | 224–239 | — |
| **E** | `1111xxxx` | 240–255 | — |

> **Memory aid:** Count the leading ones. Classes A through E start with **0, 10, 110, 1110, 1111**.

**Class D** addresses are used for **multicast**.

**Class E** is reserved for experimental purposes.

The `127.0.0.0–127.255.255.255` range is reserved for **loopback addresses**, so the usable Class A first-octet range is normally considered to end at **126**.

A loopback address tests the local device's network software stack without sending traffic to another device.

## Network and host portions

The prefix length counts the **network bits** from the left.

The remaining bits identify the **host** within that network.

| Classful default | Prefix | Subnet mask | Network bits | Host bits |
| --- | --- | --- | ---: | ---: |
| A | `/8` | `255.0.0.0` | 8 | 24 |
| B | `/16` | `255.255.0.0` | 16 | 16 |
| C | `/24` | `255.255.255.0` | 24 | 8 |

## Find the usable range

For **192.168.1.0/24**, the first three octets stay fixed and the last octet identifies the host.

| Address | How to find it | Example |
| --- | --- | --- |
| Network | All host bits 0 | `192.168.1.0` |
| First usable | Network + 1 | `192.168.1.1` |
| Last usable | Broadcast − 1 | `192.168.1.254` |
| Broadcast | All host bits 1 | `192.168.1.255` |

The network address names the subnet. The broadcast address reaches all hosts on it. That leaves **254 usable addresses** in this /24.
