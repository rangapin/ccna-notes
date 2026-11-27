# CCNA — Day 14: Subnetting (Part 2)

## Reusable Subnetting Rules

Subnetting borrows bits from the host portion and adds them to the network portion. The process is the same for historical Class A, B and C networks; calculate from the given parent prefix.

For parent prefix `p` and new prefix `q`:

- Borrowed bits: `b = q − p`.
- Equal-sized subnets: `2^b`; do not subtract two. Borrowing zero bits leaves the one original network.
- Host bits per subnet: `h = 32 − q`.
- Ordinary usable hosts: `2^h − 2`.
- Each additional borrowed bit doubles subnet count and halves total addresses per subnet.

To meet a subnet count, choose the smallest `b` with `2^b ≥ required subnets`. To meet a host count, choose the smallest `h` with `2^h − 2 ≥ required hosts`. If both are specified, both must fit within the parent block.

## Network, Broadcast and Step Size

1. Write the host address in binary and locate the prefix boundary.
2. Network address: preserve network bits; set all host bits to `0`.
3. Broadcast address: preserve network bits; set all host bits to `1`.
4. First usable = network + 1; last usable = broadcast − 1.
5. Next equal-sized subnet = broadcast + 1.

Apply host-bit changes across every affected octet, not only the last one.

Shortcut: the value of the last network bit gives the step in its octet. Equivalently, subtract that mask octet from 256. Network starts are multiples of this step; octets to its right are `0` for network addresses and `255` for broadcasts.

For `/26`, last-octet mask `192` gives step `64`: starts `.0, .64, .128, .192`. For `/23`, third-octet mask `254` gives step `2`: `172.16.0.0/23`, `172.16.2.0/23`, etc.

These ordinary host/broadcast rules have exceptions: `/31` supports two point-to-point endpoints; `/32` identifies one address.

## Worked Examples

Divide `192.168.1.0/24` into four subnets for 45 hosts each: borrow two bits for `/26`; each has 62 usable addresses.

| Network | Usable range | Broadcast |
| --- | --- | --- |
| `192.168.1.0/26` | `192.168.1.1–192.168.1.62` | `192.168.1.63` |
| `192.168.1.64/26` | `192.168.1.65–192.168.1.126` | `192.168.1.127` |
| `192.168.1.128/26` | `192.168.1.129–192.168.1.190` | `192.168.1.191` |
| `192.168.1.192/26` | `192.168.1.193–192.168.1.254` | `192.168.1.255` |

Five equal subnets from `192.168.255.0/24`: two borrowed bits give only four; three give eight `/27` subnets. Step `32`; starts `.0, .32, .64, .96, .128, .160, .192, .224`. Assign five and retain three.

| Parent and requirement | Borrowed bits | New prefix | Subnets | Usable hosts/subnet |
| --- | ---: | --- | ---: | ---: |
| `172.16.0.0/16`: 80 subnets | 7 | `/23` | 128 | 510 |
| `172.22.0.0/16`: 500 subnets | 9 | `/25` | 512 | 126 |
| `172.18.0.0/16`: 250 subnets, 250 hosts each | 8 | `/24` | 256 | 254 |

Borrowing may extend into the fourth octet even when the parent is a `/16`.

| Host | Step | Network | Broadcast |
| --- | --- | --- | --- |
| `192.168.5.57/27` | 32, fourth octet | `192.168.5.32/27` | `192.168.5.63` |
| `192.168.29.219/29` | 8, fourth octet | `192.168.29.216/29` | `192.168.29.223` |
| `172.25.217.192/21` | 8, third octet | `172.25.216.0/21` | `172.25.223.255` |

In the last example, third octet 217 falls between 216 and 223; the entire fourth octet is host bits.

## Mask Conversion

| Prefix | Mask |
| --- | --- |
| `/17` | `255.255.128.0` |
| `/18` | `255.255.192.0` |
| `/19` | `255.255.224.0` |
| `/20` | `255.255.240.0` |
| `/21` | `255.255.248.0` |
| `/22` | `255.255.252.0` |
| `/23` | `255.255.254.0` |
| `/24` | `255.255.255.0` |

For `/25–/32`, the same partial-octet values `128, 192, 224, 240, 248, 252, 254, 255` occur in the fourth octet. Cisco IOS `ip address` and IPv4 `ip route` configuration use dotted-decimal masks.
