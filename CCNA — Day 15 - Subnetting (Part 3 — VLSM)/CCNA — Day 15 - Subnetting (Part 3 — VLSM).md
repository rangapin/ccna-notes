# CCNA — Day 15: Subnetting (Part 3 — VLSM)

## Check both subnet and host requirements

**Goal:** divide a /16 into at least 100 equal subnets with at least 500 usable hosts each.

| Check | Calculation | Result |
| --- | --- | --- |
| Subnets | 2⁶ = 64 is too few; 2⁷ = 128 is enough | Borrow 7 bits |
| Prefix | /16 + 7 | /23 |
| Usable hosts | 9 host bits → 2⁹ − 2 | 510 per subnet |

**/23** (`255.255.254.0`) meets both requirements.

## Create 2,000 subnets from 10.0.0.0/8

A Class A /8 starts with 24 host bits.

Ten borrowed bits give 1,024 subnets, but eleven give **2,048**.

```text
New prefix:    /8 + 11 = /19
Host bits:     32 − 19 = 13
Usable hosts:  2¹³ − 2 = 8,190 per subnet
```

## Class A Host Example

Given:

```text
10.217.182.223/11
```

A `/11` borrows 3 bits beyond the original `/8` network portion.

The mask is `255.224.0.0`. The step is 256 − 224 = **32** in the second octet. Since 217 falls between 192 and 224, the block runs from 192 through 223.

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

## Fixed vs variable subnet sizes

| Method | Prefix lengths | When it fits |
| --- | --- | --- |
| **FLSM** (Fixed-Length Subnet Masks) | Same for every subnet | All subnets need the same size block |
| **VLSM** (Variable-Length Subnet Masks) | Can differ between subnets | Different host counts would waste space with equal blocks |

## Allocate subnets with VLSM

1. Sort the host requirements from **largest to smallest**.
2. Choose the smallest block with enough usable addresses.
3. Allocate it at the start of the available space.
4. Find its broadcast address, then start the next block one address later.
5. Repeat for the remaining requirements.

**Why start large?** A /26 must begin on a multiple of 64. If a /28 takes .0–.15 first, the next /26 can only start at .64. That leaves a gap at .16–.63. Starting with the /26 lets the /28 follow immediately at .64.

## Worked example: 192.168.1.0/24

**Tokyo LAN A needs 110 hosts.**

A /25 provides 2⁷ − 2 = **126 usable addresses**.

The first block runs from `192.168.1.0` to `192.168.1.127`.

**Toronto LAN B needs 45 hosts.**

A /27 provides only 30 usable addresses, so choose a /26 with 62.

```text
Previous broadcast:  192.168.1.127
Network:             192.168.1.128/26
First usable:        192.168.1.129
Last usable:         192.168.1.190
Broadcast:           192.168.1.191
Next network:        192.168.1.192
```

**The previous broadcast is not the next network address.**

## Final allocation

All addresses below begin with `192.168.1`.

| Network | Needed | Subnet | Usable range | Capacity | Broadcast |
| --- | ---: | --- | --- | ---: | --- |
| Tokyo LAN A | 110 | `192.168.1.0/25` | .1–.126 | 126 | .127 |
| Toronto LAN B | 45 | `192.168.1.128/26` | .129–.190 | 62 | .191 |
| Toronto LAN A | 29 | `192.168.1.192/27` | .193–.222 | 30 | .223 |
| Tokyo LAN B | 8 | `192.168.1.224/28` | .225–.238 | 14 | .239 |
| Router link | 2 | `192.168.1.240/30` | .241–.242 | 2 | .243 |

> **Memory aid:** Add **block sizes** to find the next start. Here, 128 + 64 + 32 = **224**. Count usable hosts only when checking capacity.

**Why /28 for eight hosts?** A /29 contains eight addresses in total but only six usable addresses.

**Check the allocation:** 128 + 64 + 32 + 16 + 4 = 244 addresses used. That leaves 12 addresses, `.244–.255`. They fit one more /30 at `.244` and a /29 at `.248`.
