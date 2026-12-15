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

The AireOS WLC in this example uses **static LAG** rather than PAgP or LACP. Controller capabilities vary by platform.

Example switch-side EtherChannel configuration:

```text
interface range g0/1 - 2
 channel-group 1 mode on

interface port-channel 1
 switchport mode trunk
```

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

---

## AP Discovery

An AP must discover the IP address of a WLC before forming its CAPWAP tunnel.

**DHCP option 43** can provide the WLC's IP address to APs during DHCP configuration.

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

After the management interface is configured, the WLC GUI can be accessed over the network using **HTTP or HTTPS**.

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

---

## Creating a WLAN

A WLAN configuration associates an SSID with a WLC interface/VLAN and a security policy.

### Trace a guest connection

1. Create a WLAN profile, choose an unused WLAN ID and set the visible SSID to `Guest`.
2. Select the **Guest dynamic interface** mapped to **VLAN 200**. The WLAN ID and VLAN ID are separate settings.
3. Under the WLAN security settings, select Layer 2 WPA2 with AES and PSK authentication for a WPA2-Personal lab. Enter the shared password, enable the WLAN and apply the changes.
4. Connect a client. Expect a lease in **10.1.0.0/24**.

A lease in `10.0.0.0/24` points to the Internal network. Check the WLAN mapping first. If association succeeds but there’s no lease, check that VLAN 200 crosses the WLC trunk and has a working DHCP path.

A WPA2-Personal WLAN uses a **PSK (Pre-Shared Key)**. The PSK can be entered as **ASCII** or **hexadecimal**; an ASCII PSK must contain at least **8 characters**.

---

## Layer 2 and Layer 3 WLAN Security

**Layer 2 security** protects wireless access, for example WPA2 and 802.1X.

**Layer 3 security** can include web authentication, such as a guest captive portal.

---

## WLAN QoS Profiles

| WLC QoS profile | Traffic type |
| --- | --- |
| **Platinum** | Voice |
| **Gold** | Video |
| **Silver** | Best effort — default |
| **Bronze** | Background |

> **Memory aid:** Read the medals from the top. **Platinum speaks, Gold streams video, Silver is standard, Bronze is background.**

---

## CPU ACLs

A **CPU ACL** restricts traffic destined to the WLC itself. It can be used to limit which devices or networks are allowed to send management and control-plane traffic to the controller.
