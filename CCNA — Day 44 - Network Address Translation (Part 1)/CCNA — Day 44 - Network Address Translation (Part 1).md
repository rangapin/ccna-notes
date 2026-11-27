# CCNA — Day 44: Network Address Translation (Part 1)

## Private IPv4 Addresses

IPv4 does not provide enough globally unique addresses for every device that needs an IP address. **CIDR**, **private IPv4 addressing**, and **NAT** help conserve public IPv4 address space, while IPv6 is the long-term solution.

Private IPv4 addresses are defined in **RFC 1918**:

| Range | Prefix | Address range |
| --- | --- | --- |
| Private Class A range | `10.0.0.0/8` | `10.0.0.0 - 10.255.255.255` |
| Private Class B range | `172.16.0.0/12` | `172.16.0.0 - 172.31.255.255` |
| Private Class C range | `192.168.0.0/16` | `192.168.0.0 - 192.168.255.255` |

<br>
Private addresses can be reused in different private networks because they do not need to be globally unique. They **cannot be routed over the public Internet**.

---

## Network Address Translation

**NAT** stands for **Network Address Translation**. NAT modifies the source and/or destination IP address of packets.

A common use is allowing hosts with private IPv4 addresses to communicate with hosts on the Internet by translating their private source addresses to public addresses.

```text
Inside host                    NAT router                    Internet
192.168.0.167  ------------>      R1      ------------>      8.8.8.8

Source before NAT: 192.168.0.167
Source after NAT:  203.0.113.1
```

---

## Static NAT

**Static NAT** uses manually configured **one-to-one mappings** between inside local and inside global addresses.

| NAT term | Meaning |
| --- | --- |
| **Inside local** | Address of the inside host as seen from the inside network; usually the host's private address |
| **Inside global** | Address of the inside host as seen from the outside network; usually a public address |
| **Outside local** | Address of the outside host as seen from the inside network |
| **Outside global** | Address of the outside host as seen from the outside network |

<br>
For static source NAT:

```text
Inside local  <---- one-to-one mapping ---->  Inside global
192.168.0.167                              100.0.0.1
```

Traffic leaving the inside network has its source address translated from the **inside local** address to the **inside global** address. Return traffic sent to the inside global address is translated back to the inside local address.

Static NAT also allows an outside host to reach the inside host using its inside global address.

A major limitation is that every inside host needs its own public inside global address, so static NAT does not conserve public addresses well.

---

## Static NAT Configuration

Identify the inside interface:

```text
R1(config)# interface g0/1
R1(config-if)# ip nat inside
```

Identify the outside interface:

```text
R1(config)# interface g0/0
R1(config-if)# ip nat outside
```

Configure a static source NAT mapping:

```text
R1(config)# ip nat inside source static INSIDE-LOCAL-IP INSIDE-GLOBAL-IP
```

Example:

```text
R1(config)# ip nat inside source static 192.168.0.167 100.0.0.1
```

Without NAT, pings from private addresses to the Internet fail, because the ISP drops traffic with a private source IP.

---

## Verifying NAT

Display the NAT translation table:

```text
R1# show ip nat translations
```

The table includes:

```text
Inside global
Inside local
Outside local
Outside global
```

<br>
When only source NAT is being used, the **outside local** and **outside global** addresses are normally the same because the outside host's address is not being translated.

Display NAT statistics:

```text
R1# show ip nat statistics
```

This shows information such as inside/outside interfaces, active translations, hits, misses, and configured mappings.

Clear all dynamic NAT translation entries:

```text
R1# clear ip nat translation *
```

Static mappings show up in the table straight after configuration. When hosts send traffic, extra entries with protocol and ports are added (e.g. `udp ... 8.8.8.8:53` for DNS, `icmp` for pings). `clear ip nat translation *` removes those dynamic entries, but the **static mappings stay**.
