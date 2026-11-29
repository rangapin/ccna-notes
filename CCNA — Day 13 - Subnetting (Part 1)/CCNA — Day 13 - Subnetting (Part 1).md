# Day 13 — Subnetting (Part 1)

## Classless Addressing

**Subnetting** divides a larger IP block into smaller networks. **CIDR** (Classless Inter-Domain Routing) writes the network boundary explicitly, such as `192.168.1.0/26`. Historical Class A, B and C defaults were `/8`, `/16` and `/24`.

For prefix length `p`, there are `h = 32 − p` host bits. The block contains **`2^h` total addresses**. Ordinary subnets reserve the first and last addresses for the network and broadcast, so **`2^h − 2` are usable**. Adding one prefix bit halves the block size.

| Prefix | Mask | Ordinary usable hosts |
| --- | --- | ---: |
| `/24` | `255.255.255.0` | 254 |
| `/25` | `255.255.255.128` | 126 |
| `/26` | `255.255.255.192` | 62 |
| `/27` | `255.255.255.224` | 30 |
| `/28` | `255.255.255.240` | 14 |
| `/29` | `255.255.255.248` | 6 |
| `/30` | `255.255.255.252` | 2 |

### Point-to-Point and Host Prefixes

- **`/30`** (`255.255.255.252`) — Four addresses. In `203.0.113.0/30`, `.1` and `.2` are usable.
- **`/31`** (`255.255.255.254`) — Both addresses are usable on a supported point-to-point link. In `203.0.113.0/31`, the endpoints are `.0` and `.1`.
- **`/32`** (`255.255.255.255`) — One exact address, used for host routes and loopback interfaces.

## Example — Four LANs With 45 Hosts Each

Divide `192.168.1.0/24` into four equal subnets. Include each gateway in the 45-address requirement.

1. Five host bits give `2^5 − 2 = 30` usable addresses. Six give **62**, so choose `/26`.
2. Moving from `/24` to `/26` borrows two bits, giving `2^2 = 4` subnets.
3. Each block has `2^6 = 64` addresses. Start at `.0` and advance by 64.

| Subnet | First usable | Last usable | Broadcast |
| --- | --- | --- | --- |
| `192.168.1.0/26` | `192.168.1.1` | `192.168.1.62` | `192.168.1.63` |
| `192.168.1.64/26` | `192.168.1.65` | `192.168.1.126` | `192.168.1.127` |
| `192.168.1.128/26` | `192.168.1.129` | `192.168.1.190` | `192.168.1.191` |
| `192.168.1.192/26` | `192.168.1.193` | `192.168.1.254` | `192.168.1.255` |
