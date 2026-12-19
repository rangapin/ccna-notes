# Network Address Translation (NAT) — Part 2

Dynamic NAT automatically creates one-to-one mappings when matching traffic is sent. **PAT (Port Address Translation)** allows multiple inside hosts to share a public IP simultaneously.

## 1. Compare NAT types

| Type | Mapping | Global address use |
| --- | --- | --- |
| Static NAT | Fixed one-to-one | One per mapped host |
| Dynamic NAT | Temporary one-to-one from a pool | One per currently translated host |
| PAT / overload | Many-to-one or many-to-few | Shared using port/identifier mappings |

If all dynamic NAT pool addresses are in use, a new eligible inside host cannot be translated until an address becomes available. Its packet is dropped.

## 2. Configure dynamic NAT

R1 G0/1 = internal; G0/0 = external. Internal subnet 192.168.1.0/24. Upstream routes the example global address block toward R1.

```
R1(config)# interface g0/1
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface g0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255
R1(config)# ip nat pool PUBLIC_POOL 198.51.100.10 198.51.100.11 prefix-length 24
R1(config)# ip nat inside source list 1 pool PUBLIC_POOL
```

- ACL identifies which inside source addresses undergo NAT.
- Pool lists inside global addresses available for translation (inclusive start/end). Here two hosts can receive mappings; a third must wait for an address to become free or its packet is dropped.
- `ip nat inside source list` connects the ACL to the pool.

Pool syntax can alternatively use `netmask 255.255.255.0`.

**Important:** this ACL selects traffic for translation. A denied/unmatched packet is not translated, but is not dropped solely because of the NAT ACL. Interface ACLs filter traffic separately.

## 3. How PAT works

Multiple hosts can use the same inside global address because the NAT router tracks TCP/UDP ports (or ICMP identifiers).

| Inside local | Inside global |
| --- | --- |
| 192.168.1.10:50000 | 198.51.100.10:50000 |
| 192.168.1.20:50000 | 198.51.100.10:50001 |

When replies reach the global IP and translated port, R1 looks up the original private address/port. Ports are preserved when possible and changed when needed.

An unsolicited inbound connection normally has no dynamic mapping; explicit static NAT/port forwarding is needed if that connection must reach an inside host.

## 4. Configure PAT

Use the inside/outside and ACL configuration from Section 2.

### Option A — overload a pool

```
R1(config)# ip nat inside source list 1 pool PUBLIC_POOL overload
```

Multiple hosts share the pool's global addresses.

### Option B — overload the external interface

```
R1(config)# ip nat inside source list 1 interface g0/0 overload
```

All matching hosts share R1's external interface IP (common for an Internet connection). No separate NAT pool is required.

These are alternative methods. To convert an existing dynamic NAT setup, remove its old mapping before applying the new one; clear active dynamic translations first if IOS refuses deletion.

```
R1# clear ip nat translation *
R1(config)# no ip nat inside source list 1 pool PUBLIC_POOL
R1(config)# ip nat inside source list 1 interface g0/0 overload
```

Clearing dynamic translations can disrupt active connections.

## 5. Verify

| Command | Check |
| --- | --- |
| `show ip nat translations` | Inside local/global IPs and ports |
| `show ip nat statistics` | Inside/outside interfaces, pool use, hits/misses |
| `show access-lists 1` | Matching source networks |
| `show ip route` | External route and internal reachability |

Generate traffic from multiple PCs. Dynamic NAT should show different global IPs; interface PAT should show the same global IP with distinct mappings. Confirm the upstream path back to the translated address.
