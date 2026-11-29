# Day 14 — Subnetting (Part 2)

## Size Equal Subnets

| Quantity | Calculation |
| --- | --- |
| Borrowed bits | New prefix − parent prefix |
| Number of equal subnets | `2^borrowed_bits` |
| Host bits per subnet | 32 − new prefix |
| Ordinary usable hosts per subnet | `2^host_bits − 2` |

Choose a prefix that meets both the number of subnets and their host capacity. Count all child subnets, including the first and last.

**Example** — For 250 subnets of at least 250 hosts from `172.18.0.0/16`, borrow eight bits for **`/24`**. This gives **256 subnets** with **254 usable hosts** each.

## Find a Host's Subnet

1. Convert the prefix to a mask and find the octet where network bits end and host bits begin.
2. For a partial octet, calculate the **step** as `256 − mask octet`. The subnet begins at the greatest multiple of that step at or below the address octet.
3. Set all later octets to `0` for the network address. For the broadcast, use the last value in the step and set all later octets to `255`.
4. For an ordinary subnet, the usable range is **network + 1** through **broadcast − 1**. The next subnet starts at **broadcast + 1**.

When the prefix ends on an octet boundary, such as `/24`, every remaining octet is entirely host bits. In binary, keep the prefix and set all host bits to `0` for the network or `1` for the broadcast.

### Example — `172.25.217.192/21`

The mask is `255.255.248.0`, so the step is `256 − 248 = 8` in the **third octet**. The value 217 falls in the block 216–223. The fourth octet is entirely host bits.

| Result | Value |
| --- | --- |
| Network | `172.25.216.0/21` |
| First usable | `172.25.216.1` |
| Last usable | `172.25.223.254` |
| Broadcast | `172.25.223.255` |
| Next subnet | `172.25.224.0/21` |
| Usable hosts | `2^11 − 2 = 2046` |

## Mask Octet Values

| Network bits in the octet | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Decimal mask value | 128 | 192 | 224 | 240 | 248 | 252 | 254 | 255 |

A `/21` has two full octets and five network bits in the third octet. A `/29` has three full octets and five network bits in the fourth. IOS IPv4 configuration uses the dotted-decimal mask.
