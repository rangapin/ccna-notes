# Day 57 — Wireless Security

## Authentication, Encryption and Integrity

Authentication controls access. Encryption protects confidentiality. Integrity checks detect alteration. **Open System authentication** is a basic 802.11 exchange and can be used on both open and secured WLANs.

**WEP** is obsolete. It uses RC4 and a **24-bit initialisation vector (IV)**. The shared key is **40 bits** in WEP-64 and **104 bits** in WEP-128.

## Personal and Enterprise

Personal modes use a shared credential. **WPA2-Personal** uses a pre-shared key (PSK) workflow. **WPA3-Personal** uses **Simultaneous Authentication of Equals (SAE)**, which resists offline password guessing from a passive capture and provides forward secrecy.

In Enterprise mode, **802.1X** controls network access and **EAP** carries the authentication exchange.

| Role | Function |
| --- | --- |
| Supplicant | Client requesting access |
| Authenticator | AP, controller or switch that mediates access |
| Authentication server | Validates credentials, commonly using RADIUS |

| EAP method | Main characteristic |
| --- | --- |
| LEAP | Legacy Cisco password-based method |
| EAP-FAST | Establishes a protected tunnel, commonly using a Protected Access Credential |
| PEAP | Uses a server certificate to protect an inner authentication method |
| EAP-TLS | Uses certificates on both client and server |

## WPA Generations

| Generation | Common protection |
| --- | --- |
| WPA | TKIP, a legacy transition from WEP |
| WPA2 | AES-CCMP |
| WPA3 | Stronger authentication and mandatory Protected Management Frames (PMF). Cipher suites depend on the profile. |

**CCMP** and **GCMP** are AES-based protection suites. WPA3-Enterprise 192-bit mode uses **GCMP-256**. **PMF** protects selected management frames, including deauthentication and disassociation, after protection is established.
