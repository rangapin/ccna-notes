# CCNA — Day 31: IPv6 (Part 1)

## Why IPv6 Is Needed

IPv4 uses **32-bit addresses**, providing about 4.3 billion possible addresses.

The growth of the Internet exhausted the available public IPv4 address space.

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

## What Happened to IPv5?

An experimental **Internet Stream Protocol** was developed in the late 1970s.

It was never introduced for public use and was not actually called IPv5, but it used **5** in the IP header Version field.

The successor to IPv4 was therefore named **IPv6**.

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

> **Memory aid:** **A = 10, F = 15.** Each hex digit replaces four bits, so four digits make a 16-bit quartet and four quartets make a /64.

Each hexadecimal digit represents **4 bits**.

```text
Binary:       1010 1100
Hexadecimal:     A    C

10101100 = AC
```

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

## Shortening IPv6 Addresses

Use the two shortening rules in order.

### Remove Leading Zeros

Leading zeros can be removed from each quartet.

```text
2001:0DB8:0000:0001:0000:0000:0000:0001

→ 2001:DB8:0:1:0:0:0:1
```

Zeros at the **end** of a quartet cannot be removed.

### Replace Consecutive Zero Quartets with `::`

For standard shorthand, replace the longest run of two or more zero quartets with `::`. If two runs tie, shorten the first.

```text
2001:DB8:0:1:0:0:0:1

→ 2001:DB8:0:1::1
```

`::` can be used **only once** in an IPv6 address because using it twice would make the number of omitted zero groups ambiguous.

## Expanding Shortened Addresses

1. Restore leading zeros so each written quartet has four digits.
2. Count the written quartets.
3. Replace `::` with enough `0000` quartets to reach eight.

```text
Short:  2001:DB8:8B00:1::1
Full:   2001:0DB8:8B00:0001:0000:0000:0000:0001
```

Five quartets are visible, so `::` represents **8 − 5 = 3 zero quartets**.

## Finding the IPv6 Prefix

The prefix length indicates the network portion of the 128-bit address.

For a **/64**, the first **64 ÷ 16 = 4 quartets** identify the network.

```text
Address:       2001:DB8:8B00:0001:1234:5678:9ABC:DEF0/64
Network bits:  2001:DB8:8B00:0001
Interface ID:                     1234:5678:9ABC:DEF0
Prefix:        2001:DB8:8B00:1::/64
```

### When the prefix ends inside a quartet

Each quartet holds **16 bits** and each hex digit holds **4 bits**. For `2001:DB8:8B00:ABFD::1/58`, keep three full quartets (48 bits) and 10 bits of the fourth.

```text
ABFD   1010 1011 11|11 1101
ABC0   1010 1011 11|00 0000
```

Everything after the divider becomes zero. The prefix is **`2001:DB8:8B00:ABC0::/58`**.

## Configure and verify IPv6

```text
R1(config)# ipv6 unicast-routing
R1(config)# interface g0/0
R1(config-if)# ipv6 address 2001:DB8:0:1::1/64
R1(config-if)# no shutdown
R1(config-if)# end
R1# show ipv6 interface brief
```

The global command enables IPv6 forwarding between interfaces. Under G0/0, expect the configured address and an automatically generated **link-local** address.
