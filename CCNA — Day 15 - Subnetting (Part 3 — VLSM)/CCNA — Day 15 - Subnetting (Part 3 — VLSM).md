# Day 15 — Subnetting (Part 3 — VLSM)

## Fixed and Variable Subnet Sizes

**FLSM** (Fixed-Length Subnet Masks) gives every child subnet the same prefix length. **VLSM** (Variable-Length Subnet Masks) uses different prefix lengths so each network gets a block suited to its host count.

For an ordinary subnet, choose the fewest host bits `h` that satisfy `2^h − 2 ≥ required hosts`. The prefix is `32 − h`. Count router interfaces along with end hosts. A supported point-to-point link can also use a `/31`.

## Allocate VLSM Blocks

1. Sort the networks by required hosts, largest first.
2. Choose the smallest block that meets each requirement.
3. Start each block on a valid boundary for its prefix. Allocate within the parent prefix and check for overlap.

### Example — Five Networks From `192.168.1.0/24`

| Network | Required hosts | Subnet | Usable last octets | Broadcast last octet | Usable capacity |
| --- | ---: | --- | --- | ---: | ---: |
| Tokyo LAN A | 110 | `192.168.1.0/25` | 1–126 | 127 | 126 |
| Toronto LAN B | 45 | `192.168.1.128/26` | 129–190 | 191 | 62 |
| Toronto LAN A | 29 | `192.168.1.192/27` | 193–222 | 223 | 30 |
| Tokyo LAN B | 8 | `192.168.1.224/28` | 225–238 | 239 | 14 |
| Point-to-point link | 2 | `192.168.1.240/30` | 241–242 | 243 | 2 |

Tokyo LAN B needs **`/28`** because `/29` gives eight total addresses but only six usable. The allocation consumes `128 + 64 + 32 + 16 + 4 = 244` addresses. The remaining 12 form two aligned blocks, **`192.168.1.244/30`** and **`192.168.1.248/29`**.

## Boundaries in Larger Blocks

Use the same calculations when the prefix ends before the fourth octet. For **`10.217.182.223/11`**, the mask is `255.224.0.0`. The step is **32** in the second octet, and 217 falls in the **192–223** block.

| Result | Value |
| --- | --- |
| Network | `10.192.0.0/11` |
| First usable | `10.192.0.1` |
| Last usable | `10.223.255.254` |
| Broadcast | `10.223.255.255` |
| Usable hosts | `2^21 − 2 = 2,097,150` |
