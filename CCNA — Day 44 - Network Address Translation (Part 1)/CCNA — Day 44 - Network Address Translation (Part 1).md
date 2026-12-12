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

> **Memory aid:** **10, 172.16–31, 192.168** pair with **/8, /12, /16**. Prefix lengths climb by four. Only the middle block needs a second-octet range.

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

| Host | Local: seen from inside | Global: seen from outside |
| --- | --- | --- |
| Inside host | **Inside local**: 192.168.0.167 | **Inside global**: 100.0.0.1 |
| Outside host | **Outside local**: 8.8.8.8 | **Outside global**: 8.8.8.8 |

> **Memory aid:** Read NAT terms in two steps. **Inside/outside** tells you whose address. **Local/global** tells you which side sees it.

Here, the outside address is the same in both columns because only the inside host’s address is translated.

## Follow the packet in both directions

| Direction | Field changed | Before NAT | After NAT |
| --- | --- | --- | --- |
| Outbound | Source IP | 192.168.0.167 | 100.0.0.1 |
| Return | Destination IP | 100.0.0.1 | 192.168.0.167 |

**Reading a reply:** `8.8.8.8` sends to `100.0.0.1`. R1 looks up that destination and rewrites it to `192.168.0.167`. The source stays `8.8.8.8`.

Because the mapping is permanent, the outside host can also initiate a connection when routing and filtering allow it.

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

```text
R1# show ip nat translations
Pro  Inside global  Inside local   Outside local  Outside global
---  100.0.0.1      192.168.0.167  ---            ---
```

The command takes **local first**, but the output displays **global first**. This static row exists before any traffic flows. The dashes mean the mapping isn’t tied to a particular outside host or protocol.

| Privileged EXEC command | Purpose |
| --- | --- |
| `show ip nat translations` | Inspect inside global, inside local, outside local and outside global addresses |
| `show ip nat statistics` | Check interfaces, mappings, active translations, hits and misses |
| `clear ip nat translation *` | Clear dynamic translation entries |
