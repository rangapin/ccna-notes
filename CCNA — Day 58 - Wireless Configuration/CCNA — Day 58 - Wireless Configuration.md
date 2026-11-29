# Day 58 — Wireless Configuration

## APs, Controller and VLANs

In a **split-MAC** deployment, lightweight APs handle radio functions and join a **wireless LAN controller (WLC)** using CAPWAP. In a centrally switched WLAN, the AP tunnels client traffic to the WLC, which places it in the configured client VLAN. With **FlexConnect local switching**, selected client VLANs are carried locally at the AP's site.

Give each AP a reachable management IP. A controller on the same subnet can answer local broadcast discovery. A remote controller can be discovered through DHCP **Option 43**, DNS or a configured controller address. Option 43 encoding depends on the AP and DHCP implementation.

## Controller Ports and Interfaces

| Physical port | Purpose |
| --- | --- |
| Distribution system | Main data connection, typically an 802.1Q trunk |
| Service | Out-of-band management on supported hardware |
| Console | Local CLI |
| Redundancy | Controller high-availability link |

| Logical interface on classic AireOS | Purpose |
| --- | --- |
| Management | Controller management and AP control connectivity |
| Dynamic | Maps a WLAN to a client VLAN |
| Virtual | Supports functions such as web authentication and DHCP handling |
| Service-port / redundancy management | Out-of-band or standby management, where supported |

Classic AireOS controller LAG uses static bundling when supported. Configure the matching switch bundle with `channel-group GROUP_NUMBER mode on` and trunk the required VLANs on the port-channel. Modern controller platforms can use a different workflow.

## Create a Centrally Switched WLAN

1. Configure the WLC management address, gateway and management VLAN. Check that the AP has joined under **Monitor → Statistics → AP Join**.
2. In **Controller → Interfaces**, create the client dynamic interface. Set the VLAN ID, interface address, gateway and DHCP server as required.
3. In **WLANs → Create New**, enter a profile name, SSID and unique WLAN ID. In **General**, map the WLAN to its dynamic interface and enable it.
4. In **Security → Layer 2**, select the lab's security policy. For a legacy WPA2-Personal example, select WPA2, AES and PSK. Enterprise access uses 802.1X/RADIUS. Layer 3 web authentication is typically used for guest access.
5. Join a test client and verify authentication, client VLAN, DHCP lease and reachability.

Classic WLC QoS profiles are **Platinum** for voice, **Gold** for video, **Silver** for best effort and **Bronze** for background. A **CPU ACL** filters traffic destined for the controller itself. Account for required management and AP control traffic before applying it.
