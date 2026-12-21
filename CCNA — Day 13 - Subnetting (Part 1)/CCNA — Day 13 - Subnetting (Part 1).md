# Subnetting (Part 1)

**Subnetting** divides a larger IPv4 network into smaller networks by extending the network prefix into the host portion of the address.

## 1. Why classful addressing was inefficient

Classful addressing used fixed masks: Class A /8, Class B /16 and Class C /24.

A company needing 300 addresses could not fit into one Class C network (254 usable). A Class B network would waste thousands of addresses (65,534 usable).

**Classless Inter-Domain Routing (CIDR)**, introduced in 1993, allows flexible prefix lengths. A /23 provides 510 usable addresses. Modern routing uses prefixes, not address classes.

## 2. Prefix length and subnet capacity

An IPv4 address has 32 bits.

- Prefix length = network bits.
- Host bits = 32 − prefix length.
- Total addresses = 2 to the power of host bits.
- Traditional usable hosts = total addresses − 2 (network and broadcast addresses).

| Prefix | Subnet mask | Total addresses | Usable hosts |
| --- | --- | ---: | ---: |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /31 | 255.255.255.254 | 2 | 2 on point-to-point links |
| /32 | 255.255.255.255 | 1 | Single address |

**Exceptions:**
- /31: two usable addresses on a point-to-point link (e.g. 10.0.0.0 and 10.0.0.1).
- /32: one specific address, e.g. a host route or loopback.

## 3. Network, broadcast and host addresses

The network address has all host bits set to 0; the broadcast address has all host bits set to 1.

Consider 192.168.1.0/25. Its last octet has one network bit followed by seven host bits.

| Address type | Last octet in binary | Address |
| --- | --- | --- |
| Network | 00000000 | 192.168.1.0 |
| First usable | 00000001 | 192.168.1.1 |
| Last usable | 01111110 | 192.168.1.126 |
| Broadcast | 01111111 | 192.168.1.127 |

The other /25 subnet is 192.168.1.128/25, whose broadcast is 192.168.1.255.

## 4. Borrowing host bits

Starting with 192.168.1.0/24, borrow two host bits to create /26 networks.

Two borrowed bits create four equal subnets (2²). Six remaining host bits provide 64 addresses, of which 62 are usable per subnet.

| Subnet | Network | First host | Last host | Broadcast |
| --- | --- | --- | --- | --- |
| 1 | .0/26 | .1 | .62 | .63 |
| 2 | .64/26 | .65 | .126 | .127 |
| 3 | .128/26 | .129 | .190 | .191 |
| 4 | .192/26 | .193 | .254 | .255 |

All addresses begin with 192.168.1.

Borrowing additional host bits doubles the number of subnets while halving the number of addresses per subnet.

## 5. Choose a prefix for the required hosts

For 50 hosts, /27 (30 usable) is too small; /26 (62 usable) fits. Include the gateway and infrastructure in the host requirement.

A traditional point-to-point router link uses /30 (two usable addresses); /31 is also possible when supported.
