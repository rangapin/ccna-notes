# CCNA — Day 57: Wireless Security

## Wireless Security Requirements

Wireless security depends on three main functions:

- **Authentication:** verifies who is allowed to access the network.
- **Encryption:** protects data from being read by unauthorized parties.
- **Integrity:** detects whether data has been altered.

Wireless networks also use a **group key** to protect broadcast and multicast traffic sent by the AP.

A **MIC (Message Integrity Check)** provides integrity protection for wireless frames.

---

## WEP

**WEP** stands for **Wired Equivalent Privacy**.

WEP uses RC4 encryption and a short initialization vector, making it vulnerable to attacks.

WEP is insecure and has been replaced by newer wireless security standards.

---

## Open Authentication

**Open authentication** does not verify the client's identity. Any client can complete the authentication process.

Authentication and encryption are separate concepts, so an open authentication method does not itself provide data confidentiality.

---

## 802.1X and EAP

Enterprise wireless networks can use **802.1X** with **EAP (Extensible Authentication Protocol)**.

Three main roles are involved:

| Role | Function |
| --- | --- |
| **Supplicant** | Client requesting access |
| **Authenticator** | Device providing access, such as an AP or switch |
| **Authentication server** | Validates credentials, commonly using RADIUS |

> **Memory aid:** **Supplicant asks. Authenticator controls access. Authentication server decides.** Think laptop → AP or controller → RADIUS server.

**Example:** a laptop requests access to the staff SSID. The AP or controller relays the laptop’s EAP exchange to the RADIUS server. The server returns its decision. The authenticator controls whether the laptop can send normal traffic.

---

## EAP Methods

| Method | Main characteristic |
| --- | --- |
| LEAP | Legacy Cisco method; insecure by modern standards |
| EAP-FAST | Uses a protected tunnel |
| PEAP | Server certificate protects client authentication in a TLS tunnel |
| EAP-TLS | Client and server certificates provide mutual authentication |

---

## WPA, WPA2, and WPA3

| Standard | Primary protection |
| --- | --- |
| **WPA** | TKIP |
| **WPA2** | CCMP |
| **WPA3** | Stronger AES-based protection; SAE in Personal mode |

TKIP is associated with legacy WPA. WPA2 uses AES-CCMP. WPA3 strengthens authentication and requires protected management frames; supported encryption suites depend on the mode.

---

## Personal and Enterprise Modes

| Mode | How the client proves its identity |
| --- | --- |
| WPA2-Personal | Uses a pre-shared key (PSK) shared by the WLAN’s users |
| WPA3-Personal | Uses a password with SAE |
| Enterprise | Uses 802.1X/EAP, often with individual credentials or certificates |

**When an employee leaves**, IT can revoke an individual Enterprise account or certificate. With one shared WPA2 password, removing that person’s access requires changing the password on the remaining devices too.

---

## WPA3 Improvements

WPA3 adds stronger security mechanisms, including:

- **PMF (Protected Management Frames)** to protect important management traffic.
- **SAE (Simultaneous Authentication of Equals)** for WPA3-Personal instead of the older PSK handshake process.
- **Forward secrecy**, which prevents previously captured traffic from being decrypted later if a key is compromised.
