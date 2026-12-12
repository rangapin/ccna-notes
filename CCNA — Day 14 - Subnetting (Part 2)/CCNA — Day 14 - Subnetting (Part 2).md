# CCNA — Day 14: Subnetting (Part 2)

## Divide a /24 into four /26 subnets

Each subnet needs **45 hosts**.

A /26 has **64 total addresses** and **62 usable addresses**.

For `192.168.1.0/24`, only the final octet changes:

| Network | Usable range | Broadcast |
| --- | --- | --- |
| `192.168.1.0/26` | .1–.62 | .63 |
| `192.168.1.64/26` | .65–.126 | .127 |
| `192.168.1.128/26` | .129–.190 | .191 |
| `192.168.1.192/26` | .193–.254 | .255 |

**Network:** set all host bits to 0.

**Broadcast:** set all host bits to 1.

**Next network:** add 1 to the previous broadcast address.

## Step Size

The value of the **last network bit** gives the subnet step size.

For `/26`, the final octet is:

```text
128   64 | 32   16   8   4   2   1
  1    1 |  0    0   0   0   0   0

Last network bit = 64
Step size = 64
```

Count by 64 in the fourth octet: **0, 64, 128, 192**.

## Borrowing Bits

Subnetting borrows bits from the host portion and adds them to the network portion.

**Borrowed bits** determine how many subnets you get. **Remaining host bits** determine how many addresses each contains.

For example, /24 → /27 borrows 3 bits and leaves 5. That gives **2³ = 8 subnets**, each with **2⁵ − 2 = 30 usable hosts**. Subtract two only from the address count for an ordinary LAN.

For a `/24`:

| Borrowed bits | New prefix | Possible subnets |
| ---: | ---: | ---: |
| 1 | `/25` | 2 |
| 2 | `/26` | 4 |
| 3 | `/27` | 8 |
| 4 | `/28` | 16 |

## Create at least five equal subnets

Start with `192.168.255.0/24`.

Borrowing two bits creates only four subnets.

Borrowing **three bits** gives 2³ = **8 subnets**, so the new prefix is **/27**.

With a step of 32, the possible network addresses end in:

```text
.0   .32   .64   .96   .128   .160   .192   .224
```

Only five of the eight are required.

## Find the subnet containing a host

Find the last subnet boundary that doesn’t exceed the host’s value.

The broadcast is **one address before the next network**.

| Host | Step | Network | Broadcast |
| --- | ---: | --- | --- |
| `192.168.5.57/27` | 32 | `192.168.5.32/27` | `192.168.5.63` |
| `192.168.29.219/29` | 8 | `192.168.29.216/29` | `192.168.29.223` |

For the /29, 219 falls between the boundaries **216** and **224**.

The block ends at 223, not 224.

## Borrow bits from a /16

The method stays the same when the prefix ends in the third octet.

### At least 80 subnets from 172.16.0.0/16

Six borrowed bits give 64 subnets, which isn’t enough.

Seven give **128 subnets** → /16 + 7 = **/23**.

The mask is `255.255.254.0`, so the step is **2 in the third octet**.

```text
172.16.0.0/23
172.16.2.0/23
172.16.4.0/23
172.16.6.0/23
172.16.8.0/23
```

### At least 500 subnets from 172.22.0.0/16

Borrowing eight bits gives only 256 subnets.

Borrowing **nine bits** extends into the fourth octet: /16 + 9 = **/25**, giving 512 subnets.

### 250 subnets with 250 hosts each from 172.18.0.0/16

Check **both** requirements before accepting a prefix.

| Check for /24 | Calculation | Result |
| --- | --- | --- |
| Subnets | 8 borrowed bits → 2⁸ | 256 subnets |
| Usable hosts per subnet | 8 remaining bits → 2⁸ − 2 | 254 hosts |

A /24 meets both requirements.

## Find the subnet of 172.25.217.192/21

The mask is `255.255.248.0`. Work in the **third octet** because that’s where the prefix ends.

1. Step = 256 − 248 = **8**.
2. Round 217 down to a multiple of 8. That gives **216**.
3. The next block starts at 216 + 8 = **224**. Go back one address for the broadcast.

```text
Network:      172.25.216.0/21
Broadcast:    172.25.223.255
Next network: 172.25.224.0/21
```

**Usable range:** `172.25.216.1` to `172.25.223.254`. The fourth octet is entirely host bits, so it runs from 0 to 255 within each third-octet value.

## Useful Class B Masks

| Prefix | Subnet mask |
| ---: | --- |
| `/17` | `255.255.128.0` |
| `/18` | `255.255.192.0` |
| `/19` | `255.255.224.0` |
| `/20` | `255.255.240.0` |
| `/21` | `255.255.248.0` |
| `/22` | `255.255.252.0` |
| `/23` | `255.255.254.0` |
| `/24` | `255.255.255.0` |

> **Memory aid:** Reuse the /25–/32 mask sequence one octet to the left. **/21 = /29 − 8**, so 248 moves from the fourth octet to the third.

Cisco IOS commonly requires the **dotted-decimal subnet mask** in commands, so prefix lengths and subnet masks should be convertible in both directions.
