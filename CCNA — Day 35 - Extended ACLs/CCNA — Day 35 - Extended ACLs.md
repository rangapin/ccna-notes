# Extended Access Control Lists

Extended IPv4 ACLs can match the Layer 3 protocol, source/destination addresses and Layer 4 ports.

Number ranges: **100–199 and 2000–2699**. Named and numbered ACLs use the same matching logic.

## 1. Edit ACL entries

Named ACL configuration mode also supports numbered ACLs.

```
R1(config)# ip access-list standard 10
R1(config-std-nacl)# no 10
R1(config-std-nacl)# 5 deny host 192.168.1.10
R1(config-std-nacl)# exit
R1(config)# ip access-list resequence 10 10 10
```

`no 10` deletes ACE sequence 10 inside ACL configuration mode. Resequence sets the first entry to 10 and increments by 10.

Global `no access-list 10` deletes the entire list; use sequence numbers to remove individual ACEs safely.

## 2. Extended ACL syntax

```
permit|deny protocol source [source-port] destination [destination-port]
```

| Protocol | IP protocol number |
| --- | ---: |
| ip (matches any IPv4 protocol) | — |
| icmp | 1 |
| tcp | 6 |
| udp | 17 |
| eigrp | 88 |
| ospf | 89 |

Use protocol keywords or supported protocol numbers. Port conditions apply to TCP/UDP; ICMP can match message types (e.g. echo).

Source/destination address matching uses the same wildcard, host and any syntax as standard ACLs.

### Port operators

| Operator | Match |
| --- | --- |
| eq 80 | Exactly 80 |
| neq 80 | All except 80 |
| lt 1024 | Less than 1024 |
| gt 1024 | Greater than 1024 |
| range 10000 20000 | Inclusive range |

The position matters: a port operator immediately after the source address matches the source port. After the destination address it matches the destination port.

| ACE | Meaning |
| --- | --- |
| `deny tcp any host 10.0.1.100 eq 80` | Block HTTP to server |
| `permit udp any host 10.0.1.100 eq 53` | Allow UDP DNS queries to server |
| `deny udp any range 20000 30000 host 10.0.1.100` | Block source UDP ports 20000–30000 |
| `deny icmp host 192.168.1.10 any echo` | Block ping requests from PC |
| `permit ip any any` | Allow all remaining IPv4 traffic |

## 3. Configure an extended ACL

Requirement: block HTTPS from 192.168.1.0/24 to server 10.0.1.100; permit other traffic. R1's G0/0 faces the source LAN.

```
R1(config)# ip access-list extended WEB_POLICY
R1(config-ext-nacl)# 10 deny tcp 192.168.1.0 0.0.0.255 host 10.0.1.100 eq 443
R1(config-ext-nacl)# 20 permit ip any any
R1(config-ext-nacl)# exit
R1(config)# interface g0/0
R1(config-if)# ip access-group WEB_POLICY in
```

Use extended ACLs close to the **source** where practical, so unwanted traffic is dropped early.

Equivalent numbered syntax:

```
R1(config)# access-list 100 deny tcp 192.168.1.0 0.0.0.255 host 10.0.1.100 eq 443
R1(config)# access-list 100 permit ip any any
```

Apply using `ip access-group 100 in` instead of WEB_POLICY.

### Combine multiple requirements

If the same interface/direction requires blocking both HTTPS to one server and all traffic to 10.0.2.0/24, add the second ACE before the general permit:

```
R1(config)# ip access-list extended WEB_POLICY
R1(config-ext-nacl)# 15 deny ip 192.168.1.0 0.0.0.255 10.0.2.0 0.0.0.255
```

Do not attach a second ACL to the same interface/direction; it replaces the previous association.

Ordinary IP ACLs are stateless: a permit for a request does not automatically permit its reply. Consider both directions when filtering reply traffic, especially with restrictive allowlists.

### Block DNS or both web services

DNS can use both UDP and TCP, so block both when the requirement is to deny DNS access entirely. HTTP and HTTPS also require separate port matches.

```
R1(config)# ip access-list extended SERVICES
R1(config-ext-nacl)# deny udp 172.16.1.0 0.0.0.255 host 10.0.1.100 eq 53
R1(config-ext-nacl)# deny tcp 172.16.1.0 0.0.0.255 host 10.0.1.100 eq 53
R1(config-ext-nacl)# deny tcp 172.16.2.0 0.0.0.255 host 10.0.2.100 eq 80
R1(config-ext-nacl)# deny tcp 172.16.2.0 0.0.0.255 host 10.0.2.100 eq 443
R1(config-ext-nacl)# permit ip any any
```

Use actual server addresses and apply the relevant rules on the source-facing inbound interfaces (or a common transit interface with the correct direction).

## 4. Verify the policy

| Command | Check |
| --- | --- |
| `show ip access-lists` | ACE order and match counters |
| `show ip interface g0/0` | Correct ACL and direction |
| `show running-config` | Actual rules and interface configuration |

Try the blocked service and an allowed service. If rules are not matching, check protocol, source/destination, port placement, wildcard and ACE order. A successful ping does not prove HTTPS is allowed.
