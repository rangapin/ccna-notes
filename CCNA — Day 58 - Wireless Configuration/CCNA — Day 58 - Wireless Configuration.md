# CCNA — Day 58: Wireless Configuration

## Split-MAC Wireless Topology

In a lightweight AP deployment, APs connect to a **WLC (Wireless LAN Controller)** using CAPWAP tunnels.

The AP-facing switch ports are **access ports** in the management VLAN. The WLC carries the management and client VLANs over a trunk connection.

```text
                         +---- AP1
                         |
Client VLANs ---- SW1 ---+---- AP2
                  ||
                  || static LAG / trunk
                  ||
                 WLC
```

<br>
A WLC can connect to a switch using a **LAG (Link Aggregation Group)** for additional bandwidth and redundancy.

WLCs support **static LAG only**. PAgP and LACP are not used.

Example switch-side EtherChannel configuration:

```text
SW1(config)# interface range g0/1 - 2
SW1(config-if-range)# channel-group 1 mode on
SW1(config-if-range)# interface port-channel 1
SW1(config-if)# switchport mode trunk
```

The management VLAN must be tagged (or untagged) the **same way on both sides**. If the WLC sends management traffic untagged, make the management VLAN the **native VLAN** on the switch trunk.

---

## Management and Client VLANs

A typical deployment separates management traffic from wireless client traffic.

```text
VLAN 10   Management
VLAN 100  Internal WLAN
VLAN 200  Guest WLAN
```

The APs receive management IP addresses in the management VLAN. Wireless traffic is carried inside CAPWAP tunnels from the APs to the WLC, where each WLAN is mapped to the appropriate VLAN.

```text
SSID Internal -> VLAN 100
SSID Guest    -> VLAN 200
```

The switch then performs Layer 3 routing between VLANs where permitted.

Without FlexConnect, all client traffic is tunneled to the WLC. So a remote site's AP only needs an access port in the management VLAN, and that site doesn't need a Wi-Fi VLAN. Clients are put into the Wi-Fi VLAN at the WLC's site.

---

## AP Discovery

An AP must discover the IP address of a WLC before forming its CAPWAP tunnel.

**DHCP option 43** can provide the WLC's IP address to APs during DHCP configuration:

```text
R1(dhcp-config)# option 43 ip WLC-IP
```

It's **needed for APs at a remote site**, where their broadcast discovery can't reach the WLC.

Option 43 isn't needed when the WLC is in the **same subnet** as the APs. The APs send **broadcast CAPWAP discovery** messages and the local WLC replies.

---

## WLC Ports and Interfaces

In WLC terminology:

- a **port** is physical
- an **interface** is logical

### Physical ports

| Port | Purpose |
| --- | --- |
| **Service** | Out-of-band management; connects to a switch access port |
| **Distribution system** | Main network/data connection; usually a trunk and can participate in a LAG |
| **Console** | Local CLI access |
| **Redundancy** | Connects to another WLC for high availability |

### Logical interfaces

| Interface | Purpose |
| --- | --- |
| **Management** | Main WLC management interface; CAPWAP tunnels terminate here |
| **Redundancy management** | Management of the standby WLC in an HA pair |
| **Virtual** | Used for client-related functions such as DHCP relay and web authentication |
| **Service-port** | Bound to the physical service port for out-of-band management |
| **Dynamic** | Maps a WLAN to a VLAN |

---

## Initial WLC Setup

Initial WLC setup includes values such as:

- system name
- administrator credentials
- LAG setting
- management IP address, subnet mask, VLAN, and default gateway
- virtual interface IP address
- country/regulatory domain
- enabled wireless bands
- automatic RF management
- NTP server

After the management interface is configured, the WLC GUI can be accessed over the network using **HTTP or HTTPS**. Some models (e.g. the 3504) allow only HTTPS by default.

GUI locations to know:

| Task | Tab |
| --- | --- |
| See joined APs / why an AP failed to join | **Monitor** → Statistics → AP Join |
| Create/edit interfaces (dynamic interfaces) | **Controller** → Interfaces |
| Create/edit WLANs | **WLANs** → Create New → Go |

---

## Creating Dynamic Interfaces

A dynamic interface maps wireless traffic to a wired VLAN.

For example:

```text
Dynamic interface: Internal
VLAN:              100
IP subnet:          10.0.0.0/24

Dynamic interface: Guest
VLAN:              200
IP subnet:          10.1.0.0/24
```

The corresponding VLANs must also be allowed on the WLC's trunk connection to the switch.

Fields to set on a new dynamic interface: interface name, VLAN ID, **physical port**, IP address, netmask, **gateway** (e.g. the switch SVI) and **primary DHCP server**.

---

## Creating a WLAN

A WLAN configuration associates an SSID with a WLC interface/VLAN and a security policy.

A basic configuration includes:

```text
WLAN profile / ID
        |
       SSID
        |
Dynamic interface -> VLAN
        |
Security settings
        |
Enable WLAN
```

Steps in the GUI:

1. **WLANs** → Create New: type WLAN, profile name (usually = SSID), SSID, and a unique **ID**.
2. **General** tab: tick **Status: Enabled** (easy to forget) and set **Interface** to the dynamic interface, not management.
3. **Security** → Layer 2: **WPA+WPA2**, tick **WPA2 Policy** with **AES**, and under Authentication Key Management enable **PSK** and enter the key. 802.1X isn't needed for PSK.
4. Optional: **Advanced** tab, e.g. maximum allowed clients.

A client joins by choosing the SSID, **WPA2-PSK** and the passphrase.

A WPA2-Personal WLAN uses a **PSK (Pre-Shared Key)**. The PSK can be entered as **ASCII** or **hexadecimal**; an ASCII PSK must contain at least **8 characters**.

---

## Layer 2 and Layer 3 WLAN Security

Examples of WLC **Layer 2 security** mechanisms include:

- WPA/WPA2
- 802.1X
- static WEP
- static WEP with 802.1X
- **CKIP (Cisco Key Integrity Protocol)**
- EAP passthrough

Examples of **Layer 3 security** mechanisms include:

- Web Authentication
- Web Passthrough
- Conditional Web Redirect
- Splash Page Web Redirect

---

## WLAN QoS Profiles

| WLC QoS profile | Traffic type |
| --- | --- |
| **Platinum** | Voice |
| **Gold** | Video |
| **Silver** | Best effort — default |
| **Bronze** | Background |

---

## CPU ACLs

A **CPU ACL** restricts traffic destined to the WLC itself. It can be used to limit which devices or networks are allowed to send management and control-plane traffic to the controller.
