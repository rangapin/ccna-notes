# CCNA — Day 48: Security Fundamentals

## CIA Triad

The **CIA triad** forms the foundation of information security:

| Principle | Meaning |
| --- | --- |
| **Confidentiality** | Only authorized users should be able to access data |
| **Integrity** | Data should not be modified by unauthorized users |
| **Availability** | Systems and data should remain operational and accessible to authorized users |

---

## Vulnerability, Exploit, Threat, and Mitigation

A **vulnerability** is a potential weakness that can compromise the security of a system or information.

An **exploit** is something that can be used to take advantage of a vulnerability.

A **threat** is the potential for a vulnerability to be exploited.

A **mitigation** is a technique used to protect against a threat or reduce its impact.

```text
Vulnerability -> Exploit -> Threat
                     |
                 Mitigation
```

---

## Denial-of-Service Attacks

A **DoS (Denial-of-Service)** attack targets availability by making a service or system unavailable to legitimate users.

A **TCP SYN flood** exploits the TCP three-way handshake. The attacker sends many SYN messages but does not complete the connections, consuming resources on the target and potentially causing a DoS.

A **DDoS (Distributed Denial-of-Service)** attack uses many compromised devices at the same time. The group of infected devices is called a **botnet**.

---

## Spoofing and DHCP Exhaustion

To **spoof** an address is to use a fake source IP or MAC address.

A **DHCP exhaustion** attack floods a DHCP server with Discover messages using many spoofed MAC addresses. The server's address pool can become exhausted, preventing legitimate clients from obtaining addresses.

---

## Reflection and Amplification

In a **reflection attack**, the attacker sends traffic to another system, called a reflector, while spoofing the target's IP address as the source. The reflector sends its replies to the target.

An **amplification attack** is a more powerful form of reflection attack in which a relatively small request causes the reflector to generate a much larger response toward the target.

---

## Man-in-the-Middle Attacks

In a **man-in-the-middle (MITM)** attack, the attacker positions themselves between two devices so they can inspect and potentially modify communications.

**ARP spoofing**, also called **ARP poisoning**, is one way to perform a MITM attack. The attacker sends fraudulent ARP replies so a victim associates a legitimate IP address with the attacker's MAC address.

```text
Victim ----> Attacker ----> Destination
              |
        inspect/modify
```

---

## Reconnaissance

**Reconnaissance attacks** gather information about a target for use in a later attack. The information may include publicly available details about systems, employees, addresses, or services.

---

## Malware

**Malware** is malicious software designed to harm or compromise a system.

| Type | Description |
| --- | --- |
| **Virus** | Infects another program and spreads as the host program is shared or executed |
| **Worm** | Standalone malware that spreads without requiring user interaction |
| **Trojan horse** | Malware disguised as legitimate software |

---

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

---

## Password Attacks and Strong Passwords

A **dictionary attack** tries passwords from a list of common words and known password patterns.

A **brute-force attack** tries every possible combination until the password is found.

Strong passwords should use at least **8 characters**, preferably more, and combine uppercase letters, lowercase letters, numbers, and special characters. Passwords should also be changed regularly.

---

## Multi-Factor Authentication

**MFA (Multi-Factor Authentication)** requires more than one authentication factor.

The three factor categories are:

- **something you know** — password, PIN
- **something you have** — phone, badge, token
- **something you are** — fingerprint, retina scan, face scan, other biometrics

Using two different factor categories is **two-factor authentication**.

Two methods from the same category do not provide true multi-factor authentication. For example, a fingerprint plus a retina scan are both "something you are."

---

## Digital Certificates

**Digital certificates** can be used to prove the identity of the certificate holder, such as verifying the identity of a website.

An entity can send a **CSR (Certificate Signing Request)** to a **CA (Certificate Authority)**. The CA generates and signs the certificate.

---

## AAA

**AAA** stands for **Authentication, Authorization, and Accounting**.

| Function | Purpose |
| --- | --- |
| **Authentication** | Verifies the user's identity |
| **Authorization** | Determines what resources and actions the user is permitted to access |
| **Accounting** | Records the user's activity on the system |

<br>
Enter credentials and prove identity -> **Authentication**  
Receive permission to use a resource -> **Authorization**  
Record when and what the user did -> **Accounting**

Enterprises commonly use a dedicated AAA server. Cisco's AAA platform is **ISE (Identity Services Engine)**.

| Protocol | Standard | Transport |
| --- | --- | --- |
| **RADIUS** | Open standard | UDP **1812** and **1813** |
| **TACACS+** | Cisco proprietary | TCP **49** |

---

## Security Program Elements

**User awareness programs** make employees aware of security threats and risks, for example simulated phishing campaigns.

**User training programs** are more formal sessions covering topics such as corporate security policies, password practices, and threat avoidance.

**Physical access control** restricts access to protected areas such as network closets and data centers. Physical controls can also use multiple authentication factors, such as a badge plus a fingerprint.
