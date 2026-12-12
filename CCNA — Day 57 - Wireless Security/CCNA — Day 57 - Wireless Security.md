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

WEP uses the **RC4** encryption algorithm and combines a shared key with a **24-bit IV (Initialization Vector)**.

| WEP key | Shared-key portion | IV | Total |
| --- | ---: | ---: | ---: |
| WEP-64 | 40 bits | 24 bits | 64 bits |
| WEP-128 | 104 bits | 24 bits | 128 bits |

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

### LEAP

**LEAP** stands for **Lightweight EAP**. It uses mutual challenge/response authentication and dynamically generated WEP keys.

### EAP-FAST

**EAP-FAST** stands for **EAP Flexible Authentication via Secure Tunneling**.

A **PAC (Protected Access Credential)** is supplied to the client and used to establish a protected TLS tunnel. User authentication then occurs inside the tunnel.

### PEAP

**PEAP (Protected EAP)** uses a certificate on the authentication server to establish a TLS tunnel. The client then authenticates inside the protected tunnel, for example using **MS-CHAP (Microsoft Challenge-Handshake Authentication Protocol)**.

### EAP-TLS

**EAP-TLS** stands for **EAP Transport Layer Security**. It uses certificates on both the authentication server and the supplicant, providing mutual certificate-based authentication.

---

## WPA, WPA2, and WPA3

| Standard | Primary protection |
| --- | --- |
| **WPA** | TKIP |
| **WPA2** | CCMP |
| **WPA3** | GCMP |

### TKIP

**TKIP** stands for **Temporal Key Integrity Protocol**. It was designed as an improvement to WEP while retaining compatibility with older hardware and is associated with WPA.

### CCMP

**CCMP** stands for **Counter/CBC-MAC Protocol**. It uses **AES** counter mode for encryption and **CBC-MAC (Cipher Block Chaining Message Authentication Code)** for integrity. It is associated with WPA2.

### GCMP

**GCMP** stands for **Galois/Counter Mode Protocol**. It uses AES counter-mode encryption with **GMAC (Galois Message Authentication Code)** integrity protection and is associated with WPA3.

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
