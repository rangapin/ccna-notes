# CCNA — Day 35: Extended ACLs

## Editing ACLs with Sequence Numbers

ACL entries have **sequence numbers**. Named ACL configuration mode allows individual entries to be removed without deleting the entire ACL.

Delete one ACE:

```text
R1(config-std-nacl)# no SEQUENCE-NUMBER
```

Individual entries cannot be removed from a numbered ACL using the old global `access-list` syntax. Removing the numbered ACL from global configuration deletes the entire ACL.

Resequence an ACL:

```text
R1(config)# ip access-list resequence {ACL-NUMBER | ACL-NAME} STARTING-SEQUENCE-NUMBER INCREMENT
```

Example:

```text
R1(config)# ip access-list resequence 10 10 10
```

---

## Extended ACLs

Extended ACLs can match much more specific traffic than standard ACLs.

They can match:

- Layer 3 protocol
- source IPv4 address
- destination IPv4 address
- source TCP/UDP port
- destination TCP/UDP port

Because they can precisely identify unwanted traffic, extended ACLs should generally be placed as close to the **source** as possible so denied packets do not travel unnecessarily through the network.

---

## Extended ACL Numbers

Extended numbered ACL ranges are:

```text
100–199
2000–2699
```

Enter named or numbered extended ACL configuration mode:

```text
R1(config)# ip access-list extended {ACL-NAME | ACL-NUMBER}
```

---

## Matching Protocols

An extended ACL begins by specifying the protocol to match.

Important IP protocol numbers include:

| Protocol | IP protocol number |
| --- | ---: |
| ICMP | **1** |
| TCP | **6** |
| UDP | **17** |
| EIGRP | **88** |
| OSPF | **89** |

`ip` can be used to match all IPv4 traffic regardless of the encapsulated protocol.

---

## Matching Source and Destination IP Addresses

General extended ACL syntax:

```text
{permit | deny} PROTOCOL SOURCE-IP SOURCE-WILDCARD DESTINATION-IP DESTINATION-WILDCARD
```

Example:

```text
deny ip 192.168.2.0 0.0.0.255 10.0.2.0 0.0.0.255
```

Use `host` for one specific address:

```text
deny tcp host 192.168.1.10 host 10.0.1.100
```

Use `any` to match all addresses:

```text
permit ip any any
```

A final explicit `permit ip any any` is often used when an ACL should deny only selected traffic and permit everything else; otherwise the **implicit deny** blocks unmatched traffic.

---

## Matching TCP and UDP Ports

When the selected protocol is TCP or UDP, source and destination port conditions can also be specified.

| Operator | Meaning |
| --- | --- |
| `eq PORT-NUMBER` | Equal to one port |
| `gt PORT-NUMBER` | Greater than the port |
| `lt PORT-NUMBER` | Less than the port |
| `neq PORT-NUMBER` | Any port except this port |
| `range LOW-PORT HIGH-PORT` | Inclusive range of ports |

Example — block HTTPS from `192.168.1.0/24` to one server:

```text
R1(config)# ip access-list extended HTTP_SRV1
R1(config-ext-nacl)# deny tcp 192.168.1.0 0.0.0.255 host 10.0.1.100 eq 443
R1(config-ext-nacl)# permit ip any any
```

The port condition after the destination address matches the **destination port**.

Full syntax can include ports on both sides:

```text
{permit | deny} {tcp | udp} SOURCE [eq SOURCE-PORT] DESTINATION [eq DESTINATION-PORT]
```

---

## Lab Examples

Block DNS (port 53) from 172.16.1.0/24 to SRV1. DNS uses **both UDP and TCP**, so deny both:

```text
R1(config)# ip access-list extended 100
R1(config-ext-nacl)# deny udp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53
R1(config-ext-nacl)# deny tcp 172.16.1.0 0.0.0.255 host 192.168.1.100 eq 53
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# interface g0/0
R1(config-if)# ip access-group 100 in            ! inbound, close to the source
```

Requirements that share a source can go in **one ACL**. Here 172.16.2.0/24 can't reach PC1 at all, and can't reach HTTP (TCP 80) or HTTPS (TCP 443) on SRV2:

```text
R1(config)# ip access-list extended 101
R1(config-ext-nacl)# deny ip 172.16.2.0 0.0.0.255 host 172.16.1.1          ! all traffic → protocol ip
R1(config-ext-nacl)# deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 80
R1(config-ext-nacl)# deny tcp 172.16.2.0 0.0.0.255 host 192.168.2.100 eq 443
R1(config-ext-nacl)# permit ip any any
R1(config-ext-nacl)# interface g0/1
R1(config-if)# ip access-group 101 in
```

If the source's default gateway is a pair of HSRP routers, apply the ACL **inbound on the SVI of both** routers, so the standby enforces it after a failover.

Blocking DNS doesn't block traffic itself. A host can't resolve a name, but it can still reach the IP address directly.

---

## Numbered Extended ACL Syntax

A numbered extended ACE can be created directly from global configuration mode:

```text
R1(config)# access-list ACL-NUMBER {permit | deny} PROTOCOL SOURCE DESTINATION
```

Source and destination can use `host`, `any`, or an address with a wildcard mask.

---

## Applying and Verifying ACLs

Apply an ACL to an interface:

```text
R1(config-if)# ip access-group {ACL-NUMBER | ACL-NAME} {in | out}
```

Display ACL information:

```text
R1# show ip access-lists
```

View which ACLs are applied to an interface:

```text
R1# show ip interface INTERFACE-ID
```
