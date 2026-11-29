# Day 11 — Routing Fundamentals & Static Routing

## Routing Table

**Routing** determines the path IP packets take toward their destinations. An administrator configures **static routes**. Routers can also learn routes through **dynamic routing protocols** such as OSPF.

| Code in `show ip route` | Meaning |
| --- | --- |
| `C` | Connected network, using the interface prefix |
| `L` | Local interface address, as a `/32` |
| `S` | Static route |
| `R`, `D`, `O` | RIP, EIGRP and OSPF |
| `*` | Candidate default route |

An addressed IPv4 interface in **up/up** state normally installs its connected and local routes. For `192.168.1.1/24`, those are `192.168.1.0/24` and `192.168.1.1/32`.

## Route Selection

1. Look up the **destination IP address**.
2. Choose the matching route with the **longest prefix**. For `192.168.1.1`, its local `/32` wins over the connected `/24`.
3. Receive a packet addressed to the router itself, forward using the selected route, or drop it if no route matches.

A **default route** (`0.0.0.0/0`) matches every IPv4 destination and is the least specific match. IOS displays the selected default under **Gateway of last resort**.

For a remote destination, the host sends the Ethernet frame to its default gateway's MAC address. The IP destination remains the remote host.

## Configure Static Routes

Enter these forms in global configuration mode. Use a dotted-decimal mask and a reachable next-hop IP. On Ethernet, specify the next hop, optionally with the exit interface. An exit-interface-only route to a remote Ethernet destination can depend on proxy ARP.

```text
R1(config)# ip route DESTINATION_NETWORK SUBNET_MASK NEXT_HOP_IP
R1(config)# ip route DESTINATION_NETWORK SUBNET_MASK EXIT_INTERFACE
R1(config)# ip route DESTINATION_NETWORK SUBNET_MASK EXIT_INTERFACE NEXT_HOP_IP
R1(config)# ip route 0.0.0.0 0.0.0.0 NEXT_HOP_IP
```

## Example — Two LANs Across Three Routers

```text
PC1 ── R1 ── 192.168.13.0/24 ── R3 ── 192.168.34.0/24 ── R4 ── PC4
```

| Network (all `/24`) | Interface addresses |
| --- | --- |
| `192.168.1.0` | PC1 `192.168.1.10`, gateway R1 `192.168.1.1` |
| `192.168.13.0` | R1 `192.168.13.1`, R3 `192.168.13.3` |
| `192.168.34.0` | R3 `192.168.34.3`, R4 `192.168.34.4` |
| `192.168.4.0` | PC4 `192.168.4.10`, gateway R4 `192.168.4.4` |

Assign the addresses and enable the router interfaces before adding the routes. R1 and R4 already have connected routes to their own LANs. R3 needs a route towards each LAN so requests and replies can cross it.

```text
R1(config)# ip route 192.168.4.0 255.255.255.0 192.168.13.3
R3(config)# ip route 192.168.1.0 255.255.255.0 192.168.13.1
R3(config)# ip route 192.168.4.0 255.255.255.0 192.168.34.4
R4(config)# ip route 192.168.1.0 255.255.255.0 192.168.34.3
```

Use `show ip interface brief` to check interface state and `show ip route DESTINATION_IP` to check the selected route. A static entry can show `[1/0]` for administrative distance and metric. Ping from PC1 to PC4 to test both directions. If it fails, check the PC gateways and the route on each router for the outbound and return paths. Save with `copy running-config startup-config`.
