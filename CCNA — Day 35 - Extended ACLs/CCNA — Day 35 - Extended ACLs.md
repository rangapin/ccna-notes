# CCNA — Day 35: Extended ACLs

An **extended ACL (Access Control List)** can match the source and destination IPv4 addresses, the protocol and, for TCP or UDP, the source and destination ports.

Extended ACL numbers are **100–199** and **2000–2699**.

## How to read an extended rule

```text
deny tcp 192.168.1.0 0.0.0.255 host 10.0.1.100 eq 443
```

| Part | Meaning |
| --- | --- |
| `deny` | Drop the packet if all conditions match |
| `tcp` | Match TCP traffic |
| `192.168.1.0 0.0.0.255` | From any host in this /24 |
| `host 10.0.1.100` | To this server only |
| `eq 443` | Destination port 443 (HTTPS over TCP) |

If any condition fails, check the next entry.

**First match wins**, just as with standard ACLs.

## Matching protocols and ports

Use `ip` to match all IPv4 protocols.

For a specific protocol, use its name or IP protocol number.

| Protocol | ICMP | TCP | UDP | EIGRP | OSPF |
| --- | ---: | ---: | ---: | ---: | ---: |
| IP protocol number | 1 | 6 | 17 | 88 | 89 |

For HTTPS over TCP, the IPv4 header identifies **protocol 6**. The TCP header identifies **port 443**.

For TCP and UDP, a port condition belongs to the address **immediately before it**.

```text
deny tcp any host 10.0.1.100 eq 443
deny tcp host 10.0.1.100 eq 443 any
```

- First rule: traffic **to** the server’s destination port 443.
- Second rule: traffic **from** the server’s source port 443.

| Operator | Matches |
| --- | --- |
| `eq 443` | Only port 443 |
| `neq 443` | Any port except 443 |
| `gt 1023` | Ports above 1023 |
| `lt 1024` | Ports below 1024 |
| `range 20 21` | Ports 20 through 21, inclusive |

> **Memory aid:** **lt** and **gt** exclude the boundary. **range** includes both ends. The port belongs to the address just before it.

## Configure an extended ACL

**Goal:** block TCP port 443 from `192.168.1.0/24` to `10.0.1.100`.

Permit all other IPv4 traffic.

Choose either method.

### Numbered — global configuration mode

```text
R1(config)# access-list 101 deny tcp 192.168.1.0 0.0.0.255 host 10.0.1.100 eq 443
R1(config)# access-list 101 permit ip any any
```

### Named — ACL configuration mode

```text
R1(config)# ip access-list extended WEB_FILTER
R1(config-ext-nacl)# 10 deny tcp 192.168.1.0 0.0.0.255 host 10.0.1.100 eq 443
R1(config-ext-nacl)# 20 permit ip any any
R1(config-ext-nacl)# exit
```

Use `ip access-list extended 101` to open the numbered ACL in the same mode.

**Why two `any` keywords?** The first means any source, the second any destination.

Without `permit ip any any`, the implicit deny would drop all remaining IPv4 traffic.

## Apply the ACL

Place an extended ACL **near the source**.

It can identify the unwanted traffic precisely and drop it before it crosses the network.

```text
192.168.1.0/24 → G0/0 [ R1 ] G0/1 → 10.0.1.100
                   in
```

```text
R1(config)# interface g0/0
R1(config-if)# ip access-group WEB_FILTER in
```

For the numbered version, use `ip access-group 101 in` instead.

### Trace the first match

From `192.168.1.50`, before editing the ACL below, all three packets enter G0/0.

| Destination | First match | Reason |
| --- | --- | --- |
| `10.0.1.100` TCP 443 | 10 deny | Every condition matches |
| `10.0.1.100` TCP 80 | 20 permit | Different destination port |
| `10.0.1.100` ICMP Echo | 20 permit | ICMP bypasses the TCP rule |

A successful ping is expected even when HTTPS is blocked. Check the counters while testing the actual service.

## Edit individual entries

Sequence numbers let you insert or remove one **ACE (Access Control Entry)** in a named or numbered ACL.

To also block TCP port 80 to the same server, insert rule 15 **between 10 and 20**.

After rule 20, it would never match because rule 20 permits everything.

```text
R1(config)# ip access-list extended WEB_FILTER
R1(config-ext-nacl)# 15 deny tcp 192.168.1.0 0.0.0.255 host 10.0.1.100 eq 80
```

To remove only that entry:

```text
R1(config-ext-nacl)# no 15
R1(config-ext-nacl)# exit
```

**Watch the mode:** `no 15` inside ACL mode deletes entry 15.

`no access-list 101` in global configuration deletes the entire numbered ACL 101.

If there’s no gap between entries, renumber them without changing their order:

```text
R1(config)# ip access-list resequence WEB_FILTER 10 10
```

The first `10` is the starting number.

The second is the increment: 10, 20, 30, …

## Verify

| Command | What to check |
| --- | --- |
| `show ip access-lists WEB_FILTER` | Rule order, sequence numbers and match counters |
| `show ip interface g0/0` | Confirm WEB_FILTER is applied inbound |
