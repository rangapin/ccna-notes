# Dynamic ARP Inspection (DAI)

**Dynamic ARP Inspection (DAI)** protects a LAN from false ARP messages by checking the IP-to-MAC mappings advertised in incoming ARP packets.

## 1. ARP poisoning

| ARP message | Normal destination |
| --- | --- |
| Request | Broadcast |
| Reply | Unicast to requester |
| Gratuitous ARP | Usually broadcast; sender announces its own mapping |

ARP has no built-in authentication. An attacker can advertise a false mapping for the default gateway, causing hosts to send traffic to the attacker's MAC address instead. This can enable a **man-in-the-middle (MITM)** attack.

## 2. How DAI works

DAI examines ARP requests and replies received on untrusted ports. It compares the advertised sender IP/MAC mapping with the **DHCP snooping binding table**.

| Port | Behavior |
| --- | --- |
| Untrusted (default) | Validate incoming ARP; drop invalid packets |
| Trusted | Bypass DAI validation |

Trust infrastructure-facing links only when the attached network is appropriately protected. Leave ordinary host ports untrusted.

DAI checks ARP, not ordinary IP packets. DHCP snooping protects DHCP and supplies the binding information.

## 3. Configure DAI

First configure DHCP snooping (Day 50) and ensure clients obtain valid bindings. Unlike DHCP snooping, DAI needs only one global command to enable it for a VLAN.

```
SW1(config)# ip arp inspection vlan 1
SW1(config)# interface g0/1
SW1(config-if)# ip arp inspection trust
SW1(config-if)# exit
SW1(config)# ip arp inspection validate src-mac dst-mac ip
```

Repeat on SW2, trusting the appropriate switch/router links. Use the actual interface IDs.

Additional validation is disabled by default:

| Check | What is validated |
| --- | --- |
| `src-mac` | Ethernet source MAC matches ARP sender MAC |
| `dst-mac` | Ethernet destination MAC matches ARP target MAC in replies |
| `ip` | Reject invalid ARP IP addresses (0.0.0.0, 255.255.255.255 or multicast) |

Specify all required checks in **one command**. A subsequent validation command replaces the previous selection.

## 4. Rate limiting

Untrusted interfaces default to **15 ARP packets per second**; trusted ports have no default limit.

```
SW1(config)# interface f0/1
SW1(config-if)# ip arp inspection limit rate 25 burst interval 2
SW1(config-if)# exit
SW1(config)# errdisable recovery cause arp-inspection
```

The example permits a rate of 25 packets/s over a two-second interval. Exceeding the configured limit can err-disable the interface.

## 5. Static IP hosts

A host with a static IP has no DHCP snooping binding. An **ARP ACL** can authorize its mapping without trusting the entire port.

```
SW1(config)# arp access-list STATIC-HOSTS
SW1(config-arp-nacl)# permit ip host 192.168.1.10 mac host 0011.2233.4455
SW1(config-arp-nacl)# exit
SW1(config)# ip arp inspection filter STATIC-HOSTS vlan 1
```

Without the optional `static` keyword, unmatched mappings can still be checked against DHCP snooping bindings.

## 6. Verification

| Command | Check |
| --- | --- |
| `show ip arp inspection` | Enabled VLANs, ACLs and validation settings |
| `show ip arp inspection interfaces` | Trust and rate limits |
| `show ip arp inspection statistics` | Forwarded/dropped ARP packets |
| `show ip dhcp snooping binding` | Valid IP/MAC bindings |

If DHCP succeeds but pings fail after enabling DAI, check for missing bindings, incorrect trust settings or static hosts without ARP ACL entries.
