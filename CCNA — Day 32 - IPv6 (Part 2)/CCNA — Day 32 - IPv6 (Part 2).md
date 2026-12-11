# CCNA — Day 32: IPv6 (Part 2)

## Modified EUI-64

**EUI** stands for **Extended Unique Identifier**.

Modified EUI-64 can generate a 64-bit IPv6 interface identifier from a 48-bit MAC address.

1. Split the MAC address into two 24-bit halves.
2. Insert `FFFE` between them.
3. Invert the **7th bit** from the left, the **U/L (Universal/Local) bit**.

```text
MAC address:     1234.5678.9ABC
Split:           123456 | 789ABC
Insert FFFE:     123456 | FFFE | 789ABC
Regroup:         1234:56FF:FE78:9ABC
Interface ID:    1034:56FF:FE78:9ABC
```

**Why does `12` become `10`?**

```text
Before:  00010010  = 12 in hex
After:   00010000  = 10 in hex
               ↑
            U/L bit
```

Only the seventh bit changes.

The result is the **64-bit interface ID**, not a complete IPv6 address.

A MAC address with U/L bit **0** is a **UAA (Universally Administered Address)**.

A U/L bit of **1** indicates an **LAA (Locally Administered Address)**.

Configure an IPv6 address using EUI-64:

```text
R1(config-if)# ipv6 address PREFIX/PREFIX-LENGTH eui-64
```

## Global Unicast Addresses

IPv6 **global unicast** addresses are comparable to public IPv4 addresses.

The original global-unicast range is **2000::/3**.

Global unicast addressing now includes addresses not reserved for other purposes.

A typical global unicast address is divided into:

| Section | Typical size |
| --- | ---: |
| Global routing prefix | **48 bits** |
| Subnet identifier | **16 bits** |
| Interface identifier | **64 bits** |

```text
|------ 48 bits ------|--16--|------------ 64 bits ------------|
 Global routing prefix Subnet        Interface identifier
```

## Unique Local Addresses

IPv6 **unique local addresses** are comparable to private IPv4 addresses.

The reserved block is **FC00::/7**.

Locally generated unique-local addresses begin with **FD**.

A unique-local address contains:

```text
FD | 40-bit Global ID | Subnet ID | 64-bit Interface ID
```

## Link-Local Addresses

The IPv6 link-local block is **FE80::/10**.

Link-local addresses operate only on the local link and are not routed between networks.

IPv6 interfaces automatically use link-local addressing.

An interface ID can be generated using EUI-64.

Enable IPv6 processing on an interface without manually assigning a global IPv6 address:

```text
R1(config-if)# ipv6 enable
```

## IPv6 Addressing Methods

| Type | Communication pattern |
| --- | --- |
| **Unicast** | One-to-one |
| **Multicast** | One-to-many |
| **Anycast** | One-to-one-of-many |

IPv6 does **not** use broadcast addressing.

## Multicast Addresses

IPv6 multicast addresses use **FF00::/8**.

### Link-local groups compared with IPv4

| Function | IPv4 | IPv6 |
| --- | --- | --- |
| All nodes | `224.0.0.1` | `FF02::1` |
| All routers | `224.0.0.2` | `FF02::2` |
| All OSPF routers | `224.0.0.5` | `FF02::5` |
| OSPF DR/BDR | `224.0.0.6` | `FF02::6` |
| RIP routers | `224.0.0.9` | `FF02::9` |
| EIGRP routers | `224.0.0.10` | `FF02::A` |

The IPv6 group for EIGRP ends in **A** because hexadecimal A equals decimal 10.

### Multicast Scope

| Prefix | Scope |
| --- | --- |
| `FF01` | Interface-local |
| `FF02` | Link-local |
| `FF05` | Site-local |
| `FF08` | Organization-local |
| `FF0E` | Global |

## Anycast

An **anycast** address is the same unicast address configured on multiple devices.

Traffic is routed to one of those devices, normally the closest according to the routing table.

Configure an anycast address:

```text
R1(config-if)# ipv6 address ADDRESS/PREFIX-LENGTH anycast
```

## Special IPv6 Addresses

| Address | Purpose |
| --- | --- |
| `::` | Unspecified address |
| `::1` | Loopback address |
