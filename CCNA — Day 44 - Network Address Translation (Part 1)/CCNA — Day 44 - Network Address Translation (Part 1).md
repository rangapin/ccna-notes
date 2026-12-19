# Network Address Translation (NAT) — Part 1

**NAT** translates IP addresses as packets cross a router, allowing private IPv4 networks to communicate with external networks using globally routable addresses.

## 1. Private IPv4 addresses

RFC 1918 defines private address ranges:

| Block | Range |
| --- | --- |
| 10.0.0.0/8 | 10.0.0.0–10.255.255.255 |
| 172.16.0.0/12 | 172.16.0.0–172.31.255.255 |
| 192.168.0.0/16 | 192.168.0.0–192.168.255.255 |

These addresses are routable privately, but not globally on the public Internet. NAT helps conserve public addresses, especially with overload (Day 45). NAT is not a substitute for a firewall.

## 2. Cisco NAT terminology

Example: PC1 (192.168.1.10) reaches a server (203.0.113.8). R1 translates PC1 to 198.51.100.10.

| Term | Meaning | Example |
| --- | --- | --- |
| Inside local | Inside host as seen internally | 192.168.1.10 |
| Inside global | Inside host as seen externally | 198.51.100.10 |
| Outside local | Outside host as seen internally | 203.0.113.8 |
| Outside global | Outside host as seen externally | 203.0.113.8 |

**Inside/outside** identifies the host's network; **local/global** identifies the perspective. Outside local and outside global are identical when only inside source NAT is used.

### What changes in the packet?

| Direction | Source IP | Destination IP |
| --- | --- | --- |
| Outbound before NAT | 192.168.1.10 | 203.0.113.8 |
| Outbound after NAT | 198.51.100.10 | 203.0.113.8 |
| Inbound before NAT | 203.0.113.8 | 198.51.100.10 |
| Inbound after NAT | 203.0.113.8 | 192.168.1.10 |

Outbound source NAT changes the source; on the return path the router reverses the mapping and changes the destination.

## 3. Static NAT configuration

Static NAT creates a fixed one-to-one mapping between an inside local and inside global address.

Example: G0/1 faces internal LAN; G0/0 faces upstream.

```
R1(config)# interface g0/1
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface g0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
R1(config)# ip nat inside source static 192.168.1.10 198.51.100.10
R1(config)# ip nat inside source static 192.168.1.20 198.51.100.20
```

Syntax: `ip nat inside source static inside-local-ip inside-global-ip`.

The translated addresses must be assigned/routed to the NAT router by the upstream network. R1 also needs appropriate routes to inside and outside networks. The example uses documentation-only external addresses.

Static NAT can support outside-initiated access to a mapped inside service if routing and security policy permit. It reserves one global address per mapped inside address.

## 4. Verify and remove

```
R1# show ip nat translations
Pro  Inside global       Inside local       Outside local  Outside global
---  198.51.100.10       192.168.1.10       ---            ---
```

A static mapping appears even before traffic is sent. Protocol-specific translations can appear after traffic is generated.

| Command | Purpose |
| --- | --- |
| `show ip nat translations` | Local/global translation mappings |
| `show ip nat statistics` | NAT interfaces, counters and active translations |
| `clear ip nat translation *` | Clears dynamic entries; static mappings remain |
| `no ip nat inside source static 192.168.1.10 198.51.100.10` | Removes the configured static mapping |

When ping fails, check inside/outside interface assignments, mapping order, routing and upstream return path.
