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

## Solicited-Node Multicast Addresses

Each IPv6 unicast address has a corresponding **solicited-node multicast address**.

Keep the **last six hexadecimal digits** of the unicast address.

Append them to `FF02::1:FF`, keeping four digits per quartet.

```text
Unicast:          2001:DB8::1234:5678
Last six digits:  34:5678
Solicited-node:   FF02::1:FF34:5678
```

Solicited-node multicast allows IPv6 to reach the devices that might own a particular address without broadcasting to every device on the LAN.

## Neighbor Discovery Protocol

**NDP (Neighbor Discovery Protocol)** uses ICMPv6 and replaces several IPv4 functions, including ARP.

**RS and RA** discover routers and network settings.

**NS and NA** resolve neighbours and check whether an address is already in use.

| Message | ICMPv6 type | Purpose |
| --- | ---: | --- |
| **RS — Router Solicitation** | **133** | Host requests router information |
| **RA — Router Advertisement** | **134** | Router advertises network information |
| **NS — Neighbor Solicitation** | **135** | Finds a neighbor or checks address use |
| **NA — Neighbor Advertisement** | **136** | Responds with neighbor information |

## IPv6 Neighbor Resolution

To learn the Layer 2 address of a neighbor, a device sends an **NS** to the neighbor's **solicited-node multicast address**.

The neighbor responds with an **NA**.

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

## Router Solicitation and Advertisement

Hosts use RS and RA messages to discover IPv6 routers and network configuration information.

```text
RS destination: FF02::2   (all routers)
RA destination: FF02::1   (all nodes)
```

## SLAAC

**SLAAC** stands for **Stateless Address Auto-configuration**.

The router advertises a **network prefix** rather than assigning the host a complete address.

The host creates its **interface ID** using EUI-64 or a randomly generated value.

Combining the two gives the host its IPv6 address without a stateful address server.

```text
Host sends RS
      ↓
Router sends RA with prefix
      ↓
Host generates interface ID
      ↓
Host creates IPv6 address
```

## Duplicate Address Detection

**DAD (Duplicate Address Detection)** checks whether another device on the local link is already using the IPv6 address a host intends to use.

| Task | Which address is the NS asking about? | What an NA tells us |
| --- | --- | --- |
| Neighbour resolution | Another device’s IPv6 address | The neighbour’s Layer 2 address |
| DAD | The host’s own proposed IPv6 address | Someone else is already using it |

For DAD, the host sends the NS to the solicited-node multicast group for its proposed address.

## IPv6 Static Routes

IPv6 supports the same three basic static-route forms as IPv4.

| Type | Specified in route |
| --- | --- |
| **Directly attached** | Exit interface only |
| **Recursive** | Next-hop address only |
| **Fully specified** | Exit interface and next-hop address |

### Directly Attached

```text
R1(config)# ipv6 route DESTINATION/PREFIX-LENGTH EXIT-INTERFACE
```

A directly attached IPv6 static route using only the exit interface should not be used on an Ethernet interface; the command can be accepted but the route will not function correctly for normal Ethernet next-hop resolution.

### Recursive

```text
R1(config)# ipv6 route DESTINATION/PREFIX-LENGTH NEXT-HOP
```

### Fully Specified

```text
R1(config)# ipv6 route DESTINATION/PREFIX-LENGTH EXIT-INTERFACE NEXT-HOP
```

## Link-Local Next Hops

IPv6 link-local addresses are not added to the routing table as normal reachable prefixes.

The same link-local address can exist on more than one link.

Specify **both** the exit interface and the next hop so the router knows which link to use.

In this example, reach `2001:DB8:2::/64` through **G0/0** using **FE80::2** as the next hop.

```text
R1(config)# ipv6 route 2001:DB8:2::/64 g0/0 FE80::2
```
