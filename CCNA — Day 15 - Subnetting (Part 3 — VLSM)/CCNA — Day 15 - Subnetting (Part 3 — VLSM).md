# CCNA — Day 15: Subnetting (Part 3 — VLSM)

## Matching Subnet and Host Requirements

Subnetting questions can require both a minimum number of subnets and a minimum number of hosts per subnet.

Example: create **100 subnets** with at least **500 usable hosts per subnet**.

```text
Borrow 6 bits -> 64 subnets    not enough
Borrow 7 bits -> 128 subnets   enough
```

Borrowing 7 bits from a `/16` gives `/23`, leaving 9 host bits:

```text
2^9 - 2
= 512 - 2
= 510 usable hosts
```

Therefore `/23` satisfies both requirements.

```text
/23 = 255.255.254.0
```

---

## Class A Subnetting

A Class A `/8` network has **24 host bits**, providing substantial room for subnetting. The calculation process is the same as for Class B and Class C networks.

### Example — 2,000 Subnets from `10.0.0.0/8`

Find the number of bits that must be borrowed:

```text
2^10 = 1024   not enough
2^11 = 2048   enough
```

Borrowing 11 bits gives:

```text
/8 + 11 = /19
```

A `/19` leaves 13 host bits:

```text
2^13 - 2
= 8192 - 2
= 8190 usable hosts per subnet
```

---

## Class A Host Example

Given:

```text
10.217.182.223/11
```

A `/11` borrows 3 bits beyond the original `/8` network portion.

The host belongs to:

```text
Network:        10.192.0.0/11
First usable:   10.192.0.1
Broadcast:      10.223.255.255
Last usable:    10.223.255.254
```

A `/11` leaves **21 host bits**:

```text
2^21 - 2 = 2,097,150 usable hosts
```

---

## FLSM and VLSM

**FLSM** stands for **Fixed-Length Subnet Masks**. With FLSM, every subnet uses the same prefix length and therefore has the same size.

**VLSM** stands for **Variable-Length Subnet Masks**.

**VLSM is the process of creating subnets of different sizes, to make your use of network addresses more efficient.**

Different prefix lengths can be assigned according to the number of hosts each subnet actually needs.

---

## VLSM Process

When subnetting with VLSM:

1. List the required subnets from **largest to smallest**.
2. Assign the largest subnet at the beginning of the available address space.
3. Use the first address after its broadcast address for the next subnet.
4. Assign the smallest suitable prefix for the next-largest requirement.
5. Continue until every subnet has been assigned.

Always allocate from **largest to smallest** so that a small subnet does not split address space needed by a larger subnet.

---

## VLSM Example

Available network:

```text
192.168.1.0/24
```

Required subnets:

| Network | Required hosts |
| --- | ---: |
| Tokyo LAN A | 110 |
| Toronto LAN B | 45 |
| Toronto LAN A | 29 |
| Tokyo LAN B | 8 |
| Router point-to-point link | 2 |

Assign them from largest to smallest.

---

### 1. Tokyo LAN A — 110 Hosts

A `/25` leaves 7 host bits:

```text
2^7 - 2 = 126 usable hosts
```

```text
Network:        192.168.1.0/25
First usable:   192.168.1.1
Last usable:    192.168.1.126
Broadcast:      192.168.1.127
Usable hosts:   126
```

---

### 2. Toronto LAN B — 45 Hosts

The next available address is `192.168.1.128`.

A `/26` provides 62 usable hosts; `/27` provides only 30.

```text
Network:        192.168.1.128/26
First usable:   192.168.1.129
Last usable:    192.168.1.190
Broadcast:      192.168.1.191
Usable hosts:   62
```

---

### 3. Toronto LAN A — 29 Hosts

The next available address is `192.168.1.192`.

A `/27` provides 30 usable hosts.

```text
Network:        192.168.1.192/27
First usable:   192.168.1.193
Last usable:    192.168.1.222
Broadcast:      192.168.1.223
Usable hosts:   30
```

---

### 4. Tokyo LAN B — 8 Hosts

The next available address is `192.168.1.224`.

A `/29` contains 8 total addresses but only 6 usable, so it is too small. `/28` provides 14 usable hosts.

```text
Network:        192.168.1.224/28
First usable:   192.168.1.225
Last usable:    192.168.1.238
Broadcast:      192.168.1.239
Usable hosts:   14
```

---

### 5. Point-to-Point Link — 2 Hosts

The next available address is `192.168.1.240`.

A `/30` provides exactly two normal usable host addresses.

```text
Network:        192.168.1.240/30
First usable:   192.168.1.241
Last usable:    192.168.1.242
Broadcast:      192.168.1.243
Usable hosts:   2
```

---

## Final VLSM Allocation

| Network | Subnet | Address range |
| --- | --- | --- |
| Tokyo LAN A | `192.168.1.0/25` | `.0–.127` |
| Toronto LAN B | `192.168.1.128/26` | `.128–.191` |
| Toronto LAN A | `192.168.1.192/27` | `.192–.223` |
| Tokyo LAN B | `192.168.1.224/28` | `.224–.239` |
| Point-to-point | `192.168.1.240/30` | `.240–.243` |

<br>
The remaining addresses beginning at `192.168.1.244` are still available for future use.
