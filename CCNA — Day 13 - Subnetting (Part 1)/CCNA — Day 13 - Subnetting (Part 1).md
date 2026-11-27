# CCNA — Day 13: Subnetting (Part 1)

## Classful Addressing and CIDR

Historical classful addressing fixed prefixes by class:

| Class | Leading bits | First octet | Prefix | Total addresses/network |
| --- | --- | --- | --- | ---: |
| A | `0` | 0–127 | `/8` | 16,777,216 |
| B | `10` | 128–191 | `/16` | 65,536 |
| C | `110` | 192–223 | `/24` | 256 |
| D | `1110` | 224–239 | Multicast | — |
| E | `1111` | 240–255 | Reserved | — |

These are class-pattern ranges, not a list of assignable addresses; for example `0.0.0.0/8` and loopback `127.0.0.0/8` are special. Class patterns allow 128 A, 16,384 B and 2,097,152 C networks before exclusions.

A point-to-point network is a direct, dedicated connection between two routers. Giving it a `/24` reserves 256 addresses: network, broadcast, two endpoints, and 252 unused. Similarly, 5,000 hosts exceeded a Class C network but left about 60,000 addresses unused in a Class B network.

CIDR (Classless Inter-Domain Routing), introduced by the IETF (Internet Engineering Task Force) in 1993, replaced classful addressing's fixed-prefix requirements. CIDR notation writes an address and prefix length, such as `203.0.113.0/30`.

Subnetting is dividing a larger network into smaller networks, called subnetworks or subnets. The supplied prefix, rather than the old address class, defines the network boundary.

IANA (Internet Assigned Numbers Authority) coordinates IP address space; allocations pass through regional registries and providers, rather than IANA directly assigning classful networks to companies today.

## Prefixes, Masks and Capacity

An IPv4 address has 32 bits. Prefix length is the number of network bits; remaining bits are host bits. Masks contain contiguous network `1` bits followed by host `0` bits.

- Host bits: `h = 32 − prefix length`.
- Total addresses: `2^h`.
- Ordinary usable host addresses: `2^h − 2`, excluding network (host bits all `0`) and broadcast (all `1`).
- Increasing the prefix by one halves the address block.

| Prefix | Dotted-decimal mask | Host bits | Usable addresses |
| --- | --- | ---: | ---: |
| `/24` | `255.255.255.0` | 8 | 254 |
| `/25` | `255.255.255.128` | 7 | 126 |
| `/26` | `255.255.255.192` | 6 | 62 |
| `/27` | `255.255.255.224` | 5 | 30 |
| `/28` | `255.255.255.240` | 4 | 14 |
| `/29` | `255.255.255.248` | 3 | 6 |
| `/30` | `255.255.255.252` | 2 | 2 |
| `/31` | `255.255.255.254` | 1 | 2 on a supported point-to-point link |
| `/32` | `255.255.255.255` | 0 | One exact address |

The subtract-two formula does not apply to `/31` point-to-point use or `/32` host routes.

## Point-to-Point Examples

- `203.0.113.0/30`: network `.0`, endpoints `.1` and `.2`, broadcast `.3`. Addresses `.4–.255` remain available for other subnets.
- `203.0.113.0/31`: endpoints `.0` and `.1`; neither is reserved as a traditional network/broadcast address on this point-to-point link. Both ends must support `/31`.
- `/32` identifies one host, as in local or host-specific static routes; it cannot provide two endpoints. It also has interface uses such as loopbacks, covered later.

## Choosing a Subnet Size

Choose the fewest host bits `h` satisfying `2^h − 2 ≥ required hosts`; use prefix `32 − h`. Include all required interface addresses, such as the gateway, in the host count.

Example: divide `192.168.1.0/24` into four subnets supporting 45 hosts each (including the router). `/27` supports only 30; `/26` supports 62, so choose `/26`.

Find the broadcast by setting host bits to `1`; the next address begins the next equally sized subnet. The four networks start at `192.168.1.0`, `.64`, `.128`, and `.192`, all `/26`. Unused host capacity leaves room for growth.
