# Day 33 — IPv6 (Part 3)

## IPv6 Base Header

The base header is **40 bytes**. Extension headers, when present, follow it.

| Field | Bits | Purpose |
| --- | ---: | --- |
| Version | 4 | Value 6 |
| Traffic Class | 8 | Traffic marking and congestion notification |
| Flow Label | 20 | Identifies packets in a flow |
| Payload Length | 16 | Counts bytes after the base header, including extension headers |
| Next Header | 8 | Identifies an extension header or protocol such as TCP 6, UDP 17 or ICMPv6 58 |
| Hop Limit | 8 | Routers decrement it and discard the packet when it expires |
| Source and destination | 128 each | IPv6 endpoint addresses |

## Neighbour Discovery

**Neighbour Discovery Protocol (NDP)** uses ICMPv6 to resolve link-layer addresses, find routers and detect duplicate addresses.

| Message | ICMPv6 type | Function |
| --- | ---: | --- |
| Router Solicitation (RS) | 133 | Host requests router information, usually at `ff02::2` |
| Router Advertisement (RA) | 134 | Router announces its presence and can advertise prefixes, lifetimes and configuration flags |
| Neighbour Solicitation (NS) | 135 | Resolve a neighbour's address or test a tentative address |
| Neighbour Advertisement (NA) | 136 | Advertise neighbour information |

A **solicited-node multicast address** combines `ff02::1:ff00:0/104` with the target's last 24 bits. For `2001:db8::1234:5678`, join **`ff02::1:ff34:5678`**. Address resolution typically sends NS to that group and receives a unicast NA.

**Duplicate Address Detection (DAD)** sends NS from the unspecified address `::` before using a tentative address. **SLAAC** uses an advertised autonomous prefix to construct an address. An RA with a nonzero router lifetime can also supply the default router.

On IOS, `ipv6 address autoconfig` enables SLAAC on the interface. On platforms that require it, add the `default` keyword to install a default route from router advertisements.

## Configure IPv6 Static Routes

Enable forwarding with `ipv6 unicast-routing`.

```text
R1(config)# ipv6 route DESTINATION_PREFIX/PREFIX_LENGTH EXIT_INTERFACE
R1(config)# ipv6 route DESTINATION_PREFIX/PREFIX_LENGTH NEXT_HOP_IPV6
R1(config)# ipv6 route DESTINATION_PREFIX/PREFIX_LENGTH EXIT_INTERFACE NEXT_HOP_IPV6
R1(config)# ipv6 route ::/0 g0/0 fe80::2
```

The first form suits point-to-point links. The second resolves a globally scoped next hop through the routing table. For a **link-local next hop**, give both the interface and address, as in the default-route example. Use **`/128`** for a host route. The default static AD is **1**. Append a larger AD to configure a floating static backup.

Check addresses with `show ipv6 interface brief`, neighbours with `show ipv6 neighbors` and installed routes with `show ipv6 route`.
