# CCNA — Day 14: Subnetting (Part 2)

## Dividing a `/24` into `/26` Subnets

`192.168.1.0/24` must be divided into four subnets that support 45 hosts each. A `/26` provides **62 usable hosts**, so it is the correct size.

The first subnet begins at `192.168.1.0/26`. To find its broadcast address, set all host bits to `1`.

```text
Subnet 1
Network:   192.168.1.0/26
Broadcast: 192.168.1.63
Range:     192.168.1.0 - 192.168.1.63
```

The address immediately after a subnet's broadcast address is the network address of the next subnet.

| Subnet | Network address | Broadcast address | Full range |
| ---: | --- | --- | --- |
| 1 | `192.168.1.0/26` | `192.168.1.63` | `.0–.63` |
| 2 | `192.168.1.64/26` | `192.168.1.127` | `.64–.127` |
| 3 | `192.168.1.128/26` | `192.168.1.191` | `.128–.191` |
| 4 | `192.168.1.192/26` | `192.168.1.255` | `.192–.255` |

---

## Step Size

The value of the **last network bit** gives the subnet step size.

For `/26`, the final octet is:

```text
128   64 | 32   16   8   4   2   1
  1    1 |  0    0   0   0   0   0

Last network bit = 64
Step size = 64
```

So the network addresses are:

```text
0
64
128
192
```

---

## Borrowing Bits

Subnetting borrows bits from the host portion and adds them to the network portion.

The number of subnets created is:

```text
2^x = number of subnets

x = number of borrowed bits
```

Do **not** subtract 2 when calculating the number of subnets.

For a `/24`:

| Borrowed bits | New prefix | Possible subnets |
| ---: | ---: | ---: |
| 1 | `/25` | 2 |
| 2 | `/26` | 4 |
| 3 | `/27` | 8 |
| 4 | `/28` | 16 |

---

## Example — Create 5 Equal Subnets

Given:

```text
192.168.255.0/24
```

Create at least **5 equal-sized subnets**.

```text
Borrow 1 bit -> 2 subnets   not enough
Borrow 2 bits -> 4 subnets  not enough
Borrow 3 bits -> 8 subnets  enough
```

Therefore use `/27`.

A `/27` has a step size of **32**:

```text
192.168.255.0/27
192.168.255.32/27
192.168.255.64/27
192.168.255.96/27
192.168.255.128/27
192.168.255.160/27
192.168.255.192/27
192.168.255.224/27
```

Only five are required, but borrowing 3 bits creates eight possible subnets.

---

## Finding Which Subnet Contains a Host

To find the network address of a host's subnet, set all **host bits to `0`**.

### Example — `192.168.5.57/27`

A `/27` has a step size of **32**:

```text
0
32
64
96
128
160
192
224
```

`57` falls in the `32–63` range.

```text
Host:    192.168.5.57/27
Network: 192.168.5.32/27
```

### Example — `192.168.29.219/29`

A `/29` has a step size of **8**:

```text
200
208
216  <- network
224  <- next network
```

```text
Host:      192.168.29.219/29
Network:   192.168.29.216/29
Broadcast: 192.168.29.223
```

---

## Subnetting Class B Networks

The subnetting process is the same for Class A, B, and C networks. Class B networks simply provide more host bits to borrow.

Given:

```text
172.16.0.0/16
```

Create at least **80 subnets**.

```text
Borrow 1 bit ->   2 subnets -> /17
Borrow 2 bits ->   4        -> /18
Borrow 3 bits ->   8        -> /19
Borrow 4 bits ->  16        -> /20
Borrow 5 bits ->  32        -> /21
Borrow 6 bits ->  64        -> /22
Borrow 7 bits -> 128        -> /23
```

`/22` is too small because it creates only 64 subnets. `/23` creates 128, so use:

```text
/23 = 255.255.254.0
```

The step size is **2 in the third octet**:

```text
172.16.0.0/23
172.16.2.0/23
172.16.4.0/23
172.16.6.0/23
172.16.8.0/23
...
```

---

## Borrowing into the Fourth Octet

A Class B `/16` can borrow more than 8 bits.

To create **500 subnets** from `172.22.0.0/16`:

```text
2^8 = 256   not enough
2^9 = 512   enough
```

Borrowing 9 bits gives:

```text
/16 + 9 = /25
```

Therefore `/25` provides enough subnets.

---

## Balancing Subnet and Host Requirements

If both the number of required subnets and hosts per subnet are specified, **both conditions must be satisfied**.

Given `172.18.0.0/16`:

```text
Required subnets: 250
Required hosts:   250 per subnet
```

Borrow 8 bits:

```text
2^8 = 256 subnets
```

This produces `/24`, leaving 8 host bits:

```text
2^8 - 2 = 254 usable hosts
```

So `/24` satisfies both requirements.

---

## Finding a Class B Host's Subnet

Example:

```text
Host: 172.25.217.192/21
```

`/21` equals `255.255.248.0`, so the third-octet step size is **8**.

```text
200
208
216  <- network
224  <- next network
```

Therefore:

```text
Network: 172.25.216.0/21
```

---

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

Cisco IOS commonly requires the **dotted-decimal subnet mask** in commands, so prefix lengths and subnet masks should be convertible in both directions.
