# CDP and LLDP

Layer 2 discovery protocols share information about directly connected devices, such as hostname, device type and local/remote interface IDs. They work even without IP addressing.

## 1. Compare discovery protocols

| Feature | CDP | LLDP |
| --- | --- | --- |
| Full name | Cisco Discovery Protocol | Link Layer Discovery Protocol |
| Standard | Cisco proprietary | IEEE 802.1AB |
| Default destination MAC | 0100.0CCC.CCCC | 0180.C200.000E |
| Advertisement timer | 60 s | 30 s |
| Holdtime | 180 s | 120 s |
| Default on course Cisco devices | Enabled | Usually disabled |
| VTP information | Can advertise | Cannot advertise |

CDPv2 is the default version. LLDP also has a reinitialization delay of 2 seconds when enabled.

Both protocols can run on a device simultaneously. Information is contained in TLVs (Type-Length-Value fields).

## 2. Configure CDP

| Scope | Enable | Disable |
| --- | --- | --- |
| Global configuration | `cdp run` | `no cdp run` |
| Interface configuration | `cdp enable` | `no cdp enable` |

```
SW1(config)# cdp run
SW1(config)# cdp timer 60
SW1(config)# cdp holdtime 180
SW1(config)# cdp advertise-v2
SW1(config)# interface f0/1
SW1(config-if)# no cdp enable
```

Disable it on ports where discovery information should not be exposed (e.g. untrusted host-facing ports). Global disable overrides interface settings.

## 3. Read the neighbor table

```
SW1# show cdp neighbors
Device ID    Local Intrfce    Holdtme    Capability    Platform    Port ID
R1           Gig 0/1          153        R             ISR         Gig 0/0
```

- **Device ID:** neighbor hostname, R1.
- **Local Interface:** SW1 G0/1.
- **Port ID:** R1 G0/0.
- **Holdtime:** remaining time before neighbor entry expires.

Capability letters include R (router), S (switch), H (host) and I (IGMP).

| Command | Information |
| --- | --- |
| `show cdp` | Global timers/version |
| `show cdp interface` | Enabled interfaces |
| `show cdp traffic` | Sent/received CDP frames |
| `show cdp neighbors` | Connected devices and interfaces |
| `show cdp neighbors detail` | IP addresses, IOS/software version, capabilities and other details |
| `show cdp entry R1` | Specific neighbor |

## 4. Configure LLDP

LLDP controls transmitting (TX) and receiving (RX) separately.

```
SW1(config)# lldp run
SW1(config)# lldp timer 30
SW1(config)# lldp holdtime 120
SW1(config)# lldp reinit 2
SW1(config)# interface g0/1
SW1(config-if)# lldp transmit
SW1(config-if)# lldp receive
```

Configure compatible TX/RX on the neighbor. The lab starts with LLDP transmission/reception disabled on the interfaces, so enabling LLDP globally alone is insufficient.

To disable selectively: `no lldp transmit`, `no lldp receive`. Globally: `no lldp run`.

| Command | Information |
| --- | --- |
| `show lldp` | Global status and timers |
| `show lldp interface` | Interface TX/RX status |
| `show lldp traffic` | Advertisement counters |
| `show lldp neighbors` | Neighbor and local/remote ports |
| `show lldp neighbors detail` | Detailed neighbor information |
| `show lldp entry R1` | Specific neighbor |

To map an undocumented topology, start on one device, identify the neighboring switch/router and both interface IDs, then repeat from that neighbor. Discovery may reveal only adjacent network devices, not every host.
