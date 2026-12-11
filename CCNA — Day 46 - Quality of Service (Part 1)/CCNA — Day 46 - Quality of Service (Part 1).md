# CCNA — Day 46: Quality of Service (Part 1)

## IP Phones and Voice VLANs

**VoIP** stands for **Voice over IP**.

VoIP carries voice traffic over an IP network rather than using a separate traditional telephone network.

Traditional telephone terms include:

- **PSTN** — Public Switched Telephone Network
- **POTS** — Plain Old Telephone Service

A PC can connect to the switch through the IP phone’s Ethernet pass-through port.

```text
PC ───── IP phone ───── Switch
                   ↑
           One physical link
```

| Traffic on the phone-to-switch link | VLAN | Frame format |
| --- | --- | --- |
| PC data | Access VLAN | Untagged |
| Phone voice | Voice VLAN | 802.1Q tagged |

Configure the voice VLAN on the switchport:

```text
SW1(config-if)# switchport voice vlan VLAN-NUMBER
```

## Power over Ethernet

**PoE** stands for **Power over Ethernet**.

It allows an Ethernet cable to carry both network data and electrical power.

The device supplying power is the **PSE (Power Sourcing Equipment)**.

The device receiving power is the **PD (Powered Device)**.

```text
Switch (PSE) ===== Ethernet cable ===== IP Phone (PD)
                     data + power
```

Electronic devices use **DC power**.

PoE allows devices such as IP phones, wireless access points, and cameras to receive that DC power through their Ethernet connection.

## PoE Standards

The following power figures are the lesson’s comparison values.

| Type | Name | IEEE standard | Maximum power | Powered pairs |
| --- | --- | --- | ---: | ---: |
| Cisco pre-standard | Cisco ILP | — | **7 W** | 2 |
| Type 1 | PoE | **802.3af** | **15 W** | 2 |
| Type 2 | PoE+ | **802.3at** | **30 W** | 2 |
| Type 3 | UPoE | **802.3bt** | **60 W** | 4 |
| Type 4 | UPoE+ | **802.3bt** | **100 W** | 4 |

**Cisco ILP** stands for **Cisco Inline Power**.

**Standards clarification:** for IEEE power budgets, distinguish power supplied by the switch from power received by the device.

Type 1 supplies up to 15.4 W and Type 4 up to 90 W at the source, rather than the lesson table’s 15 W and 100 W.

## PoE Power Policing

Power policing can prevent a powered device from drawing more power than allowed.

Both actions generate a Syslog message when the powered device draws too much power.

| Interface command | Action in the lesson example |
| --- | --- |
| `power inline police` | Disable the interface |
| `power inline police action errdisable` | Explicitly select the same default action |
| `power inline police action log` | Restart the interface and log the event |

## Quality of Service

**QoS (Quality of Service)** is a set of tools used by network devices to apply different treatment to different packets.

Older networks often carried voice and data on separate infrastructures.

Modern **converged networks** carry voice, video, and ordinary data over the same IP network, so the traffic types compete for the same bandwidth.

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

## Queuing and Tail Drop

When a device receives packets faster than it can forward them through an interface, packets wait in that interface's queue.

By default, queued packets are forwarded **FIFO (First In First Out)**.

If the queue is full, the next arriving packet is dropped.

This is called **tail drop**.

### TCP global synchronisation

```text
Several TCP flows lose packets together
                  ↓
They reduce their sending rates together
                  ↓
The link becomes underused
                  ↓
Rates rise together and congestion returns
```

## RED vs WRED

| Method | When does it drop packets? |
| --- | --- |
| **Tail drop** | When the queue is full |
| **RED** (Random Early Detection) | Randomly selects packets before the queue fills |
| **WRED** (Weighted Random Early Detection) | Applies different early-drop behaviour to different traffic classes |

Early drops encourage individual TCP flows to slow down before the entire queue fills.
