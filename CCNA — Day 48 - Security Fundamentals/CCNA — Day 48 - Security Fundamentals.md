# Day 48 — Security Fundamentals

## Security Objectives

| Principle | Goal |
| --- | --- |
| Confidentiality | Limit access to authorised users |
| Integrity | Protect data against unauthorised changes |
| Availability | Keep systems and data accessible when needed |

A **vulnerability** is a weakness. An **exploit** takes advantage of it. A **threat** is a potential cause of harm. A **mitigation** reduces the likelihood or impact.

## Common Threats

| Threat | What to recognise | Example defence |
| --- | --- | --- |
| DoS / DDoS | Traffic or resource exhaustion from one or many sources | Monitoring, capacity planning and upstream filtering |
| Spoofing | Forged identity or source information | Source validation and access-layer controls |
| Reflection / amplification | Responses redirected to a victim, sometimes larger than the requests | Source address validation and restricted exposed services |
| On-path attack | Interception or alteration of communications | Authenticated encryption and certificate validation |
| Reconnaissance | Collection of information about hosts, services or people | Limit exposure and monitor unusual discovery activity |
| DHCP abuse | Pool exhaustion or a rogue server issuing harmful settings | DHCP snooping and rate limiting |

A **virus** attaches to a host program. A **worm** can spread independently. A **Trojan** disguises itself as legitimate software.

**Phishing** uses deceptive messages. Spear phishing targets specific people, whaling targets senior individuals, vishing uses voice and smishing uses SMS. A watering-hole attack compromises a site used by intended targets. Tailgating follows an authorised person into a restricted area.

## Identity and Access

Use unique strong passwords and MFA to limit exposure to guessing, password reuse and stolen credentials. **MFA** combines different categories: something you know, have or are.

A **digital certificate** binds an identity to a public key. The client validates the issuer, name and validity period against its trust settings.

| AAA function | Purpose |
| --- | --- |
| Authentication | Verify identity |
| Authorisation | Decide what access or actions are allowed |
| Accounting | Record activity |

**RADIUS** commonly uses UDP **1812** for authentication and **1813** for accounting. **TACACS+** uses TCP **49** and is commonly used for device administration.

Security programmes combine user awareness, access policies, physical controls, patching, monitoring and incident response.
