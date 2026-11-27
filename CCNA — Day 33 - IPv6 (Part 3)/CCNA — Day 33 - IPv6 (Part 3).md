# CCNA — Day 33: IPv6 (Part 3)

## IPv6 Header

The IPv6 base header is a fixed **40 bytes** long.

| Field | Purpose |
| --- | --- |
| **Version** | Identifies IPv6 |
| **Traffic Class** | QoS marking |
| **Flow Label** | Identifies a specific traffic flow |
| **Payload Length** | Length of the encapsulated Layer 4 segment / payload |
| **Next Header** | Identifies the next header or encapsulated Layer 4 protocol |
| **Hop Limit** | Prevents packets circulating indefinitely; equivalent to IPv4 TTL |
| **Source Address** | 128-bit source IPv6 address |
| **Destination Address** | 128-bit destination IPv6 address |

Compared with IPv4, the base IPv6 header is simplified and has a fixed size.

---

## Solicited-Node Multicast Addresses

Each IPv6 unicast address has a corresponding **solicited-node multicast address**.

It is formed from:

```text
FF02::1:FF + last 6 hexadecimal digits of the unicast address
```

Example:

```text
Unicast:        2001:DB8::1234:5678
Last 6 hex:              345678

Solicited-node: FF02::1:FF34:5678
```

Solicited-node multicast allows IPv6 to reach the devices that might own a particular address without broadcasting to every device on the LAN.

---

## Neighbor Discovery Protocol

**NDP (Neighbor Discovery Protocol)** uses ICMPv6 and replaces several IPv4 functions, including ARP.

Important NDP messages:

| Message | ICMPv6 type | Purpose |
| --- | ---: | --- |
| **RS — Router Solicitation** | **133** | Host requests router information |
| **RA — Router Advertisement** | **134** | Router advertises network information |
| **NS — Neighbor Solicitation** | **135** | Finds a neighbor or checks address use |
| **NA — Neighbor Advertisement** | **136** | Responds with neighbor information |

---

## IPv6 Neighbor Resolution

To learn the Layer 2 address of a neighbor, a device sends an **NS** to the neighbor's **solicited-node multicast address**. The neighbor responds with an **NA**.

```text
Host A                         Host B
  |                               |
  |--- NS to solicited-node ----->|
  |<------------ NA --------------|
  |                               |
      Neighbor information learned
```

View the IPv6 neighbor table:

```text
R1# show ipv6 neighbor
```

---

## Router Solicitation and Advertisement

Hosts use RS and RA messages to discover IPv6 routers and network configuration information.

```text
RS destination: FF02::2   (all routers)
RA destination: FF02::1   (all nodes)
```

---

## SLAAC

**SLAAC** stands for **Stateless Address Auto-configuration**.

A host can use information in Router Advertisements to learn the IPv6 network prefix and create its own address without a stateful address server assigning the address.

The interface identifier can be generated using **EUI-64** or generated randomly.

```text
Host sends RS
      ↓
Router sends RA with prefix
      ↓
Host generates interface ID
      ↓
Host creates IPv6 address
```

- The router only sends RAs if **`ipv6 unicast-routing`** is enabled. Without it, SLAAC doesn't work.
- The host also learns its **default gateway** from the RA. It's the router's **link-local** address.

---

## Duplicate Address Detection

**DAD (Duplicate Address Detection)** checks whether another device on the local link is already using the IPv6 address a host intends to use.

DAD uses **NS/NA** messages. The device sends an NS for its own tentative address to its own solicited-node multicast group. An NA response indicates that the address is already in use.

---

## IPv6 Static Routes

IPv6 supports the same three basic static-route forms as IPv4.

The IPv6 default route is **`::/0`** (the same as `0.0.0.0/0` in IPv4):

```text
R1(config)# ipv6 route ::/0 2001:db8:a::1               ! recursive default route
R1(config)# ipv6 route ::/0 g0/1/0 2001:db8:b::1 2      ! fully specified, floating (AD 2)
```

| Type | Specified in route |
| --- | --- |
| **Directly attached** | Exit interface only |
| **Recursive** | Next-hop address only |
| **Fully specified** | Exit interface and next-hop address |

### Directly Attached

```text
R1(config)# ipv6 route DESTINATION-PREFIX/PREFIX-LENGTH EXIT-INTERFACE
```

A directly attached IPv6 static route using only the exit interface should not be used on an Ethernet interface; the command can be accepted but the route will not function correctly for normal Ethernet next-hop resolution.

### Recursive

```text
R1(config)# ipv6 route DESTINATION-PREFIX/PREFIX-LENGTH NEXT-HOP-IPV6
```

### Fully Specified

```text
R1(config)# ipv6 route DESTINATION-PREFIX/PREFIX-LENGTH EXIT-INTERFACE NEXT-HOP-IPV6
```

---

## Link-Local Next Hops

IPv6 link-local addresses are not added to the routing table as normal reachable prefixes.

If a link-local address is used as the next hop of a static route, the router must also know **which interface** to use because the same link-local address could exist on multiple links.

Therefore, use a **fully specified static route**:

```text
R1(config)# ipv6 route 2001:DB8:2::/64 g0/0 FE80::2
```

Without the interface, IOS rejects the command with "Interface has to be specified for a link-local nexthop". The exit interface goes **before** the next-hop address.

---

## IPv6 Floating Static Routes

Add an AD at the end. It must be higher than the primary route's AD (static = 1):

```text
R1(config)# ipv6 route DESTINATION-PREFIX/PREFIX-LENGTH EXIT-INTERFACE NEXT-HOP-IPV6 AD
R1(config)# ipv6 route 2001:db8:0:3::/64 s0/0/0 FE80::2 5        ! example: backup via R2
```

As with IPv4, the floating route doesn't show in `show ipv6 route` while the primary route is up. Check the config instead:

```text
R1# show running-config | include ipv6 route
```

A router with only link-local addresses (such as R2 in the lab) may not answer in `tracert`, because link-local addresses aren't routable. Traffic still passes through it.
