# Subnetting (Part 2)

The method is the same for any prefix: identify the octet containing the network/host boundary.

## 1. Convert prefix lengths to subnet masks

A subnet mask contains consecutive 1 bits followed by consecutive 0 bits.

| Network bits in an octet | Binary | Decimal | Block size |
| ---: | --- | ---: | ---: |
| 0 | 00000000 | 0 | 256 |
| 1 | 10000000 | 128 | 128 |
| 2 | 11000000 | 192 | 64 |
| 3 | 11100000 | 224 | 32 |
| 4 | 11110000 | 240 | 16 |
| 5 | 11111000 | 248 | 8 |
| 6 | 11111100 | 252 | 4 |
| 7 | 11111110 | 254 | 2 |
| 8 | 11111111 | 255 | 1 |

Example: /21 = 8 + 8 + 5 network bits → 255.255.248.0. The third octet contains the network/host boundary.

The **block size** in the relevant octet is 256 minus its mask value. For /21, the block size is 8.

## 2. Find the subnet of any address

For 172.16.189.55/21:

1. Mask: 255.255.248.0.
2. Relevant octet: third, with value 189.
3. Block size: 256 − 248 = 8.
4. Multiples of 8 surrounding 189: 184 and 192.
5. Network begins at 172.16.184.0; the next network begins at 172.16.192.0.

| Result | Value |
| --- | --- |
| Network | 172.16.184.0/21 |
| Broadcast | 172.16.191.255 |
| First usable host | 172.16.184.1 |
| Last usable host | 172.16.191.254 |
| Usable hosts | 2¹¹ − 2 = 2,046 |

All octets after the boundary octet are 0 in the network address and 255 in the broadcast address.

The broadcast address is one address before the next network, not simply the final address of the original /24.

### Binary method

In the third octet:

```
IP:    10111101  (189)
Mask:  11111000  (248)
AND:   10111000  (184)
```

Performing a bitwise AND of the address and mask gives the network address. Set all host bits to 1 to obtain the broadcast.

## 3. Calculate the number of subnets

The number of subnets depends on the **original prefix**, not on an assumed address class.

For 172.16.0.0/16 divided into /21 networks:

- Borrowed bits: 21 − 16 = 5.
- Number of subnets: 2⁵ = 32.
- Remaining host bits: 32 − 21 = 11.
- Usable hosts per subnet: 2¹¹ − 2 = 2,046.

Subnet zero and the all-ones subnet are usable in modern networking.

## 4. Choose a prefix for a required number of subnets

Example: divide 10.0.0.0/8 into at least 100 equal subnets.

- 2⁶ = 64 (not enough).
- 2⁷ = 128 (enough).
- New prefix: /8 + 7 = /15.
- Mask: 255.254.0.0.
- Each subnet has 17 host bits, or 131,070 usable addresses.

The first networks are 10.0.0.0/15, 10.2.0.0/15, 10.4.0.0/15, etc.

## 5. Check network alignment

A network address must be a multiple of the block size in the relevant octet.

| Address | Block size | Network |
| --- | ---: | --- |
| 192.168.84.216/27 | 32 | 192.168.84.192/27 |
| 192.168.84.216/29 | 8 | 192.168.84.216/29 |

.216 is a host address in the /27 (broadcast .223), but an aligned network address in the /29.
