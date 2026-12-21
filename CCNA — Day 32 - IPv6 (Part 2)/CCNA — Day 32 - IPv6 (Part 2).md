# IPv6 (Part 2)

## 1. Modified EUI-64

**EUI-64 (Extended Unique Identifier)** generates a 64-bit interface ID from a 48-bit MAC address.

Example MAC: 00:11:22:33:44:55.

| Step | Result |
| --- | --- |
| Split the MAC in half | 001122 — 334455 |
| Insert FFFE in the middle | 0011:22FF:FE33:4455 |
| Invert the U/L bit (7th bit) | 0211:22FF:FE33:4455 |

The U/L bit is the second bit from the right in the first byte. Invert it by XOR with 0x02: 00 becomes 02; 02 becomes 00.

For MAC addresses:

- U/L = 0: Universally Administered Address (UAA).
- U/L = 1: Locally Administered Address (LAA).

Modified EUI-64 reverses this bit when forming the interface ID.

```
R1(config-if)# ipv6 address 2001:db8:0:1::/64 eui-64
```

Result: 2001:DB8:0:1:211:22FF:FE33:4455 (using the example MAC). Modern hosts may use randomized/privacy interface IDs rather than modified EUI-64.

## 2. IPv6 address types

| Type | Range | Purpose |
| --- | --- | --- |
| Global unicast (GUA) | Primarily 2000::/3 | Globally routable addresses |
| Unique local (ULA) | FC00::/7 | Private/internal IPv6 communications |
| Link-local (LLA) | FE80::/10 | Communication on one local link |
| Multicast | FF00::/8 | One-to-many |
| Anycast | Unicast address space | One-to-nearest of many |

IPv6 does not use broadcast. Multicast replaces many IPv4 broadcast functions.

### Global unicast vs unique local

A typical GUA: 48-bit global routing prefix + 16-bit subnet ID + 64-bit interface ID.

A locally generated ULA begins with FD (the FC half is not currently defined for local allocation).

| ULA portion | Bits |
| --- | ---: |
| FD | 8 |
| Random Global ID | 40 |
| Subnet ID | 16 |
| Interface ID | 64 |

Example: FD12:3456:789A:1::1/64. ULAs can be routed internally but are not intended for global Internet routing.

### Link-local

Link-local addresses are valid only on their own link. Routers do not forward packets with link-local source or destination addresses to another link.

- Reserved range: FE80::/10; addresses normally use FE80::/64 format.
- Cisco IOS normally generates a link-local address automatically when IPv6 is enabled on an interface.
- Used by NDP, routing protocols and IPv6 default gateways.

```
R1(config-if)# ipv6 enable
R1(config-if)# ipv6 address fe80::1 link-local
```

The first command enables IPv6 and creates an automatic LLA without requiring a GUA. The second explicitly sets the LLA. The same link-local address may be used on separate router interfaces, because link scope distinguishes them.

## 3. Multicast addresses

| Group | IPv6 link-local multicast | IPv4 equivalent |
| --- | --- | --- |
| All nodes | FF02::1 | 224.0.0.1 |
| All routers | FF02::2 | 224.0.0.2 |
| All OSPF routers | FF02::5 | 224.0.0.5 |
| OSPF DR/BDR | FF02::6 | 224.0.0.6 |
| RIP routers | FF02::9 | 224.0.0.9 |
| EIGRP routers | FF02::A | 224.0.0.10 |

### Multicast scopes

The fourth hexadecimal digit of an IPv6 multicast address identifies its scope (third digit = flags).

| Prefix example | Scope |
| --- | --- |
| FF01 | Interface-local |
| FF02 | Link-local |
| FF05 | Site-local |
| FF08 | Organization-local |
| FF0E | Global |

## 4. Anycast and special addresses

**Anycast:** the same unicast address is configured on multiple devices. Routing delivers a packet to the instance with the best path according to the routing table (not necessarily geographically closest).

```
R1(config-if)# ipv6 address 2001:db8:1:1::99/128 anycast
```

| Address | Meaning |
| --- | --- |
| :: | Unspecified address (no address assigned) |
| ::1 | Loopback address (local host) |

Inspect addresses and multicast group memberships using `show ipv6 interface g0/0`. Use `show ipv6 interface brief` to see interface addresses.
