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

With VLANs 10 and 20 already created, connect the phone and PC to one access port.

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# switchport voice vlan 20
```

SW1 places untagged PC frames in VLAN 10. The phone tags voice frames for VLAN 20. Separating the VLANs alone doesn’t give voice priority.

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

**Standards clarification:** the table uses maximum power at the switch (PSE), not the lower power available at the device (PD).

| Type | Name | IEEE standard | Maximum at PSE | Pairs at maximum |
| --- | --- | --- | ---: | ---: |
| Cisco pre-standard | Cisco ILP | — | **7 W** | 2 |
| Type 1 | PoE | **802.3af** | **15.4 W** | 2 |
| Type 2 | PoE+ | **802.3at** | **30 W** | 2 |
| Type 3 | UPoE | **802.3bt** | **60 W** | 4 |
| Type 4 | UPoE+ | **802.3bt** | **90 W** | 4 |

> **Memory aid:** At the switch, Types 1–4 go **15.4 → 30 → 60 → 90 W**. Remember **af, at, bt, bt**. The last two use four pairs at maximum power.

**Cisco ILP** stands for **Cisco Inline Power**.

The original notes listed 15 W for Type 1 and 100 W for Type 4.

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

A phone call and a file download share a 10 Mbps WAN link. A file can wait in a queue. Voice packets that arrive too late for playback are useless even if they arrive intact. QoS controls how the link is shared.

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

> **Memory aid:** Voice targets follow **150–30–1** — one-way delay in ms, jitter in ms, loss in percent.

## Queuing and Tail Drop

When a device receives packets faster than it can forward them through an interface, packets wait in that interface's queue.

In a **FIFO (First In First Out)** queue, a voice packet arriving behind a burst of file traffic must wait its turn. If the queue is already full, the new packet is dropped (**tail drop**).

**Delay vs jitter:** three packets that each take 80 ms have steady delay. Delays of 40, 80 and 120 ms give the same average but much more jitter.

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
