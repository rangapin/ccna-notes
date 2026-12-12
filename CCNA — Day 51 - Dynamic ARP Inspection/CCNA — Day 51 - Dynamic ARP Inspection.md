# CCNA — Day 51: Dynamic ARP Inspection

## Dynamic ARP Inspection

**DAI (Dynamic ARP Inspection)** is a switch security feature that inspects ARP messages received on **untrusted ports**.

DAI helps prevent ARP spoofing / ARP poisoning attacks by checking whether the sender IP and sender MAC in an ARP message are legitimate.

All ports are **untrusted by default**.

Trusted interfaces bypass DAI inspection.

## DAI Validation

**DHCP snooping** learns an IP-to-MAC binding during the lease. **DAI** checks later ARP messages against that information.

On an untrusted port, the switch checks the ARP sender’s IP and MAC addresses against trusted information.

| Source of trusted information | When it helps |
| --- | --- |
| DHCP snooping binding table | The client obtained its address through DHCP |
| ARP access control list (ACL) | A static host has no DHCP binding |

> **Memory aid:** **Lease → binding. Static → ARP ACL.** DHCP snooping learns the first mapping. You supply the second.

For Day 50’s PC, an ARP message claiming `192.168.10.21` with MAC `0011.2233.4455` matches the binding. The same IP with a different sender MAC fails the check unless another trusted mapping permits it.

## Enabling DAI

```text
SW1(config)# ip arp inspection vlan 10
SW1(config)# interface g0/24
SW1(config-if)# ip arp inspection trust
```

**DAI and DHCP snooping have separate trust settings.** Here G0/24 leads to trusted infrastructure. Client port G0/1 stays untrusted. If a static printer stops working, check for a missing binding before changing the port’s trust.

## DAI Rate Limiting

DAI rate limiting is enabled on **untrusted ports by default** at **15 ARP packets per second**.

Configure a rate limit:

```text
SW1(config-if)# ip arp inspection limit rate PACKETS [burst interval SECONDS]
```

If the limit is exceeded, the interface can become err-disabled.

Enable automatic recovery:

```text
SW1(config)# errdisable recovery cause arp-inspection
```

## Optional Validation Checks

Additional checks can validate source MAC, destination MAC, and IP information:

```text
SW1(config)# ip arp inspection validate src-mac dst-mac ip
```

All desired checks must be entered in the same command.

One, two, or all three may be enabled.

These checks are performed in addition to the standard sender IP/MAC validation.

## ARP ACLs

Hosts using static IP addresses do not appear in the DHCP snooping binding table.

**ARP ACLs** can provide trusted IP-to-MAC mappings for these hosts.

Create the list, permit the IP-to-MAC mapping and apply the list to a VLAN.

```text
SW1(config)# arp access-list PRINTER
SW1(config-arp-nacl)# permit ip host 192.168.10.5 mac host 00aa.bbcc.ddee
SW1(config-arp-nacl)# exit
SW1(config)# ip arp inspection filter PRINTER vlan 10
```

Without the `static` keyword, unmatched hosts can still be checked against DHCP snooping bindings.

## Verify

| Privileged EXEC command | What to check |
| --- | --- |
| `show ip arp inspection` | DAI configuration and statistics |
| `show ip arp inspection interfaces` | DAI settings per interface |
