# Security Fundamentals

## 1. CIA triad

| Principle | Purpose | Example control |
| --- | --- | --- |
| Confidentiality | Only authorized users can access data | Encryption/access controls |
| Integrity | Data cannot be changed without authorization | Integrity checks/digital signatures |
| Availability | Authorized users can access services when needed | Redundancy, backups |

| Term | Definition |
| --- | --- |
| Vulnerability | Weakness that could compromise a system |
| Exploit | Method that takes advantage of a vulnerability |
| Threat | Potential cause of harm |
| Mitigation | Control that reduces likelihood or impact |

## 2. Common network attacks

| Attack | What it does | Example mitigation |
| --- | --- | --- |
| DoS (Denial of Service) | Disrupts availability by exhausting resources | Rate limits, redundancy, filtering |
| DDoS (Distributed DoS) | DoS from multiple sources | Upstream DDoS protection |
| SYN flood | Abuses incomplete TCP connections to exhaust resources | SYN cookies, rate limits |
| Spoofing | Uses a forged IP/MAC identity | Source validation, DHCP snooping |
| Reflection | Redirects third-party responses toward target | Anti-spoofing, restrict exposed services |
| Amplification | Reflection with larger response than request | Restrict open amplifying services |
| Man-in-the-middle (MITM) | Intercepts/possibly alters communication | Authenticated encryption |
| ARP poisoning | False ARP mappings divert LAN traffic | Dynamic ARP Inspection |
| DHCP exhaustion/poisoning | Exhausts leases or supplies false settings | DHCP snooping, rate limits |
| Reconnaissance | Gathers information about systems | Limit exposure, monitor suspicious activity |

## 3. Malware

**Malware** is software designed to harm, compromise or misuse systems.

| Type | Distinction |
| --- | --- |
| Virus | Infects a host program |
| Worm | Spreads independently |
| Trojan horse | Disguises itself as legitimate software |
| Ransomware | Denies access to data or systems, often demanding payment |

Defenses include patching, endpoint protection, least privilege and tested backups.

## 4. Social engineering and passwords

| Attack | Meaning |
| --- | --- |
| Phishing | Fraudulent messages/links impersonate trusted parties |
| Spear phishing | Targeted phishing |
| Whaling | Targets high-profile people |
| Vishing | Voice/phone phishing |
| Smishing | SMS phishing |
| Watering hole | Compromises a website frequently visited by the target |
| Tailgating | Follows an authorized person into a restricted physical area |
| Dictionary attack | Attempts likely passwords from a list |
| Brute force | Attempts combinations to guess a password |

Use unique strong passwords, password managers, MFA, rate limits and user training. Do not equate using two passwords with MFA; they belong to the same factor.

### Multi-factor authentication (MFA)

| Factor | Example |
| --- | --- |
| Something you know | Password/PIN |
| Something you have | Hardware key or authenticator |
| Something you are | Fingerprint |

A digital certificate binds an identity to a public key. A trusted Certificate Authority (CA) signs certificates, enabling a client to verify the identity of a service (e.g. HTTPS).

## 5. AAA

**Authentication, Authorization and Accounting (AAA)** controls and monitors access.

| Function | Question |
| --- | --- |
| Authentication | Who are you? |
| Authorization | What may you do? |
| Accounting | What did you do? |

Central AAA servers avoid managing separate credentials on every device. Cisco Identity Services Engine (ISE) provides AAA/network-access services.

| Protocol | Transport | Typical use |
| --- | --- | --- |
| RADIUS (Remote Authentication Dial-In User Service) | UDP 1812 authentication, 1813 accounting | Network access, 802.1X |
| TACACS+ (Terminal Access Controller Access-Control System Plus) | TCP 49 | Network device administration, granular command authorization |

RADIUS is an open standard; TACACS+ originated as Cisco proprietary and is now documented in an informational RFC. Traditional RADIUS obscures the password, not the whole payload; TACACS+ protects its body but has legacy security limitations. Use appropriate secure deployment controls.

## 6. Security program elements

- **User awareness:** make users aware of risks and suspicious activity.
- **User training:** formal education on security policies and procedures.
- **Physical access control:** restrict access to equipment racks, network closets and systems.
- **Security policies:** define acceptable behavior, access permissions and incident reporting.
