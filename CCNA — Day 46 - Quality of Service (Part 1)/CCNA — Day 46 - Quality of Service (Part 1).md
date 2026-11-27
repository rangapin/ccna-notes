# CCNA — Day 46: Quality of Service (Part 1)

## IP Phones and Voice VLANs

**VoIP** stands for **Voice over IP**. VoIP carries voice traffic over an IP network rather than using a separate traditional telephone network.

Traditional telephone terms include:

- **PSTN** — Public Switched Telephone Network
- **POTS** — Plain Old Telephone Service

An IP phone can provide a pass-through Ethernet connection for a PC. A switchport can therefore carry normal PC data and phone traffic on the same physical link while separating them into different VLANs.

Configure a voice VLAN:

```text
SW1(config-if)# switchport voice vlan VLAN-ID
```

Example: a phone port with data VLAN 10 and voice VLAN 20:

```text
SW1(config)# interface range g1/0/2 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport access vlan 10
SW1(config-if-range)# switchport voice vlan 20
```

The port is still an **access** port, not a trunk. The switch tells the phone which voice VLAN to use, through CDP.

The PC's data traffic remains **untagged** on the access VLAN. Traffic from the IP phone is **802.1Q tagged** in the voice VLAN. This applies in both directions: the switch also sends frames to the phone tagged and frames to the PC untagged.

In a captured frame, the tag shows **TPID 0x8100** (802.1Q), and the VLAN ID is in the TCI field (e.g. `0x0014` = VLAN 20).

```text
PC ----- IP Phone ----- Switch
          |                |
          | voice traffic  | tagged in voice VLAN
          | PC traffic     | untagged access traffic
```

---

## Power over Ethernet

**PoE** stands for **Power over Ethernet**. It allows an Ethernet cable to carry both network data and electrical power.

The device supplying power is the **PSE (Power Sourcing Equipment)**. The device receiving power is the **PD (Powered Device)**.

```text
Switch (PSE) ===== Ethernet cable ===== IP Phone (PD)
                     data + power
```

Electronic devices use **DC power**. PoE allows devices such as IP phones, wireless access points, and cameras to receive that DC power through their Ethernet connection.

---

## PoE Standards

| Type | Name | IEEE standard | Maximum power | Powered pairs |
| --- | --- | --- | ---: | ---: |
| Cisco pre-standard | Cisco ILP | — | **7 W** | 2 |
| Type 1 | PoE | **802.3af** | **15 W** | 2 |
| Type 2 | PoE+ | **802.3at** | **30 W** | 2 |
| Type 3 | UPoE | **802.3bt** | **60 W** | 4 |
| Type 4 | UPoE+ | **802.3bt** | **100 W** | 4 |

<br>
**Cisco ILP** stands for **Cisco Inline Power**.

---

## PoE Power Policing

Power policing can prevent a powered device from drawing more power than allowed.

Disable the interface and generate a Syslog message if excessive power is drawn:

```text
SW1(config-if)# power inline police
```

The explicit equivalent action is:

```text
SW1(config-if)# power inline police action errdisable
```

Restart the interface and generate a Syslog message instead:

```text
SW1(config-if)# power inline police action log
```

---

## Quality of Service

**QoS (Quality of Service)** is a set of tools used by network devices to apply different treatment to different packets.

Older networks often carried voice and data on separate infrastructures. Modern **converged networks** carry voice, video, and ordinary data over the same IP network, so the traffic types compete for the same bandwidth.

QoS helps manage four important characteristics:

| Characteristic | Meaning |
| --- | --- |
| **Bandwidth** | Overall capacity of a link, measured in bits per second |
| **Delay** | Time traffic takes to travel from source to destination |
| **Jitter** | Variation in one-way delay between packets from the same application |
| **Loss** | Percentage of packets that do not reach the destination |

For acceptable interactive audio quality, the recommended values introduced here are:

| Metric | Recommended maximum |
| --- | ---: |
| One-way delay | **150 ms** |
| Jitter | **30 ms** |
| Loss | **1%** |

---

## Queuing and Tail Drop

When a device receives packets faster than it can forward them through an interface, packets wait in that interface's queue.

By default, queued packets are forwarded **FIFO (First In First Out)**.

```text
Packets arrive -> [ 1 ][ 2 ][ 3 ][ 4 ] -> transmit
                  first                 last
```

<br>
If the queue is full, newly arriving packets are dropped. This is called **tail drop**.

Tail drop can lead to **TCP global synchronization**. Multiple TCP flows detect loss at about the same time, all reduce their sending rates, then gradually increase again. The repeated synchronized rate changes can cause alternating congestion and underutilization.

---

## RED and WRED

**RED (Random Early Detection)** begins randomly dropping selected TCP packets before the queue is completely full. The affected flows slow down before global tail drop occurs.

**WRED (Weighted Random Early Detection)** improves on RED by allowing different drop behavior for different traffic classes.
