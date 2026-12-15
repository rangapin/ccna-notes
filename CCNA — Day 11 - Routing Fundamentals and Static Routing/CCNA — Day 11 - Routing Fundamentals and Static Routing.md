# CCNA — Day 11: Routing Fundamentals and Static Routing

**Routing** means choosing where to send an IP packet based on its **destination IP address**.

A router looks for the best matching route in its routing table.

The **next hop** is the next router on the path.

## Read the routing table

```text
R1# show ip route
```

**Static routes** are configured manually.

**Dynamic routes** are learned through routing protocols such as OSPF.

| Code | Route source |
| --- | --- |
| **L** | Local |
| **C** | Connected |
| **S** | Static |
| **R** | RIP |
| **D** | EIGRP |
| **O** | OSPF |
| `*` | Candidate default route |

> **Memory aid:** **C** covers the connected subnet. **L** picks out the router’s own /32. **D** comes from EIGRP’s **DUAL** algorithm.

## Connected vs local routes

When G0/2 is up/up with `192.168.1.1/24`, IOS adds two routes:

```text
C 192.168.1.0/24 is directly connected, GigabitEthernet0/2
L 192.168.1.1/32 is directly connected, GigabitEthernet0/2
```

**Connected (C)** covers the network using the interface’s configured prefix.

**Local (L)** matches the router’s own address exactly because all 32 bits are fixed.

## Longest prefix match

If several routes match, use the one with the **longest matching prefix**.

| Destination | Matching routes above | Decision |
| --- | --- | --- |
| `192.168.1.89` | Connected /24 | Forward through G0/2 |
| `192.168.1.1` | Connected /24 and local /32 | The /32 wins: receive locally |
| `192.168.2.1` | Neither | Another route, such as a default, is needed |

If no route matches at all, the router drops the packet.

## Default gateway on an end host

For a local destination, a host can send directly to the other host.

For a remote destination, the host normally sends the frame to its **default gateway**, the router interface on its LAN.

```text
PC1 ── R1 ── Remote networks
       ↑
  PC1’s gateway
```

## Configure static routes

Start with `ip route`, the destination network and its subnet mask.

The remaining arguments tell the router how to reach that network.

### Next hop only

```text
R1(config)# ip route 192.168.4.0 255.255.255.0 192.168.13.3
```

If the next hop is reachable, check `show ip route` for an entry like this.

```text
S    192.168.4.0/24 [1/0] via 192.168.13.3
```

`S` means static. `[1/0]` gives the **administrative distance / metric**. The address after `via` is the next router. The packet still carries the final host’s destination IP.

### Exit interface only

```text
R2(config)# ip route 192.168.1.0 255.255.255.0 g0/0
```

IOS may display “directly connected” beside this **S** route. On Ethernet, specifying only the exit interface can make R2 ARP for each remote destination. Include the next hop to tell R2 which neighbour to use.

### Exit interface and next hop

```text
R2(config)# ip route 192.168.4.0 255.255.255.0 g0/1 192.168.24.4
```

Forward through G0/1 to `192.168.24.4`.

### Host route

A `/32` static route matches one exact destination address.

```text
R1(config)# ip route 192.168.4.10 255.255.255.255 192.168.13.3
```

## Check the return path

A ping from `192.168.1.10` reaches `192.168.4.10`, but the reply never comes back. Trace the reply separately. Each router on the return path needs a route matching **192.168.1.10**. A default route can cover it.

## Default route

**0.0.0.0/0** matches every IPv4 destination but is the least specific route.

Use it when no longer prefix matches, often to send traffic towards the Internet.

```text
R1(config)# ip route 0.0.0.0 0.0.0.0 203.0.113.2
```

Check `show ip route` for `S*`, a static candidate default route.

Without a selected default, IOS can show `Gateway of last resort is not set`.
