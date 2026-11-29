# Day 34 — Standard ACLs

## How IPv4 ACLs Filter

An **access control list (ACL)** contains ordered permit and deny statements. IOS checks entries from top to bottom and uses the **first match**. An unmatched packet reaches the **implicit deny**.

A **standard IPv4 ACL** matches only the source address. Its numbered ranges are **1–99** and **1300–1999**. Apply it close to the destination when possible, because the same source may still need access to other networks.

An **inbound** interface ACL checks packets arriving on the interface, before routing. An **outbound** ACL checks packets leaving the chosen interface after the route lookup. IOS commonly permits one IPv4 ACL per interface per direction.

## Wildcard Masks

| Source expression | Match |
| --- | --- |
| `host 192.168.1.10` | Exactly one address (`0.0.0.0` wildcard) |
| `192.168.1.0 0.0.0.255` | The `192.168.1.0/24` range |
| `any` | Every source |

A wildcard bit of **0** must match. A bit of **1** is ignored. For a contiguous subnet, subtract each subnet mask octet from 255 to obtain the wildcard.

## Example — Permit Selected Sources to One LAN

Apply this ACL outbound on R2's interface towards the protected LAN. Only the two listed sources are allowed through that interface.

```text
R2(config)# ip access-list standard TO_PROTECTED_LAN
R2(config-std-nacl)# 10 remark Allow the two approved hosts
R2(config-std-nacl)# 20 permit host 172.16.1.1
R2(config-std-nacl)# 30 permit host 172.16.2.1
R2(config-std-nacl)# 40 deny any
R2(config-std-nacl)# exit
R2(config)# interface g0/0
R2(config-if)# ip access-group TO_PROTECTED_LAN out
```

The explicit `deny any` makes the final policy visible and lets you inspect its match counter. A numbered entry uses syntax such as `access-list 1 permit 192.168.1.0 0.0.0.255`. Apply a numbered ACL by substituting its number in `ip access-group`.

Check order and match counts with `show access-lists`, then check the interface and direction with `show ip interface INTERFACE_ID`. Test traffic from an allowed and a denied source.
