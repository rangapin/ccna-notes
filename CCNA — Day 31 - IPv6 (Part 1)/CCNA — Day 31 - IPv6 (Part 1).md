# CCNA — Day 31: IPv6 (Part 1)

## Why IPv6 Is Needed

IPv4 uses **32-bit addresses**, providing about 4.3 billion possible addresses. The growth of the Internet exhausted the available public IPv4 address space.

Techniques such as private IPv4 addressing and NAT extended IPv4's useful life, but IPv6 provides a much larger address space.

An IPv6 address is **128 bits** long.

Regional Internet Registries (**RIRs**) manage IP address allocation in different regions:

| RIR | Region |
| --- | --- |
| **AFRINIC** | Africa |
| **APNIC** | Asia-Pacific |
| **ARIN** | Canada, the US, and many Caribbean/North Atlantic islands |
| **LACNIC** | Latin America and the Caribbean |
| **RIPE NCC** | Europe, the Middle East, and parts of Central Asia |

---

## What Happened to IPv5?

An experimental **Internet Stream Protocol** was developed in the late 1970s. It was never introduced for public use and was not actually called IPv5, but it used **5** in the IP header Version field.

The successor to IPv4 was therefore named **IPv6**.

---

## Hexadecimal

IPv6 uses **hexadecimal (base 16)** notation.

| Decimal | Hex | Binary |
| ---: | --- | --- |
| 0–9 | `0–9` | `0000–1001` |
| 10 | `A` | `1010` |
| 11 | `B` | `1011` |
| 12 | `C` | `1100` |
| 13 | `D` | `1101` |
| 14 | `E` | `1110` |
| 15 | `F` | `1111` |

Each hexadecimal digit represents **4 bits**.

```text
Binary:       1010 1100
Hexadecimal:     A    C

10101100 = AC
```

---

## IPv6 Address Format

An IPv6 address contains **8 groups of 4 hexadecimal digits**, separated by colons.

```text
2001:0DB8:8B00:0001:0000:0000:0000:0001
```

Each group is **16 bits**:

```text
8 groups × 16 bits = 128 bits
```

IPv6 prefix lengths use CIDR notation just like IPv4.

A typical enterprise allocation is a **/48**, and individual IPv6 subnets typically use **/64**.

---

## Shortening IPv6 Addresses

IPv6 addresses can be shortened using two rules.

### Remove Leading Zeros

Leading zeros can be removed from each quartet.

```text
2001:0DB8:0000:0001:0000:0000:0000:0001

→ 2001:DB8:0:1:0:0:0:1
```

Zeros at the **end** of a quartet cannot be removed.

### Replace Consecutive Zero Quartets with `::`

One continuous sequence of all-zero quartets can be replaced by `::`.

```text
2001:DB8:0:1:0:0:0:1

→ 2001:DB8:0:1::1
```

`::` can be used **only once** in an IPv6 address because using it twice would make the number of omitted zero groups ambiguous.

---

## Expanding Shortened Addresses

To expand an address:

1. restore leading zeros until each written quartet contains four digits
2. replace `::` with enough `0000` quartets to produce eight total groups

Example:

```text
2001:DB8:8B00:1::1

2001:0DB8:8B00:0001:0000:0000:0000:0001
```

---

## Finding the IPv6 Prefix

The prefix length indicates the network portion of the 128-bit address.

For a `/64`, the first four quartets are the network prefix:

```text
2001:DB8:8B00:0001:1234:5678:9ABC:DEF0/64
|------ network ------|------ interface ID ------|

Prefix = 2001:DB8:8B00:1::/64
```

If the prefix ends inside a quartet, convert the relevant hexadecimal digit(s) to binary, keep the required network bits, and set the remaining host bits to 0.

---

## Configuring IPv6

Enable IPv6 routing on a router:

```text
R1(config)# ipv6 unicast-routing
```

IPv4 routing is enabled by default, but **IPv6 routing is not**. Without `ipv6 unicast-routing`, hosts can still ping the router's interfaces, including ones in other subnets. The router just won't **forward** IPv6 packets between subnets, so PC1 → PC2 fails.

Configure an IPv6 address on an interface:

```text
R1(config-if)# ipv6 address IPV6-ADDRESS/PREFIX-LENGTH
```

Example:

```text
R1(config-if)# ipv6 address 2001:DB8:0:1::1/64
```

Verify:

```text
R1# show ipv6 interface brief
```

This lists the configured addresses **and** an automatically created **link-local** address on each interface.

On the hosts, set the IPv6 address, prefix length (/64) and the router's interface address as the IPv6 default gateway.

**Dual stack** means running IPv4 and IPv6 at the same time on the same devices. IPv6 is added on top of the existing IPv4 config, and it's one way to transition a network to IPv6.
