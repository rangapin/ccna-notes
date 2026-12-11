# CCNA — Day 44: Network Address Translation (Part 1)

## Private IPv4 Addresses

IPv4 does not provide enough globally unique addresses for every device that needs an IP address.

**CIDR**, **private IPv4 addressing**, and **NAT** help conserve public IPv4 address space, while IPv6 is the long-term solution.

Private IPv4 addresses are defined in **RFC 1918**:

| Range | Prefix | Address range |
| --- | --- | --- |
| Private Class A range | `10.0.0.0/8` | `10.0.0.0 - 10.255.255.255` |
| Private Class B range | `172.16.0.0/12` | `172.16.0.0 - 172.31.255.255` |
| Private Class C range | `192.168.0.0/16` | `192.168.0.0 - 192.168.255.255` |

Private addresses can be reused in different private networks because they do not need to be globally unique.

They **cannot be routed over the public Internet**.

## Network Address Translation

**NAT** stands for **Network Address Translation**.

NAT modifies the source and/or destination IP address of packets.

A common use is allowing hosts with private IPv4 addresses to communicate with hosts on the Internet by translating their private source addresses to public addresses.

```text
Inside host              R1                 Outside host
192.168.0.167 ────── NAT router ─────────── 8.8.8.8
```

## Static NAT

**Static NAT** creates a permanent, manually configured **one-to-one mapping**.

The example below maps `192.168.0.167` to `100.0.0.1`.

## Read the four NAT terms

**Inside or outside** identifies which host the address belongs to.

**Local or global** identifies where that address is seen.

| Host | Local: seen from inside | Global: seen from outside |
| --- | --- | --- |
| Inside host | **Inside local**: 192.168.0.167 | **Inside global**: 100.0.0.1 |
| Outside host | **Outside local**: 8.8.8.8 | **Outside global**: 8.8.8.8 |

Here, the outside address is the same in both columns because only the inside host’s address is translated.

## Follow the packet in both directions

| Direction | Field changed | Before NAT | After NAT |
| --- | --- | --- | --- |
| Outbound | Source IP | 192.168.0.167 | 100.0.0.1 |
| Return | Destination IP | 100.0.0.1 | 192.168.0.167 |

An outside host can also initiate traffic to the inside host using its inside global address.

**Limitation:** every mapped host needs its own public address.

## Static NAT Configuration

Mark G0/1 as the inside interface and G0/0 as the outside interface.

```text
R1(config)# interface g0/1
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface g0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
```

Enter the **inside local first**, then the **inside global**:

```text
R1(config)# ip nat inside source static 192.168.0.167 100.0.0.1
```

## Verify NAT

| Privileged EXEC command | Purpose |
| --- | --- |
| `show ip nat translations` | Inspect inside global, inside local, outside local and outside global addresses |
| `show ip nat statistics` | Check interfaces, mappings, active translations, hits and misses |
| `clear ip nat translation *` | Clear dynamic translation entries |
