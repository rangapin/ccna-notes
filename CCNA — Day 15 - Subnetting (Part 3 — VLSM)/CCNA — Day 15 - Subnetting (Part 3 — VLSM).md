# CCNA — Day 15: Subnetting (Part 3 — VLSM)

## Subnetting Any Parent Block

The process is the same for historical Class A, B and C networks. Start from the supplied prefix.

- Borrowed bits `b = new prefix − parent prefix`; subnet count `2^b`.
- Host bits `h = 32 − new prefix`; ordinary usable hosts `2^h − 2`.
- Choose enough subnet bits and host bits to satisfy both requirements.
- Network: host bits all `0`; broadcast: all `1`. First/last usable are network + 1 and broadcast − 1.

Examples:

| Parent and requirement | Prefix/mask | Result |
| --- | --- | --- |
| `172.30.0.0/16`: 100 subnets, ≥500 hosts each | `/23`, `255.255.254.0` | 7 borrowed bits → 128 subnets; 9 host bits → 510 hosts |
| `172.30.0.0/16`: ≥1,000 hosts/subnet | `/22`, `255.255.252.0` | 10 host bits → 1,022 hosts; 6 borrowed bits → 64 subnets |
| `10.0.0.0/8`: 2,000 subnets | `/19`, `255.255.224.0` | 11 borrowed bits → 2,048 subnets; 13 host bits → 8,190 hosts |

## Finding Address Ranges Across Octets

The last network bit determines the step in its octet; all bits to its right are host bits, including later octets.

Example: `10.217.182.223/11` has mask `255.224.0.0`, step 32 in the second octet. 217 falls in the `192–223` block:

| Item | Value |
| --- | --- |
| Network | `10.192.0.0/11` |
| First usable | `10.192.0.1` |
| Broadcast | `10.223.255.255` |
| Last usable | `10.223.255.254` |
| Usable hosts | `2^21 − 2 = 2,097,150` |

The same method puts `172.21.111.201/20` in `172.21.96.0/20`; `192.168.91.78/26` has broadcast `192.168.91.127`. Dividing `172.16.0.0/16` into four `/18` subnets gives second-subnet network `172.16.64.0` and broadcast `172.16.127.255`.

## FLSM and VLSM

FLSM (Fixed-Length Subnet Masks) means that all of the subnets use the same prefix length.

VLSM (Variable-Length Subnet Masks) is the process of creating subnets of different sizes, to make your use of network addresses more efficient.

VLSM steps:

1. Sort requirements from largest to smallest, including gateway/interface addresses.
2. Assign the largest subnet at the start of the address space.
3. Choose the smallest suitable block for the next requirement and assign it after the previous block.
4. Repeat until all subnets are assigned.

Choose host bits using `2^h − 2 ≥ required hosts` for ordinary LANs. Each network must start on a boundary valid for its prefix, fit inside the parent, and not overlap another subnet. Allocating largest first from an aligned parent makes this straightforward.

## VLSM Example

Parent: `192.168.1.0/24`. All abbreviated addresses below begin `192.168.1.`.

| Network | Required hosts | Subnet | Usable range | Broadcast | Capacity |
| --- | ---: | --- | --- | --- | ---: |
| Tokyo LAN A | 110 | `192.168.1.0/25` | `.1–.126` | `.127` | 126 |
| Toronto LAN B | 45 | `192.168.1.128/26` | `.129–.190` | `.191` | 62 |
| Toronto LAN A | 29 | `192.168.1.192/27` | `.193–.222` | `.223` | 30 |
| Tokyo LAN B | 8 | `192.168.1.224/28` | `.225–.238` | `.239` | 14 |
| Point-to-point link | 2 | `192.168.1.240/30` | `.241–.242` | `.243` | 2 |

- FLSM would require at least eight `/27` blocks to supply five subnets, but each supports only 30 hosts: too small for the 110- and 45-host LANs.
- Eight hosts require `/28`; `/29` has eight total addresses but only six usable.
- The lesson uses `/30` for the two-host link. A supported point-to-point `/31` is also valid when the requirements permit it; follow the stated addressing rules.
- Remaining addresses `192.168.1.244–192.168.1.255` can form further aligned subnets; they are not one arbitrary-size subnet.
