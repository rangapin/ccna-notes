# CCNA — Day 13: Subnetting (Part 1)

## Why Subnetting Is Needed

Classful IPv4 addressing fixed the prefix length according to the address class:

| Class | First-octet range | Default prefix |
| --- | ---: | ---: |
| A | 0–127 | `/8` |
| B | 128–191 | `/16` |
| C | 192–223 | `/24` |

This often wasted large amounts of address space.

A **point-to-point network** is a direct, dedicated connection between two routers. Assigning an entire `/24` to a two-router link consumes 256 addresses even though only a few are needed.

```text
203.0.113.0/24

203.0.113.0     network address
203.0.113.1     R1
203.0.113.2     R2
203.0.113.255   broadcast address

252 addresses wasted
```

A company needing about **5,000 hosts** also could not fit in a Class C `/24`, so under classful addressing it would need a Class B `/16`, wasting roughly 60,000 addresses.

---

## CIDR

**CIDR** stands for **Classless Inter-Domain Routing**.

The IETF introduced CIDR in **1993** to replace the classful addressing system. CIDR removed the fixed requirements that Class A use `/8`, Class B use `/16`, and Class C use `/24`.

This allows a larger network to be divided into smaller networks called **subnetworks**, or **subnets**.

**Subnetting** is the process of dividing a larger network into smaller networks.

---

## Prefix Length and Host Bits

An IPv4 address contains **32 bits**.

```text
Network bits + Host bits = 32
```

The prefix length tells you how many bits belong to the network portion.

```text
/24 -> 24 network bits, 8 host bits
/26 -> 26 network bits, 6 host bits
/30 -> 30 network bits, 2 host bits
```

For a normal subnet:

```text
2^n - 2 = usable host addresses

n = number of host bits
```

The two excluded addresses are the **network address** and **broadcast address**.

---

## `/25` to `/32`

| Prefix | Subnet mask | Host bits | Normal usable hosts |
| ---: | --- | ---: | ---: |
| `/25` | `255.255.255.128` | 7 | 126 |
| `/26` | `255.255.255.192` | 6 | 62 |
| `/27` | `255.255.255.224` | 5 | 30 |
| `/28` | `255.255.255.240` | 4 | 14 |
| `/29` | `255.255.255.248` | 3 | 6 |
| `/30` | `255.255.255.252` | 2 | 2 |
| `/31` | `255.255.255.254` | 1 | Special |
| `/32` | `255.255.255.255` | 0 | Special |

The final octet of the mask follows this binary pattern:

```text
/25  10000000 = 128
/26  11000000 = 192
/27  11100000 = 224
/28  11110000 = 240
/29  11111000 = 248
/30  11111100 = 252
/31  11111110 = 254
/32  11111111 = 255
```

---

## `/30` Point-to-Point Example

A `/30` contains four total addresses and two usable host addresses.

```text
203.0.113.0/30

203.0.113.0   network
203.0.113.1   usable
203.0.113.2   usable
203.0.113.3   broadcast
```

<br>
The next address, `203.0.113.4`, can begin another subnet instead of the entire `/24` being consumed by one link.

---

## `/31` and `/32`

The normal `2^n - 2` formula does not describe the practical use of `/31` and `/32`.

A **`/31`** can be used on a point-to-point link. Because there are only two endpoints, both addresses can be used instead of reserving traditional network and broadcast addresses.

```text
203.0.113.0/31

R1 ---------------- R2
.0                  .1
```

A **`/32`** represents one exact IPv4 address because there are no host bits.

---

## Choosing a Prefix for Required Hosts

Suppose `192.168.1.0/24` must be divided into **4 subnets**, each requiring **45 hosts**.

Find the smallest subnet that supports at least 45 usable hosts:

```text
/30 ->  2 usable   too small
/29 ->  6 usable   too small
/28 -> 14 usable   too small
/27 -> 30 usable   too small
/26 -> 62 usable   enough
```

Therefore each subnet should use:

```text
/26 = 255.255.255.192
```

A `/26` has 6 host bits:

```text
2^6 - 2
= 64 - 2
= 62 usable hosts
```
