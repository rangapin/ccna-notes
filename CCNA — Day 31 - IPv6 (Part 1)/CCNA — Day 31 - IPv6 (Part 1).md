# IPv6 (Part 1)

**Internet Protocol version 6 (IPv6)** uses 128-bit addresses, compared with IPv4's 32-bit addresses. It was developed primarily to address IPv4 address exhaustion.

IPv5 was used for an experimental Internet Stream Protocol; IPv6 became the successor to IPv4.

## 1. Hexadecimal

Each hexadecimal digit represents four binary bits.

| Hex | Binary | Hex | Binary |
| --- | --- | --- | --- |
| 0 | 0000 | 8 | 1000 |
| 1 | 0001 | 9 | 1001 |
| 2 | 0010 | A | 1010 |
| 3 | 0011 | B | 1011 |
| 4 | 0100 | C | 1100 |
| 5 | 0101 | D | 1101 |
| 6 | 0110 | E | 1110 |
| 7 | 0111 | F | 1111 |

Example: `1101 1010` = DA; `3F` = 0011 1111.

## 2. IPv6 address format

An IPv6 address has eight groups of four hexadecimal digits (quartets/hextets). Each group is 16 bits.

```
2001:0DB8:0000:0001:0000:0000:0000:0025
```

Two rules for shortening:

1. Remove leading zeros from each group.
2. Replace consecutive all-zero groups with `::`. Use `::` only once per address.

```
2001:DB8:0:1::25
```

Canonical notation compresses the longest run of two or more zero groups (the first if tied). Do not remove trailing zeros: `AB00` and `AB` represent different values.

To expand, add leading zeros and replace `::` with enough zero groups to make eight groups.

## 3. IPv6 address allocation

IANA coordinates IP address allocation to five Regional Internet Registries (RIRs).

| Registry | Region |
| --- | --- |
| AFRINIC | Africa |
| APNIC | Asia-Pacific |
| ARIN | US, Canada and some Caribbean/North Atlantic islands |
| LACNIC | Latin America and parts of Caribbean |
| RIPE NCC | Europe, Middle East and parts of Central Asia |

IPv6 address space is much larger: 2¹²⁸ addresses versus 2³² for IPv4.

## 4. Prefixes and subnetting

A typical organization receives a /48 allocation, then creates /64 subnets. Actual allocations vary.

| Portion of a typical /64 | Bits |
| --- | ---: |
| Global routing prefix | 48 |
| Subnet ID | 16 |
| Interface ID | 64 |

A /48 contains 2¹⁶ = 65,536 /64 subnets. IPv6 has no broadcast address; the IPv4 usable-host formula does not apply.

### Find the network prefix

Set all bits after the prefix length to zero.

| Address | Network prefix |
| --- | --- |
| 2001:DB8:1:B23:BA89:20:0:C1/64 | 2001:DB8:1:B23::/64 |
| 2001:DB8:0:FEED:DAD:18F:6001:DA3/62 | 2001:DB8:0:FEEC::/62 |
| 2001:DB8:9BAD:BABE:DE8:AB78:2301:10/63 | 2001:DB8:9BAD:BABE::/63 |

For /62, the first 60 bits are fifteen hexadecimal digits. Two more bits belong to the prefix. The final digit of FEED is D (1101); keep the first two bits and clear the last two → 1100 = C.

Useful boundaries:

| Prefix | Fourth hextet increments |
| --- | ---: |
| /60 | 16 (hex 10) |
| /62 | 4 |
| /63 | 2 |
| /64 | 1 |

Example: FEEC::/62 contains the four /64 networks with fourth hextets FEEC, FEED, FEEE and FEEF.

## 5. Configure IPv6 on a router

```
R1(config)# ipv6 unicast-routing
R1(config)# interface g0/0
R1(config-if)# ipv6 address 2001:db8:0:1::1/64
R1(config-if)# no shutdown
```

- `ipv6 unicast-routing`: enables forwarding of IPv6 packets between interfaces.
- `ipv6 address`: assigns an IPv6 address and prefix length.

IPv4 and IPv6 can coexist on the same interface (**dual stack**). A PC on this subnet can use address 2001:DB8:0:1::10/64 and gateway 2001:DB8:0:1::1 (or the router's link-local address). Unlike IPv4, an interface can have multiple IPv6 addresses simultaneously.

`2001:DB8::/32` is reserved for documentation/examples, not public Internet use.

| Command | Check |
| --- | --- |
| `show ipv6 interface brief` | IPv6 addresses and interface states |
| `show ipv6 interface g0/0` | Prefixes and link-local address |
| `show ipv6 route` | Connected/local routes |
| `ping 2001:db8:0:1::10` | Local reachability |
