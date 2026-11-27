# CCNA — Day 34: Standard ACLs

## Access Control Lists

**ACL** stands for **Access Control List**.

An ACL is an ordered sequence of **ACEs (Access Control Entries)** that tell a router to **permit** or **deny** matching traffic.

ACLs can be used to control which packets a router forwards. Creating an ACL alone has no effect; the ACL must be **applied to an interface**.

---

## How ACLs Process Packets

A router checks ACL entries from **top to bottom**.

```text
Packet enters ACL
       ↓
Check ACE 1 ── match? ── Yes → permit/deny → STOP
       ↓ No
Check ACE 2 ── match? ── Yes → permit/deny → STOP
       ↓ No
      ...
       ↓
No ACE matches
       ↓
Implicit deny
       ↓
Packet dropped
```

<br>
Only the **first matching ACE** is used. Entries below a match are not evaluated.

Every ACL has an invisible **implicit deny** at the end. Traffic that does not match any configured permit entry is denied.

---

## Applying ACLs

An ACL can be applied **inbound** or **outbound** on an interface.

```text
Inbound ACL
Packet → ACL → routing decision → router

Outbound ACL
router → routing decision → ACL → Packet
```

A single interface can have one IPv4 ACL in each direction:

- one inbound ACL
- one outbound ACL

Apply an ACL:

```text
R1(config-if)# ip access-group {ACL-NUMBER | ACL-NAME} {in | out}
```

---

## Standard vs Extended ACLs

| ACL type | Can match |
| --- | --- |
| **Standard** | Source IPv4 address only |
| **Extended** | Source/destination IP, protocol, and source/destination Layer 4 ports |

Because standard ACLs only identify the source, they should generally be placed as close to the **destination** as possible. Placing them near the source can accidentally block that source from destinations that should still be reachable.

---

## Standard Numbered ACLs

Standard numbered ACL ranges are:

```text
1–99
1300–1999
```

Configure an ACE:

```text
R1(config)# access-list ACL-NUMBER {permit | deny} SOURCE-IP WILDCARD-MASK
```

Example:

```text
R1(config)# access-list 1 permit 192.168.1.0 0.0.0.255
```

Match one host:

```text
R1(config)# access-list 1 permit host 192.168.1.10
```

Match all source addresses:

```text
R1(config)# access-list 1 permit any
```

Add a remark:

```text
R1(config)# access-list 1 remark Allow LAN users
```

---

## Wildcard Masks in ACLs

A wildcard-mask bit of **0** means the corresponding address bit **must match**. A wildcard-mask bit of **1** means that bit can be ignored.

```text
192.168.1.0 0.0.0.255

192.168.1 = must match
last octet = any value
```

Useful shortcuts:

```text
host 192.168.1.10
```

is equivalent to:

```text
192.168.1.10 0.0.0.0
```

and:

```text
any
```

is equivalent to:

```text
0.0.0.0 255.255.255.255
```

---

## Standard Named ACLs

Enter named standard ACL configuration mode:

```text
R1(config)# ip access-list standard ACL-NAME
```

Add an ACE:

```text
R1(config-std-nacl)# [SEQUENCE-NUMBER] {permit | deny} SOURCE-IP WILDCARD-MASK
```

Named ACL configuration mode makes the ACL easier to read and allows entries to be managed by sequence number.

---

## Verification

Display all ACLs:

```text
R1# show access-lists
```

Display IP ACLs:

```text
R1# show ip access-lists
```
