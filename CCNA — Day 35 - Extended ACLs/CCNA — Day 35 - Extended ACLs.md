# Day 35 — Extended ACLs

## Match Protocols, Addresses and Ports

An **extended IPv4 ACL** can match the protocol, source and destination IP addresses, and applicable protocol details such as TCP or UDP ports. Numbered extended ACLs use **100–199** or **2000–2699**. Place one near the source when practical so unwanted traffic is filtered early.

Use `ip` for any IPv4 protocol. Common IP protocol numbers are **ICMP 1, TCP 6, UDP 17, EIGRP 88 and OSPF 89**. IOS accepts protocol keywords where supported. Protocol numbers identify the encapsulated protocol; TCP and UDP ports identify service endpoints.

| Port operator | Match |
| --- | --- |
| `eq` | Equal to the port |
| `neq` | Any port except the specified port |
| `lt` / `gt` | Lower / higher than the port |
| `range` | Inclusive range |

Put a source port operator after the source address expression. Put a destination port operator after the destination expression.

## Example — Block DNS to One Server

Block both UDP and TCP destination port 53 from `172.16.1.0/24` to `192.168.1.100`. Apply the policy inbound on the interface facing the source LAN.

```text
R1(config)# ip access-list extended BLOCK_DNS
R1(config-ext-nacl)# 10 deny udp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53
R1(config-ext-nacl)# 20 deny tcp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53
R1(config-ext-nacl)# 30 permit ip any any
R1(config-ext-nacl)# exit
R1(config)# interface g0/0
R1(config-if)# ip access-group BLOCK_DNS in
```

The final permit allows other IPv4 traffic past the implicit deny. A numbered ACL can use `ip access-list extended 100` or the global `access-list 100 ACTION PROTOCOL SOURCE DESTINATION` form with the matching address and port arguments.

## Edit and Verify

- Add an entry with a sequence number that puts it before the rule it should override. IOS applies the first matching entry.
- Use `no SEQUENCE_NUMBER` in ACL configuration mode to remove one entry.
- Use `ip access-list resequence ACL_ID START INCREMENT` in global configuration mode to create space between entries.
- Use `show ip access-lists` to inspect order and hit counts, and `show ip interface INTERFACE_ID` to verify direction and attachment. Test both traffic the rule should block and traffic it should allow.
