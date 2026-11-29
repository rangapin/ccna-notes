# Day 45 — Network Address Translation (Part 2)

## Dynamic NAT and PAT

| Method | Mapping | Address use |
| --- | --- | --- |
| Static NAT | Fixed one-to-one | One inside global address per mapped host |
| Dynamic NAT | Temporary one-to-one, chosen from a pool | One inside global address per active mapped host |
| Port Address Translation (PAT) | Many-to-one using protocol and transport identifiers | Multiple hosts share one or more global addresses |

Dynamic NAT allocates an address when matching traffic crosses the router. When the pool is exhausted, a new flow that needs an unavailable mapping is dropped. Basic dynamic mappings commonly age out after **24 idle hours** on IOS; protocol-specific timers and platform settings can differ.

PAT uses **`overload`**. TCP and UDP ports help distinguish sessions sharing one global address. ICMP query translations can use identifiers. Static mappings can support outside-initiated connections. Ordinary dynamic mappings are created by inside-initiated traffic.

## Example — Dynamic NAT With a Pool

Assume the upstream network routes the example public-side block to R1. Use only addresses available for translation.

```text
R1(config)# interface g0/1
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface g0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255
R1(config)# ip nat pool POOL1 203.0.113.10 203.0.113.19 prefix-length 24
R1(config)# ip nat inside source list 1 pool POOL1
```

The ACL selects which source addresses to translate. A deny in this NAT selection ACL means translation is skipped by this rule. Interface traffic filtering is configured separately. The pool syntax also accepts `netmask SUBNET_MASK` instead of `prefix-length PREFIX_LENGTH`.

## PAT Alternatives

Use one of these in place of the dynamic mapping above. Pool PAT shares addresses drawn from the pool. Interface PAT shares the assigned IP of the outside interface.

```text
R1(config)# ip nat inside source list 1 pool POOL1 overload
R1(config)# ip nat inside source list 1 interface g0/0 overload
```

## Verify Translations

Generate traffic from an eligible inside host. Use `show ip nat translations` to inspect address and port mappings and `show ip nat statistics` to check interfaces, hits and pool use.

If no entry appears, check the ACL, interface roles and routing. If only new connections fail, check pool capacity or available PAT identifiers. `clear ip nat translation *` removes dynamic entries and can disrupt active sessions.
