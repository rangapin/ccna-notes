# Wireless Configuration

This lesson uses an AireOS WLC with centrally switched WLANs. APs tunnel client traffic to the controller; the WLC maps it to the correct wired VLAN.

## 1. WLC ports and interfaces

A **port** is a physical connection; an **interface** is a logical function.

| Physical port | Purpose |
| --- | --- |
| Service | Out-of-band management; switch access port |
| Distribution system | Standard data traffic; trunk, supports LAG |
| Console | Local CLI |
| Redundancy | Connection to standby WLC for high availability |

| Logical interface | Purpose |
| --- | --- |
| Management | In-band WLC management and CAPWAP communication |
| Redundancy management | Manage standby controller |
| Virtual | Client mobility, DHCP proxy and web authentication functions |
| Service-port | Out-of-band management |
| Dynamic | Maps a WLAN to a wired VLAN |

## 2. Prepare the wired network

| VLAN | Network | Gateway | WLC interface |
| --- | --- | --- | --- |
| 10 Management | 192.168.1.0/24 | 192.168.1.1 | 192.168.1.100 |
| 100 Internal | 10.0.0.0/24 | 10.0.0.1 | 10.0.0.100 |
| 200 Guest | 10.1.0.0/24 | 10.1.0.1 | 10.1.0.100 |

These are lecture addresses; the Packet Tracer lab instead uses 172.16.1.0/24 for management. Follow the actual topology.

| SW1 ports | Device | Configuration |
| --- | --- | --- |
| F0/6–8 | Admin PC and APs | Access VLAN 10 |
| F0/1–2 | WLC | Static LAG, trunk |

AireOS in this demonstration uses static link aggregation, not PAgP or LACP.

```
SW1(config)# interface range f0/6 - 8
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# spanning-tree portfast
SW1(config-if-range)# exit
SW1(config)# interface range f0/1 - 2
SW1(config-if-range)# channel-group 1 mode on
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk allowed vlan 10,100,200
```

Create all three VLANs and their SVIs beforehand. Enable `ip routing` on the multilayer switch and configure corresponding DHCP pools. Exclude infrastructure addresses.

APs discover the WLC via broadcast on the same subnet. DHCP option 43 can also provide the WLC IP address:

```
SW1(config)# ip dhcp pool MANAGEMENT
SW1(dhcp-config)# option 43 ip 192.168.1.100
SW1(dhcp-config)# exit
SW1(config)# ntp master
```

## 3. Initial WLC setup

The console wizard configures management access.

| Setting | Lecture example |
| --- | --- |
| Management IP/mask | 192.168.1.100/24 |
| Gateway and DHCP server | 192.168.1.1 |
| Management VLAN ID | 10 (0 means untagged) |
| Virtual interface | 172.16.1.1 |
| Multicast address | 239.239.239.239 |
| Initial SSID | Internal |
| NTP server | 192.168.1.1 |

Enable LAG in the wizard and select a country compatible with the AP regulatory domain. Save/reboot, then access the management IP in a browser.

## 4. Create WLANs in the GUI

**Controller → Interfaces → New:** create a dynamic interface for VLAN 100 and another for VLAN 200. Enter VLAN ID, IP/mask, gateway and DHCP server for each.

**WLANs → Create New:**

1. Enter profile name, WLAN ID and SSID.
2. Enable the WLAN.
3. Select its dynamic interface.
4. Configure security and apply changes.

| WLAN ID | SSID | Dynamic interface / VLAN |
| --- | --- | --- |
| 1 | Internal | Internal / 100 |
| 2 | Guest | Guest / 200 |

The profile name identifies the configuration; the SSID is the client-visible network name. WLAN ID does not have to equal VLAN ID.

### WPA2-Personal (PSK)

Under the WLAN's **Security → Layer 2** tab:

- Select WPA+WPA2, enable WPA2 with AES.
- Under Authentication Key Management, deselect 802.1X and select PSK.
- Enter an ASCII passphrase (8–63 characters) or 64 hexadecimal digits.
- Apply changes.

PSK does not require RADIUS. Create separate WLANs and map each to its own dynamic interface.

### Security menus

| Menu | Options to recognize |
| --- | --- |
| Layer 2 | WPA+WPA2, 802.1X, Static WEP, Static WEP + 802.1X, CKIP, None + EAP passthrough |
| Layer 3 | Web Authentication, Web Passthrough, Conditional Web Redirect, Splash Page Web Redirect |

Web authentication asks for credentials after association and IP assignment. Web passthrough asks the user to accept a statement; conditional and splash redirects additionally use 802.1X.

## 5. Additional WLAN settings

| QoS profile | Traffic |
| --- | --- |
| Platinum | Voice |
| Gold | Video |
| Silver (default) | Best effort |
| Bronze | Background |

Under **Wireless → AP name**, select Local, FlexConnect, Monitor or other AP modes. WLAN Advanced settings include FlexConnect options and maximum clients (0 = unlimited).

## 6. Management access and verification

Restrict management services under **Management**: enable secure access (SSH/HTTPS), disable unnecessary services and leave management via wireless off unless required.

A **CPU ACL** limits traffic addressed to the WLC itself, such as SSH, HTTPS and SNMP. It is not a filter for regular forwarded client traffic.

1. Security → Access Control Lists: create ACL and rules.
2. Security → CPU Access Control Lists: enable and select the ACL.

| Symptom | Check |
| --- | --- |
| AP not listed | Management network, discovery, regulatory domain |
| SSID missing | WLAN enabled state |
| Client cannot authenticate | Layer 2 security/key settings |
| Client has no IP | Dynamic interface, trunk allowed VLANs, DHCP |
| Client gets wrong subnet | WLAN-to-interface mapping |

In **Monitor → Clients**, confirm SSID, associated AP and IP. A Guest client should receive 10.1.0.x. Separating WLANs into VLANs does not by itself prevent inter-VLAN routing; guest isolation requires policy.
