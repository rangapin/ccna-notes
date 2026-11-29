# Day 44 — Network Address Translation (Part 1)

## Private IPv4 Space

RFC 1918 defines three private blocks commonly used inside networks. The public Internet does not carry routes to these blocks.

| Prefix | Range |
| --- | --- |
| `10.0.0.0/8` | `10.0.0.0–10.255.255.255` |
| `172.16.0.0/12` | `172.16.0.0–172.31.255.255` |
| `192.168.0.0/16` | `192.168.0.0–192.168.255.255` |

**Network Address Translation (NAT)** rewrites addresses as traffic crosses a boundary.

| Term | Address |
| --- | --- |
| Inside local | Inside host as seen on the inside, usually its private address |
| Inside global | Inside host as seen on the outside, usually its translated address |
| Outside local | Outside host as seen on the inside |
| Outside global | Outside host as seen on the outside |

Outside local and outside global are the same in the source-only example below.

## Example — Static Source NAT

**Static NAT** creates a fixed one-to-one mapping. List the **inside local** address before the **inside global** address. The global address must be reachable from the outside; the example uses a documentation address.

```text
R1(config)# interface g0/1
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface g0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
R1(config)# ip nat inside source static 192.168.0.167 203.0.113.10
R1(config)# end
R1# show ip nat translations
R1# show ip nat statistics
```

Outbound traffic from the host is translated to source `203.0.113.10`. Traffic arriving for that global address is translated back to destination `192.168.0.167`. Outside-initiated sessions still depend on routing and any applicable filtering policy.

Verify interface roles, the inside/global address pair and routing in both directions. `clear ip nat translation *` clears dynamic mappings and can interrupt active sessions. Remove a static mapping by using the `no` form of the configuration command.
