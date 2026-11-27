# CCNA — Day 51: Dynamic ARP Inspection

## Dynamic ARP Inspection

**DAI (Dynamic ARP Inspection)** is a switch security feature that inspects ARP messages received on **untrusted ports**.

DAI helps prevent ARP spoofing / ARP poisoning attacks by checking whether the sender IP and sender MAC in an ARP message are legitimate.

All ports are **untrusted by default**. Trusted interfaces bypass DAI inspection.

---

## DAI Validation

For an ARP message received on an untrusted port, DAI checks the **sender MAC address** and **sender IP address** against trusted information from:

- the **DHCP snooping binding table**
- configured **ARP ACLs**

If the information is valid, the ARP message is forwarded. Invalid messages are dropped.

```text
ARP received on untrusted port
          |
          v
Check sender IP + sender MAC
          |
     +----+----+
     |         |
   valid     invalid
     |         |
  forward     drop
```

---

## Enabling DAI

Enable DAI for a VLAN:

```text
SW1(config)# ip arp inspection vlan VLAN-ID
```

Unlike DHCP snooping, DAI has **no global enable command**. It's enabled per VLAN only.

Configure an interface as trusted:

```text
SW1(config-if)# ip arp inspection trust
```

Uplinks toward trusted network infrastructure are commonly configured as trusted, while client-facing ports remain untrusted.

- The port toward the **router / DHCP server** must be trusted for **both** DHCP snooping and DAI. Otherwise DHCP fails or the router's ARP replies are dropped.
- A link **between two switches** that both run DAI can be trusted or untrusted. Untrusted is more secure because it catches anything the other switch missed, but it costs more processing.

---

## DAI Rate Limiting

DAI rate limiting is enabled on **untrusted ports by default** at **15 ARP packets per second**. Trusted ports have **no** rate limit by default. Packet Tracer wrongly shows 15 pps on them too.

Configure a rate limit:

```text
SW1(config-if)# ip arp inspection limit rate PACKETS-PER-SECOND [burst interval SECONDS]
```

If the limit is exceeded, the interface can become err-disabled.

Enable automatic recovery:

```text
SW1(config)# errdisable recovery cause arp-inspection
```

---

## Optional Validation Checks

Additional checks can validate source MAC, destination MAC, and IP information:

```text
SW1(config)# ip arp inspection validate [src-mac] [dst-mac] [ip]
```

All desired checks must be entered in the same command. One, two, or all three may be enabled. The order doesn't matter:

```text
SW1(config)# ip arp inspection validate dst-mac ip src-mac     ! example: all three
```

These checks are performed in addition to the standard sender IP/MAC validation.

---

## ARP ACLs

Hosts using static IP addresses do not appear in the DHCP snooping binding table. **ARP ACLs** can provide trusted IP-to-MAC mappings for these hosts.

Create an ARP ACL:

```text
SW1(config)# arp access-list ARP-ACL-NAME
```

Permit a specific IP/MAC mapping:

```text
SW1(config-arp-nacl)# permit ip host IP-ADDRESS mac host MAC-ADDRESS
```

Apply the ARP ACL to a VLAN:

```text
SW1(config)# ip arp inspection filter ARP-ACL-NAME vlan VLAN-ID
```

---

## Verification

Show DAI configuration and statistics:

```text
SW1# show ip arp inspection
```

Show DAI information for interfaces:

```text
SW1# show ip arp inspection interfaces
```
