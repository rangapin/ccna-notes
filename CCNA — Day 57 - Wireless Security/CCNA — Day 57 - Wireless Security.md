# Wireless Security

| Security function | Purpose |
| --- | --- |
| Authentication | Verify the identity of a device or user |
| Encryption | Prevent unauthorized reading of traffic |
| Integrity | Detect modification of messages |

A Message Integrity Code (MIC) helps validate message integrity. Unicast traffic normally uses a per-client key; broadcast/multicast traffic uses a group key.

## 1. Original 802.11 authentication

| Method | Behavior |
| --- | --- |
| Open System | No identity verification at this authentication stage |
| Shared Key | WEP challenge-response using a shared secret |

Open System authentication can precede modern WPA security; it does not necessarily mean the WLAN has no encryption.

**WEP (Wired Equivalent Privacy)** uses RC4 with a 40- or 104-bit key plus a 24-bit initialization vector (IV). Its weaknesses make it unsuitable for secure networks.

## 2. 802.1X and EAP

**802.1X** provides port-based network access control. **EAP (Extensible Authentication Protocol)** supports multiple authentication methods.

| Role | Device |
| --- | --- |
| Supplicant | Client requesting access |
| Authenticator | AP/WLC or access switch controlling access |
| Authentication server | Typically a RADIUS server validating credentials |

The authenticator relays authentication messages; the RADIUS server determines whether the client is allowed access.

| EAP method | How it authenticates |
| --- | --- |
| LEAP | Cisco legacy mutual password-based authentication; vulnerable |
| EAP-FAST | Protected Access Credential (PAC) can establish a protected tunnel |
| PEAP | Server certificate establishes TLS tunnel; client commonly uses password inside |
| EAP-TLS | Client and server authenticate using certificates |

EAP-TLS provides strong mutual authentication but requires certificate management.

## 3. Encryption and integrity protocols

| Protocol | Encryption/integrity |
| --- | --- |
| WEP | RC4; insecure integrity mechanism |
| TKIP | RC4 with key mixing and MIC; obsolete |
| CCMP | AES counter-mode encryption + CBC-MAC integrity |
| GCMP | AES counter-mode encryption + Galois MAC integrity |

TKIP (Temporal Key Integrity Protocol) was designed as an improvement over WEP for existing hardware.

CCMP means Counter Mode with Cipher Block Chaining Message Authentication Code Protocol. GCMP means Galois/Counter Mode Protocol.

## 4. WPA security generations

| Generation | Personal authentication | Enterprise authentication | Cipher association |
| --- | --- | --- | --- |
| WPA | PSK | 802.1X/EAP | TKIP |
| WPA2 | PSK | 802.1X/EAP | CCMP (AES) |
| WPA3 | SAE | 802.1X/EAP | Modern AES ciphers, including GCMP |

**PSK (Pre-Shared Key):** clients share a configured secret. No RADIUS server is needed for Personal mode.

**Enterprise:** users/devices authenticate individually through 802.1X/EAP and RADIUS.

**SAE (Simultaneous Authentication of Equals)** replaces WPA2's PSK authentication mechanism in WPA3-Personal. It resists offline password guessing from captured handshakes and provides forward secrecy.

WPA3 requires Protected Management Frames (PMF), which protect certain management frames against forgery.

The course associates GCMP with WPA3. WPA3 does not universally require GCMP: CCMP-128 can be used in WPA3-Personal, while the 192-bit Enterprise security suite uses GCMP-256.

Avoid WEP, WPA/TKIP and deprecated EAP methods in modern deployments.
