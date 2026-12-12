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

> **Memory aid:** **8 + 16 + 16 = 40 bytes.** The first eight bytes hold the control fields. Each IPv6 address takes another 16 bytes.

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

For Day 32’s address ending in `FE78:9ABC`, keep `78:9ABC`. The group is **`FF02::1:FF78:9ABC`**. Several addresses can share that group, so the solicitation also identifies the full target address.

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

> **Memory aid:** **R** for routers, **N** for neighbours. **S** solicits, **A** advertises. Count in pairs — **133/134** RS/RA, **135/136** NS/NA.

## IPv6 Neighbor Resolution

R1 knows R2’s IPv6 address from Day 32 but needs its Ethernet address.

1. R1 sends an **NS** to `FF02::1:FF78:9ABC` identifying R2’s full IPv6 address as the target and asking for its MAC.
2. R2 normally replies directly to R1 with an **NA** containing its MAC.
3. R1 caches the mapping. Check it with `show ipv6 neighbors`.

For a remote destination, resolve the **next-hop router’s** MAC instead.

## Router discovery and SLAAC

**SLAAC (Stateless Address Autoconfiguration)** lets a host build its own address from a prefix advertised by a router.

| Step | What happens |
| --- | --- |
| RS | A host can ask all routers (`FF02::2`) for network settings. |
| RA | A router advertises a prefix such as `2001:DB8:0:1::/64` for SLAAC. Periodic RAs go to all nodes (`FF02::1`). A solicited reply can be unicast. |
| Address creation | The host adds its own 64-bit interface ID, generated with EUI-64 or another method. |
| Default gateway | The host can learn the router’s link-local address from the RA source when the router lifetime is nonzero. |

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
