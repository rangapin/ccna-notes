# CCNA — Day 48: Security Fundamentals

## CIA Triad

The **CIA triad** forms the foundation of information security:

| Principle | Meaning |
| --- | --- |
| **Confidentiality** | Only authorized users should be able to access data |
| **Integrity** | Data should not be modified by unauthorized users |
| **Availability** | Systems and data should remain operational and accessible to authorized users |

## Vulnerability, Exploit, Threat, and Mitigation

| Term | Question | Meaning |
| --- | --- | --- |
| **Vulnerability** | What’s weak? | A weakness in a system |
| **Exploit** | How could it be used? | A way to take advantage of the weakness |
| **Threat** | What could happen? | The possibility that the weakness will be exploited |
| **Mitigation** | What reduces the risk? | A control that prevents the threat or limits its impact |

## Denial-of-Service Attacks

A **DoS (Denial-of-Service)** attack targets availability by making a service or system unavailable to legitimate users.

A **TCP SYN flood** exploits the TCP three-way handshake.

The attacker sends many SYN messages but does not complete the connections, consuming resources on the target and potentially causing a DoS.

A **DDoS (Distributed Denial-of-Service)** attack uses many compromised devices at the same time.

The group of infected devices is called a **botnet**.

## Spoofing and DHCP Exhaustion

To **spoof** an address is to use a fake source IP or MAC address.

A **DHCP exhaustion** attack floods a DHCP server with Discover messages using many spoofed MAC addresses.

The server's address pool can become exhausted, preventing legitimate clients from obtaining addresses.

## Reflection and Amplification

In a **reflection attack**, the attacker sends traffic to another system, called a reflector, while spoofing the target's IP address as the source.

The reflector sends its replies to the target.

An **amplification attack** is a more powerful form of reflection attack in which a relatively small request causes the reflector to generate a much larger response toward the target.

## Man-in-the-Middle Attacks

In a **man-in-the-middle (MITM)** attack, the attacker positions themselves between two devices so they can inspect and potentially modify communications.

**ARP spoofing**, also called **ARP poisoning**, is one way to perform a MITM attack.

The attacker sends fraudulent ARP replies so a victim associates a legitimate IP address with the attacker's MAC address.

```text
Victim ----> Attacker ----> Destination
              |
        inspect/modify
```

## Reconnaissance

**Reconnaissance attacks** gather information about a target for use in a later attack.

The information may include publicly available details about systems, employees, addresses, or services.

## Malware

**Malware** is malicious software designed to harm or compromise a system.

| Type | Description |
| --- | --- |
| **Virus** | Infects another program and spreads as the host program is shared or executed |
| **Worm** | Standalone malware that spreads without requiring user interaction |
| **Trojan horse** | Malware disguised as legitimate software |

## Social Engineering

**Social engineering** uses psychological manipulation to make a person reveal information or perform an action.

| Attack | Description |
| --- | --- |
| **Phishing** | Fraudulent messages, commonly email, designed to appear legitimate |
| **Spear phishing** | Targeted phishing aimed at a particular person or organization |
| **Whaling** | Phishing aimed at high-profile individuals |
| **Vishing** | Phishing performed over the phone |
| **Smishing** | Phishing using SMS text messages |
| **Watering hole** | Compromises a site frequently visited by the intended targets |
| **Tailgating** | Entering a restricted area by following an authorized person |

## Password Attacks and Strong Passwords

A **dictionary attack** tries passwords from a list of common words and known password patterns.

A **brute-force attack** tries every possible combination until the password is found.

Prefer long, unique passwords and change them if compromise is suspected. Password policies can enforce length, complexity and reuse restrictions. Alternatives include MFA, certificates and biometrics. Password policies can enforce length, complexity and reuse restrictions. Alternatives include MFA, certificates and biometrics.

## Multi-Factor Authentication

**MFA (Multi-Factor Authentication)** requires more than one authentication factor.

| Factor | Examples |
| --- | --- |
| Something you **know** | Password, PIN |
| Something you **have** | Phone, badge, token |
| Something you **are** | Fingerprint, retina scan, face scan |

**Count categories, not checks.**

Fingerprint + retina scan = two checks, but only one factor.

Badge + fingerprint = two categories, so this is **two-factor authentication**.

## Digital Certificates

**Digital certificates** can be used to prove the identity of the certificate holder, such as verifying the identity of a website.

An entity can send a **CSR (Certificate Signing Request)** to a **CA (Certificate Authority)**.

The CA generates and signs the certificate.

## AAA

**AAA** stands for **Authentication, Authorization, and Accounting**.

| Function | Question | Example |
| --- | --- | --- |
| **Authentication** | Who are you? | Verify login credentials |
| **Authorization** | What can you do? | Permit access to a resource |
| **Accounting** | What did you do? | Record the action and time |

> **Memory aid:** **Prove it, permit it, log it** — authentication, authorization, accounting.

**Example:** a technician logs in successfully, runs `show interfaces`, then gets denied when trying to change a port. Authentication succeeded. Authorization limited the commands. Accounting can record the session and commands for review.

Cisco's AAA platform is **ISE (Identity Services Engine)**.

| Protocol | Standard | Transport |
| --- | --- | --- |
| **RADIUS** | Open standard | UDP **1812** and **1813** |
| **TACACS+** | Cisco-developed | TCP **49** |

## Security Program Elements

**User awareness programs** make employees aware of security threats and risks, for example simulated phishing campaigns.

**User training programs** are more formal sessions covering topics such as corporate security policies, password practices, and threat avoidance.

**Physical access control** restricts access to protected areas such as network closets and data centers.

Physical controls can also use multiple authentication factors, such as a badge plus a fingerprint.
