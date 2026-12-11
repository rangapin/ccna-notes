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

## CIDR

**CIDR** stands for **Classless Inter-Domain Routing**.

The IETF introduced CIDR in **1993** to replace the classful addressing system.

CIDR removed the fixed requirements that Class A use `/8`, Class B use `/16`, and Class C use `/24`.

This allows a larger network to be divided into smaller networks called **subnetworks**, or **subnets**.

**Subnetting** is the process of dividing a larger network into smaller networks.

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

Use **/26** (`255.255.255.192`).

Each block contains 64 addresses, so four blocks fit in the original 256-address /24.
