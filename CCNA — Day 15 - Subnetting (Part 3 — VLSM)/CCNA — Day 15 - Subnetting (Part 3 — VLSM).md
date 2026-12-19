# Subnetting (Part 3)

**Variable Length Subnet Masks (VLSM)** divide one address block into subnets of different sizes, reducing wasted addresses.

## 1. Allocate largest subnets first

Given 192.168.1.0/24 and five networks needing 110, 45, 29, 8 and 2 hosts:

1. Sort networks from largest to smallest.
2. Select the smallest prefix that accommodates each host requirement.
3. Allocate each subnet at the next available valid network boundary.
4. Ensure the address ranges do not overlap and remain inside the original block.

| Hosts needed | Host bits | Prefix | Usable hosts | Block size |
| ---: | ---: | --- | ---: | ---: |
| 110 | 7 | /25 | 126 | 128 |
| 45 | 6 | /26 | 62 | 64 |
| 29 | 5 | /27 | 30 | 32 |
| 8 | 4 | /28 | 14 | 16 |
| 2 | 2 | /30 | 2 | 4 |

An eight-host network requires /28, not /29, because /29 has only six traditional usable addresses.

## 2. Work through the allocation

All addresses below begin with 192.168.1.

| Network | First usable | Last usable | Broadcast |
| --- | --- | --- | --- |
| .0/25 | .1 | .126 | .127 |
| .128/26 | .129 | .190 | .191 |
| .192/27 | .193 | .222 | .223 |
| .224/28 | .225 | .238 | .239 |
| .240/30 | .241 | .242 | .243 |

**Remaining:** .244–.255, available for correctly aligned smaller blocks.

A gateway may use any available host address; first or last usable is only a convention.

### Why allocate largest first?

A /25 must start at .0 or .128. Placing small subnets in both halves of a /24 can leave no aligned /25, even if enough total addresses remain.

VLSM requires routing protocols that carry prefix lengths.

## 3. Practice the method across octets

For 10.217.43.5/11:

- /11 mask = 255.224.0.0.
- Block size = 32 in the second octet.
- 217 falls within the block beginning at 192 and ending at 223.

| Result | Value |
| --- | --- |
| Network | 10.192.0.0/11 |
| Broadcast | 10.223.255.255 |
| First usable | 10.192.0.1 |
| Last usable | 10.223.255.254 |
| Usable hosts | 2²¹ − 2 = 2,097,150 |

Use the same method for every prefix: find the boundary octet, calculate the block size, identify the network, then calculate the broadcast and usable range.
