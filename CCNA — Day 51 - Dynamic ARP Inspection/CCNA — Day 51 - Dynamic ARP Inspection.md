# CCNA — Day 51: Dynamic ARP Inspection

## Dynamic ARP Inspection

**DAI (Dynamic ARP Inspection)** is a switch security feature that inspects ARP messages received on **untrusted ports**.

DAI helps prevent ARP spoofing / ARP poisoning attacks by checking whether the sender IP and sender MAC in an ARP message are legitimate.

All ports are **untrusted by default**.

Trusted interfaces bypass DAI inspection.

## DAI Validation

**DHCP snooping builds the binding table.

DAI uses it to check ARP messages.**

On an untrusted port, the switch checks the ARP sender’s IP and MAC addresses against trusted information.

| Source of trusted information | When it helps |
| --- | --- |
| DHCP snooping binding table | The client obtained its address through DHCP |
| ARP access control list (ACL) | A static host has no DHCP binding |

A valid mapping passes the check.

An invalid mapping is dropped.

## Enabling DAI

Enable DAI for a VLAN:

```text
SW1(config)# ip arp inspection vlan VLAN-NUMBER
```

Configure an interface as trusted:

```text
SW1(config-if)# ip arp inspection trust
```

Uplinks toward trusted network infrastructure are commonly configured as trusted, while client-facing ports remain untrusted.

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
SW1(config)# arp access-list NAME
SW1(config-arp-nacl)# permit ip host IP-ADDRESS mac host MAC-ADDRESS
SW1(config-arp-nacl)# exit
SW1(config)# ip arp inspection filter NAME vlan VLAN-NUMBER
```

Use the **same name** in the first and last commands.

## Verify

| Privileged EXEC command | What to check |
| --- | --- |
| `show ip arp inspection` | DAI configuration and statistics |
| `show ip arp inspection interfaces` | DAI settings per interface |
