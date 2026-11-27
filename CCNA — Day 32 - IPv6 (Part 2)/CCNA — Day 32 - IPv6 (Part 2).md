# CCNA — Day 32: IPv6 (Part 2)

## Modified EUI-64

**EUI** stands for **Extended Unique Identifier**.

Modified EUI-64 can generate a 64-bit IPv6 interface identifier from a 48-bit MAC address.

The process is:

1. divide the MAC address in half
2. insert `FFFE` in the middle
3. invert the **7th bit**, the **U/L (Universal/Local) bit**

Example:

```text
MAC address:     1234.5678.9ABC

Split:           1234.56 | 78.9ABC
Insert FFFE:     1234.56FF.FE78.9ABC
Invert U/L bit:  1034.56FF.FE78.9ABC

Interface ID:    1034:56FF:FE78:9ABC
```

A MAC address with U/L bit **0** is a **UAA (Universally Administered Address)**. A U/L bit of **1** indicates an **LAA (Locally Administered Address)**.

Configure an IPv6 address using EUI-64:

```text
R1(config-if)# ipv6 address IPV6-PREFIX/PREFIX-LENGTH eui-64
R1(config-if)# ipv6 address 2001:db8::/64 eui-64       ! example: enter only the prefix
```

Find the interface's MAC with `show interfaces INTERFACE-ID`, and check the result with `show ipv6 interface brief`.

---

## Global Unicast Addresses

IPv6 **global unicast** addresses are comparable to public IPv4 addresses.

The original global-unicast range is **2000::/3**. Global unicast addressing now includes addresses not reserved for other purposes.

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

---

## Unique Local Addresses

IPv6 **unique local addresses** are comparable to private IPv4 addresses.

The reserved block is **FC00::/7**. Locally generated unique-local addresses begin with **FD**.

A unique-local address contains:

```text
FD | 40-bit Global ID | Subnet ID | 64-bit Interface ID
```

---

## Link-Local Addresses

The IPv6 link-local block is **FE80::/10**. Link-local addresses operate only on the local link and are not routed between networks.

IPv6 interfaces automatically use link-local addressing. An interface ID can be generated using EUI-64.

Enable IPv6 processing on an interface without manually assigning a global IPv6 address:

```text
R1(config-if)# ipv6 enable
```

`ipv6 enable` creates **only a link-local address**. The link-local address uses the same EUI-64 interface ID as a global EUI-64 address on that interface, but with the **FE80** prefix.

---

## IPv6 Addressing Methods

| Type | Communication pattern |
| --- | --- |
| **Unicast** | One-to-one |
| **Multicast** | One-to-many |
| **Anycast** | One-to-one-of-many |

IPv6 does **not** use broadcast addressing.

---

## Multicast Addresses

IPv6 multicast addresses use **FF00::/8**.

Important link-local multicast addresses include:

| Address | Group |
| --- | --- |
| `FF02::1` | All nodes |
| `FF02::2` | All routers |
| `FF02::5` | All OSPF routers |
| `FF02::6` | All OSPF DRs/BDRs |
| `FF02::9` | All RIP routers |
| `FF02::A` | All EIGRP routers |

### Multicast Scope

| Prefix | Scope |
| --- | --- |
| `FF01` | Interface-local |
| `FF02` | Link-local |
| `FF05` | Site-local |
| `FF08` | Organization-local |
| `FF0E` | Global |

---

## IPv4 and IPv6 Multicast Comparison

| Function | IPv4 | IPv6 |
| --- | --- | --- |
| All nodes | `224.0.0.1` | `FF02::1` |
| All routers | `224.0.0.2` | `FF02::2` |
| All OSPF routers | `224.0.0.5` | `FF02::5` |
| OSPF DR/BDR | `224.0.0.6` | `FF02::6` |
| RIP routers | `224.0.0.9` | `FF02::9` |
| EIGRP routers | `224.0.0.10` | `FF02::A` |

---

## Anycast

An **anycast** address is the same unicast address configured on multiple devices. Traffic is routed to one of those devices, normally the closest according to the routing table.

Configure an anycast address:

```text
R1(config-if)# ipv6 address IPV6-ADDRESS/PREFIX-LENGTH anycast
```

---

## Special IPv6 Addresses

| Address | Purpose |
| --- | --- |
| `::` | Unspecified address |
| `::1` | Loopback address |
