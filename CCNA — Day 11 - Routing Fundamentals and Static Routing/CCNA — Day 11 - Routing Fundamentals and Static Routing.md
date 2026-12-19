# Routing Fundamentals and Static Routing

A **route** tells a router how to reach a destination network. The router looks up the packet's destination IP in its routing table and forwards it toward the destination.

## 1. How routers learn routes

| Route type | How it is learned |
| --- | --- |
| Connected | A network attached to an operational, addressed interface |
| Local | The router's own interface IP address |
| Static | Manually configured by an administrator |
| Dynamic | Learned through a routing protocol, such as OSPF |

**No matching route:** the router drops the packet and may send ICMP Destination Unreachable.

## 2. Read the routing table

```
R1# show ip route
C    192.168.1.0/24 is directly connected, GigabitEthernet0/0
L    192.168.1.254/32 is directly connected, GigabitEthernet0/0
S    192.168.3.0/24 [1/0] via 192.168.12.2
```

- **C (connected):** the entire subnet attached to the interface.
- **L (local):** a /32 route to the router's own address. Packets matching it are processed by the router instead of forwarded.
- **S (static):** a manually configured route.
- **[1/0]:** administrative distance / metric. An ordinary static route has AD 1 and metric 0.
- **via:** next-hop IP address.

Connected and local routes appear automatically when the interface has an IP address and is up/up.

### Longest prefix match

A packet can match several routes. The router selects the **most specific matching route** (the longest prefix), not simply the first route listed.

| Destination network | Prefix |
| --- | --- |
| 10.0.0.0/8 | 8 |
| 10.1.0.0/16 | 16 |
| 10.1.2.0/24 | 24 |

A packet for 10.1.2.50 matches all three, but uses 10.1.2.0/24. A packet for 10.1.3.50 uses 10.1.0.0/16.

- **Administrative distance (AD):** compares route sources for the same prefix.
- **Metric:** compares paths within a routing protocol.

Neither overrides longest prefix match.

## 3. Configure router interfaces

```
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.254 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface g0/1
R1(config-if)# ip address 192.168.12.1 255.255.255.0
R1(config-if)# no shutdown
```

Check with `show ip interface brief` and `show ip route`. A PC on 192.168.1.0/24 uses 192.168.1.254 as its default gateway.

## 4. Configure static routes

```
R1(config)# ip route 192.168.3.0 255.255.255.0 192.168.12.2
```

Syntax: `ip route destination-network subnet-mask next-hop`.

The destination is the remote **network**, not the intended PC's address (unless deliberately configuring a /32 host route). The next hop is the neighboring router's address toward that network.

| Static route form | Example |
| --- | --- |
| Next-hop (recursive) | `ip route 192.168.3.0 255.255.255.0 192.168.12.2` |
| Exit interface (directly attached) | `ip route 192.168.3.0 255.255.255.0 g0/1` |
| Fully specified | `ip route 192.168.3.0 255.255.255.0 g0/1 192.168.12.2` |

- **Recursive:** looks up the next-hop IP in the routing table.
- **Exit interface only:** displayed as directly connected with code S. On Ethernet, it can cause ARP requests for remote IPs. Prefer a next-hop IP or fully specified route.

Each router needs a route to the destination network, not to every intermediate network.

Remove an existing route using the same command preceded by `no`.

### Configure the return path

Consider two routers connected over 192.168.12.0/24:

- R1 has LAN 192.168.1.0/24 and transit IP 192.168.12.1.
- R2 has LAN 192.168.3.0/24 and transit IP 192.168.12.2.

```
R1(config)# ip route 192.168.3.0 255.255.255.0 192.168.12.2
R2(config)# ip route 192.168.1.0 255.255.255.0 192.168.12.1
```

Each router already knows its connected networks. Every router on the path must know how to reach the remote destination and the reply destination. **Ping needs a return route, too.**

<!-- Diagram suggestion: small two-router topology with local networks, transit subnet and next-hop IPs. -->

## 5. Default routes

A **default route** is the least-specific route (/0). It is used when no more specific route matches.

```
R1(config)# ip route 0.0.0.0 0.0.0.0 192.168.12.2
```

- Matches every IPv4 destination; marked `S*` for a static default route.
- **Gateway of last resort:** the default route's next hop. If no default route exists, IOS displays “Gateway of last resort is not set.”
- Common use: a single upstream Internet connection. The upstream router still needs return routes unless NAT or another mechanism changes the addressing.

## 6. Verify connectivity

| Command | What to check |
| --- | --- |
| `show ip interface brief` | Correct addresses and up/up interfaces |
| `show ip route` | Connected networks, static routes and default route |
| `show ip route 192.168.3.10` | Route selected for a destination address |
| `ping 192.168.12.2` | Direct neighbor is reachable |
| `ping 192.168.3.10` | End-to-end reachability |
| `traceroute 192.168.3.10` | Routed path toward the destination |

If ping fails, check host IP/mask/gateway first, then link state, next-hop reachability, routes in both directions and any traffic filtering.
