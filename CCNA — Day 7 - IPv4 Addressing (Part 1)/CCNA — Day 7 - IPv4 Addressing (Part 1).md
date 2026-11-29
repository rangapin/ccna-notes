# Day 07 — IPv4 Addressing (Part 1)

## IPv4 Addresses and Prefixes

An **IPv4 address** has **32 bits**, divided into four **octets**. Dotted decimal represents each octet as a number from **0 to 255**.

A **prefix length** gives the number of leading network bits. The remaining bits identify the host. A **subnet mask** sets network bits to `1` and host bits to `0`.

| Prefix | Network bits | Host bits | Subnet mask |
| --- | ---: | ---: | --- |
| `/8` | 8 | 24 | `255.0.0.0` |
| `/16` | 16 | 16 | `255.255.0.0` |
| `/24` | 24 | 8 | `255.255.255.0` |

In `192.168.1.254/24`, the first three octets identify the network and the last octet identifies the host. Routers forward packets between networks. Ethernet broadcasts stay within the local VLAN.

## Binary Conversion

```text
Octet weights: 128  64  32  16   8   4   2   1
Example bits:    1   0   0   0   1   1   1   1
```

- **Binary to decimal** — Add the weights under the `1` bits. Here, `128 + 8 + 4 + 2 + 1 = 143`.
- **Decimal to binary** — Start at the largest weight. If it fits in the remainder, write `1` and subtract it. Otherwise, write `0`. For `221`, the weights that fit are `128 + 64 + 16 + 8 + 4 + 1`, giving `11011101`.

## Historical IPv4 Classes

Classful addressing inferred the prefix from the first octet. Modern classless addressing uses the configured prefix.

| Class | Leading bits | First octet | Default prefix or use |
| --- | --- | --- | --- |
| A | `0` | 0–127 | `/8` (ordinary first octets 1–126) |
| B | `10` | 128–191 | `/16` |
| C | `110` | 192–223 | `/24` |
| D | `1110` | 224–239 | Multicast |
| E | `1111` | 240–255 | Reserved class |

**Loopback** uses `127.0.0.0/8`. Pinging `127.0.0.1` tests the local IP stack.

## Network and Broadcast Addresses

| Address in `192.168.1.0/24` | Value | Calculation |
| --- | --- | --- |
| Network | `192.168.1.0` | Host bits all `0` |
| First usable | `192.168.1.1` | Network + 1 |
| Last usable | `192.168.1.254` | Broadcast − 1 |
| Broadcast | `192.168.1.255` | Host bits all `1` |

These host-range rules apply to ordinary IPv4 subnets. A local IPv4 broadcast uses Ethernet destination MAC `FFFF.FFFF.FFFF`.
