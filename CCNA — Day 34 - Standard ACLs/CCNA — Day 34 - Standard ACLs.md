# Standard Access Control Lists (ACLs)

An **ACL (Access Control List)** is an ordered list of permit/deny rules called ACEs (Access Control Entries).

ACLs can filter packets crossing router interfaces. Creating an ACL alone does not filter traffic; it must be applied.

## 1. How ACLs work

- Entries are checked from top to bottom.
- First matching entry decides the action; remaining rules are ignored.
- An unmatched packet is dropped by the **implicit deny** at the end.
- One IPv4 ACL per interface, per direction (in and out). IPv6 ACLs are separate.

| Direction | Meaning |
| --- | --- |
| Inbound (in) | Packet enters router interface, before routing decision |
| Outbound (out) | Packet leaves router interface, after routing decision |

The direction depends on the router interface, not the user or original sender.

## 2. ACL types

| Type | Matches | Number ranges |
| --- | --- | --- |
| Standard IPv4 | Source IP only | 1–99, 1300–1999 |
| Extended IPv4 | Protocol, source/destination IP and ports | 100–199, 2000–2699 |

Both can be numbered or named.

### Wildcard masks

A wildcard mask identifies which address bits must match.

- 0 = must match.
- 1 = ignore the bit.

For a contiguous subnet, subtract its subnet mask from 255.255.255.255.

| Match | Address + wildcard | Shortcut |
| --- | --- | --- |
| One host | 192.168.1.10 0.0.0.0 | `host 192.168.1.10` |
| Entire /24 | 192.168.1.0 0.0.0.255 | — |
| Entire /26 | 192.168.1.64 0.0.0.63 | — |
| All addresses | 0.0.0.0 255.255.255.255 | `any` |

In a standard ACL, omitting the wildcard after an IP matches that exact host.

## 3. Configure a numbered standard ACL

Requirement: block PC1 (192.168.1.10) from accessing the server LAN, but permit other traffic.

R1's G0/0 faces PC1's LAN; G0/1 faces the server LAN.

```
R1(config)# access-list 10 remark BLOCK_PC1
R1(config)# access-list 10 deny host 192.168.1.10
R1(config)# access-list 10 permit any
R1(config)# interface g0/1
R1(config-if)# ip access-group 10 out
```

Use a standard ACL as close to the **destination** as possible. Applying this one inbound on G0/0 would also block PC1's traffic to other networks.

The final permit any permits remaining sources. Without it, everyone else is blocked by implicit deny.

## 4. Named standard ACL

Equivalent configuration using a descriptive name:

```
R1(config)# ip access-list standard BLOCK_PC1
R1(config-std-nacl)# 10 deny host 192.168.1.10
R1(config-std-nacl)# 20 permit any
R1(config-std-nacl)# exit
R1(config)# interface g0/1
R1(config-if)# ip access-group BLOCK_PC1 out
```

These are alternative configurations, not two ACLs applied together. Applying another IPv4 ACL in the same direction replaces the existing association.

Sequence numbers allow individual ACEs to be added in order or removed.

### Allow only selected hosts

A policy allowing only two hosts needs two permit entries and the implicit deny (no permit any).

```
R1(config)# access-list 20 permit host 172.16.1.10
R1(config)# access-list 20 permit host 172.16.2.10
```

Apply outbound on the interface leading to the protected destination network. For policies blocking traffic in both directions between two LANs, use separate ACLs on the respective destination-facing interfaces.

## 5. Verify and remove

| Command | Check |
| --- | --- |
| `show access-lists` | All ACLs and match counters |
| `show ip access-lists` | IPv4 ACL rules |
| `show ip interface g0/1` | Inbound/outbound ACL association |
| `show running-config` | Current running configuration |

Test both a source that should be denied and one that should be permitted. The return traffic is evaluated independently if another ACL is applied in its path.

```
R1(config-if)# no ip access-group BLOCK_PC1 out
```

This detaches the ACL without deleting its entries. To delete the entire named ACL use `no ip access-list standard BLOCK_PC1`; for numbered ACL 10 use `no access-list 10`.
