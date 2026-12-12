# CCNA — Day 34: Standard ACLs

An **ACL (Access Control List)** is an ordered list of rules.

Each rule is an **ACE (Access Control Entry)** that permits or denies matching traffic.

## What an ACL matches vs how it’s identified

| Question | Options |
| --- | --- |
| What can it match? | **Standard:** source IPv4 address only. **Extended:** also destination, protocol and TCP/UDP ports. |
| How is it identified? | **Numbered:** e.g. `10`. **Named:** e.g. `LAN_FILTER`. |

Both types can be numbered or named.

Standard ACL numbers are **1–99** and **1300–1999**.

## How a packet is checked

Read the entries from top to bottom.

**First match wins.**

- **Match:** permit or deny the packet, then stop.
- **No match:** skip this rule and check the next one.
- **No rule matches:** the implicit `deny any` drops the packet.

## Matching source addresses

In a wildcard mask, a **0 bit must match** and a **1 bit is ignored**.

For a subnet, subtract its mask from `255.255.255.255` to get the wildcard mask.

| Source in the ACE | What must match |
| --- | --- |
| `host 192.168.1.50` | Exact address, equivalent to `192.168.1.50 0.0.0.0` |
| `192.168.1.0 0.0.0.255` | First three octets: `192.168.1` |
| `172.16.0.0 0.0.255.255` | First two octets: `172.16` |
| `any` | Any source, equivalent to `0.0.0.0 255.255.255.255` |

> **Memory aid:** In a wildcard, **0 checks, 1 skips**. `host` checks all 32 bits. `any` skips all 32.

## Configure a standard ACL

**Goal:** permit `192.168.1.50`, deny the rest of `192.168.1.0/24` and permit everyone else.

Choose either method.

### Numbered — global configuration mode

Repeat the ACL number on each line.

A `remark` is a comment, not a filtering rule.

```text
R1(config)# access-list 10 remark Allow admin PC before blocking LAN
R1(config)# access-list 10 permit host 192.168.1.50
R1(config)# access-list 10 deny 192.168.1.0 0.0.0.255
R1(config)# access-list 10 permit any
```

### Named — ACL configuration mode

Select the ACL once, then enter only the rules.

```text
R1(config)# ip access-list standard LAN_FILTER
R1(config-std-nacl)# 10 permit host 192.168.1.50
R1(config-std-nacl)# 20 deny 192.168.1.0 0.0.0.255
R1(config-std-nacl)# 30 permit any
R1(config-std-nacl)# exit
```

Entry syntax: `[entry-number] {deny | permit} source`

- `[entry-number]` is optional. IOS assigns a sequence number if omitted.
- `{deny | permit}` means choose one action. Use a host, network with wildcard mask, or `any` as the source.

**ACL number vs entry number:** `ip access-list standard 10` opens ACL 10 for editing.

Inside ACL mode, `10 permit host 192.168.1.50` identifies rule 10, not ACL 10.

| Source IP | First matching entry | Result |
| --- | --- | --- |
| `192.168.1.50` | 10 — host exception | Permit |
| `192.168.1.75` | 20 — same /24 | Deny |
| `192.168.2.75` | 30 — neither earlier rule matched | Permit |

**Order matters:** move the /24 deny above the host exception and `.50` matches the deny first. The permit counter stays at zero even when the admin PC sends traffic.

## Apply the ACL

Creating the list doesn’t filter interface traffic.

Use `ip access-group` to apply it.

```text
LAN A → G0/0 [ R1 ] G0/1 → LAN B
          in          out
```

For traffic from A to B, `in` checks packets entering G0/0 **before routing**.

`out` checks packets leaving G0/1 **after routing**.

Each interface supports one IPv4 ACL per direction.

**Why G0/1 outbound?** Suppose R1 also reaches LAN C through G0/2. Blocking `.75` inbound on G0/0 would cut it off from both LANs. Filtering outbound on G0/1 only affects traffic heading to LAN B. Standard ACLs can’t distinguish destinations themselves.

```text
R1(config)# interface g0/1
R1(config-if)# ip access-group LAN_FILTER out
```

For the numbered version, use `ip access-group 10 out` instead.

## Verify

| Command | What to check |
| --- | --- |
| `show access-lists` | All ACLs |
| `show ip access-lists` | IPv4 rules, order and match counters |
| `show ip interface g0/1` | Inbound and outbound ACLs on G0/1 |
