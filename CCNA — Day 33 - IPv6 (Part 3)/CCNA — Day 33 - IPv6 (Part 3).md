# IPv6 (Part 3)

## 1. IPv6 header

The IPv6 base header is a fixed **40 bytes**; IPv4's is 20–60 bytes.

| Field | Size | Purpose |
| --- | ---: | --- |
| Version | 4 bits | 6 |
| Traffic Class | 8 bits | QoS (DSCP/ECN) |
| Flow Label | 20 bits | Identifies a traffic flow |
| Payload Length | 16 bits | Length after the base IPv6 header |
| Next Header | 8 bits | Following extension header or upper-layer protocol |
| Hop Limit | 8 bits | Decremented by routers, like IPv4 TTL |
| Source Address | 128 bits | Sender |
| Destination Address | 128 bits | Receiver |

IPv6 has no base-header checksum or router fragmentation; extension headers carry optional information. Source hosts handle fragmentation if needed.

## 2. Solicited-node multicast

Each unicast/anycast IPv6 address has a corresponding solicited-node multicast group.

**FF02::1:FF00:0/104 + final 24 bits (six hexadecimal digits) of the address.**

Example:

```
Unicast:   2001:db8::1234:5678
Last hex:              345678
Multicast: ff02::1:ff34:5678
```

This targets a narrower group than broadcasting an ARP request to every host.

## 3. Neighbor Discovery Protocol (NDP)

NDP uses ICMPv6 and replaces ARP address resolution, among other functions.

| Message | ICMPv6 type | Purpose |
| --- | ---: | --- |
| Router Solicitation (RS) | 133 | Host asks for routers |
| Router Advertisement (RA) | 134 | Router advertises prefixes/gateway information |
| Neighbor Solicitation (NS) | 135 | Resolve neighbor MAC / check reachability |
| Neighbor Advertisement (NA) | 136 | Neighbor replies with address information |

For MAC resolution:

1. Sender transmits NS to target's solicited-node multicast address.
2. Target normally replies with a unicast NA.
3. Sender caches IPv6-to-MAC mapping.

`show ipv6 neighbors` (or IOS abbreviated `show ipv6 neighbor`) displays the neighbor table, equivalent to IPv4's ARP table.

### SLAAC

**Stateless Address Autoconfiguration (SLAAC)** lets a host form its own address without a DHCPv6 address allocation.

- RS goes to FF02::2 (all routers).
- RA is sent periodically to FF02::1 (all nodes); a solicited RA can also be unicast.
- Host learns the prefix and generates its interface ID (EUI-64 or randomized).
- RA provides the default router, normally identified by its link-local address.

On a supported IOS host interface: `ipv6 address autoconfig`. Enable `ipv6 unicast-routing` on routers to advertise routing information.

### Duplicate Address Detection (DAD)

Before using a tentative address, the host sends NS to its own prospective solicited-node multicast group with unspecified source (::). If another device indicates the address is in use, the host cannot use it.

## 4. IPv6 static routing

IPv6 routing must be enabled:

```
R1(config)# ipv6 unicast-routing
```

R1 reaches remote network 2001:DB8:0:3::/64 via neighboring router 2001:DB8:0:12::2 on G0/0.

| Route form | Command |
| --- | --- |
| Recursive (next hop) | `ipv6 route 2001:db8:0:3::/64 2001:db8:0:12::2` |
| Directly attached (exit interface) | `ipv6 route 2001:db8:0:3::/64 g0/0` |
| Fully specified | `ipv6 route 2001:db8:0:3::/64 g0/0 2001:db8:0:12::2` |

Exit-interface-only routes are suitable for point-to-point links. Avoid them for remote IPv6 destinations across Ethernet; specify the next hop.

### Link-local next hops

Link-local addresses are not installed as ordinary connected routes and may repeat on separate links. Therefore the next-hop interface must also be specified:

```
R1(config)# ipv6 route 2001:db8:0:3::/64 g0/0 fe80::2
```

The same approach works on a serial link with only link-local addresses: e.g. `ipv6 route 2001:db8:0:3::/64 s0/0/0 fe80::2`.

### Default, host and floating static routes

```
R1(config)# ipv6 route ::/0 2001:db8:0:12::2
R1(config)# ipv6 route 2001:db8:0:3::100/128 2001:db8:0:12::2
R1(config)# ipv6 route 2001:db8:0:3::/64 g0/1 fe80::3 10
```

- ::/0 matches all destinations; /128 matches one host.
- The final 10 sets AD for a backup route (higher than normal static AD 1).
- Configure return routes on the other routers, just as with IPv4.

## 5. Verify IPv6 connectivity

| Command | Check |
| --- | --- |
| `show ipv6 interface brief` | Address and up/up state |
| `show ipv6 route` | C connected, L local /128, S static |
| `show ipv6 neighbors` | MAC/IP mapping and interface |
| `ping 2001:db8:0:3::100` | End-to-end reachability |
| `traceroute ipv6 2001:db8:0:3::100` | Routed path |

When pinging a link-local address, specify the outgoing interface if IOS prompts for it.
