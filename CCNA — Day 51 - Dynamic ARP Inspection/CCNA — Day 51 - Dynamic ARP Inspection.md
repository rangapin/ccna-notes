# Day 51 — Dynamic ARP Inspection

## Validate ARP at the Access Layer

**Dynamic ARP Inspection (DAI)** checks ARP packets on untrusted ingress ports against authorised IP-to-MAC bindings. It helps stop ARP poisoning. DHCP clients normally provide bindings through **DHCP snooping**. Static hosts can be covered by an **ARP ACL**.

Trusted interfaces bypass DAI validation. DAI trust and DHCP snooping trust are configured separately.

## Enable DAI

```text
SW1(config)# ip arp inspection vlan 10
SW1(config)# interface g0/1
SW1(config-if)# ip arp inspection trust
```

Assume DHCP snooping is active for VLAN 10 and `G0/1` is an appropriate trusted uplink. The typical untrusted port rate is **15 ARP packets per second**. Change it with `ip arp inspection limit rate PACKETS_PER_SECOND`. An excessive rate can err-disable the port. Optional recovery uses `errdisable recovery cause arp-inspection`.

Configure any optional checks together, for example `ip arp inspection validate src-mac dst-mac ip`. They compare Ethernet and ARP MAC fields where applicable and reject invalid IP values. A new validation command replaces the earlier optional check set.

## Static Host Example

```text
SW1(config)# arp access-list STATIC_HOSTS
SW1(config-arp-nacl)# permit ip host 192.168.1.10 mac host 0011.2233.4455
SW1(config-arp-nacl)# exit
SW1(config)# ip arp inspection filter STATIC_HOSTS vlan 10
```

With this form, packets that match no ACL entry are checked against DHCP snooping bindings. An explicit deny drops the packet. The optional `static` keyword makes the ARP ACL authoritative for that VLAN, so account for every intended mapping before using it.

Check VLAN status and drops with `show ip arp inspection` and `show ip arp inspection statistics`. Use `show ip arp inspection interfaces` for trust and limits and `show ip dhcp snooping binding` for learned IP/MAC pairs.
