# CCNA — Day 13: Subnetting (Part 1)

## Why Subnetting Is Needed

Classful IPv4 addressing fixed the prefix length according to the address class:

| Class | First-octet range | Default prefix |
| --- | ---: | ---: |
| A | 0–127 | `/8` |
| B | 128–191 | `/16` |
| C | 192–223 | `/24` |

This often wasted large amounts of address space.

A **point-to-point network** is a direct, dedicated connection between two routers.

Assigning an entire `/24` to a two-router link consumes 256 addresses even though only a few are needed.

```text
203.0.113.0/24

203.0.113.0     network address
203.0.113.1     R1
203.0.113.2     R2
203.0.113.255   broadcast address

252 addresses wasted
```

A company needing about **5,000 hosts** also could not fit in a Class C `/24`, so under classful addressing it would need a Class B `/16`, wasting roughly 60,000 addresses.

## CIDR and subnetting

**CIDR (Classless Inter-Domain Routing)** lets the prefix specify the network boundary independently of the address class. The IETF introduced it in 1993.

**Subnetting** divides a network into smaller blocks by extending its prefix. Every extra network bit halves the block size. A /24 splits into two /25s or four /26s.

## Count host bits

**Host bits = 32 − prefix length**

A /24 leaves 8 host bits, a /26 leaves 6, and a /30 leaves 2.

**Usable hosts = 2ⁿ − 2**, where n is the number of host bits in a normal subnet.

Subtract the network and broadcast addresses.

## Prefixes from /25 to /32

| Prefix | Subnet mask | Last octet in binary | Host bits | Usable addresses |
| --- | --- | --- | ---: | ---: |
| /25 | `255.255.255.128` | `10000000` | 7 | 126 |
| /26 | `255.255.255.192` | `11000000` | 6 | 62 |
| /27 | `255.255.255.224` | `11100000` | 5 | 30 |
| /28 | `255.255.255.240` | `11110000` | 4 | 14 |
| /29 | `255.255.255.248` | `11111000` | 3 | 6 |
| /30 | `255.255.255.252` | `11111100` | 2 | 2 |
| /31 | `255.255.255.254` | `11111110` | 1 | 2 on a point-to-point link |
| /32 | `255.255.255.255` | `11111111` | 0 | 1 exact address |

> **Memory aid:** Start at **/24 = 256 addresses**. Each extra prefix bit halves the block. For /25 through /30, halve first and subtract two last.

## `/30` Point-to-Point Example

A `/30` contains four total addresses and two usable host addresses.

```text
203.0.113.0/30

203.0.113.0   network
203.0.113.1   usable
203.0.113.2   usable
203.0.113.3   broadcast
```

The next address, `203.0.113.4`, can begin another subnet instead of the entire `/24` being consumed by one link.

## `/31` and `/32`

The normal `2^n - 2` formula does not describe the practical use of `/31` and `/32`.

A **`/31`** can be used on a point-to-point link.

Because there are only two endpoints, both addresses can be used instead of reserving traditional network and broadcast addresses.

```text
203.0.113.0/31

R1 ---------------- R2
.0                  .1
```

A **`/32`** represents one exact IPv4 address because there are no host bits.

## Choose a prefix for 45 hosts

Split `192.168.1.0/24` into four subnets, each supporting **45 hosts**.

Choose the smallest block with enough **usable** addresses.

| Prefix | Calculation | Result |
| --- | --- | --- |
| /27 | 2⁵ − 2 = 30 | Too small |
| /26 | 2⁶ − 2 = 62 | Enough |

Keep **6 host bits**, so the prefix is **32 − 6 = /26**. The last mask octet is `11000000` = 128 + 64 = **192**.

| Check | Result |
| --- | --- |
| Hosts per subnet | 2⁶ − 2 = 62 usable |
| Subnets inside the /24 | 2 borrowed bits → 2² = 4 |
| Block size | 64 addresses, starting at .0, .64, .128 and .192 |

Use **255.255.255.192**. All four blocks fit, and each has room for 45 hosts.
