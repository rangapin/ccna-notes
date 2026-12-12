# CCNA — Day 9: Switch Interfaces

## Interface Status

Cisco router and switch interfaces have different default administrative states.

| Device | Connected interface | Unconnected interface |
| --- | --- | --- |
| **Router** | `administratively down/down` by default | `administratively down/down` by default |
| **Switch** | normally `up/up` | normally `down/down` |

Router interfaces normally start with `shutdown` applied.

Switch access interfaces are normally enabled.

| Command | What to check |
| --- | --- |
| `show ip interface brief` | IP address, physical status and line protocol |
| `show interfaces status` | Switch port status, speed and duplex |

## Configure speed and duplex

Multispeed Ethernet ports normally use `speed auto` and `duplex auto`.

To manually set one port to 100 Mbps, full duplex:

```text
SW1(config-if)# speed 100
SW1(config-if)# duplex full
```

To select multiple ports before applying the same settings, use `interface range`.

```text
SW1(config)# interface range g0/1 - 4
```

## Duplex and collision domains

| | Half duplex | Full duplex |
| --- | --- | --- |
| Transmission | One direction at a time | Both directions at once |
| Typical connection | Shared Ethernet hub | Switched Ethernet link |
| Collisions | Possible | Not expected |

A **Layer 1 hub** puts all attached devices in one collision domain.

```text
PC1 ──┐
      Hub ── PC3
PC2 ──┘
```

A switch separates collision domains at each port.

## CSMA/CD

**CSMA/CD** stands for **Carrier Sense Multiple Access with Collision Detection**.

It is used on half-duplex Ethernet to detect and recover from collisions.

1. A device listens before transmitting.
2. If the medium is free, it sends the frame.
3. If a collision occurs, a **jamming signal** informs the other devices.
4. Each device waits a random period of time.
5. The devices attempt to transmit again.

Full-duplex switched Ethernet does not need CSMA/CD because collisions do not occur under normal operation.

## Speed and Duplex Autonegotiation

With autonegotiation, neighboring interfaces advertise their capabilities and choose the best speed and duplex setting supported by both sides.

### When the neighbour doesn’t negotiate

| Setting | Fallback in the lesson examples |
| --- | --- |
| Speed | Sense the neighbour’s speed; if detection fails, use the lowest supported speed |
| Duplex at 10 or 100 Mbps | Half duplex |
| Duplex at 1000 Mbps or higher | Full duplex |

A 10/100/1000 port’s lowest speed is **10 Mbps**.

**Duplex mismatch:** one side is manually set to 100 Mbps full duplex, while the other detects 100 Mbps but falls back to half duplex.

The speeds match, but the duplex settings don’t.

This can cause collisions and poor performance.

## Interface Error Counters

The `show interfaces` command includes useful error counters.

| Counter | Meaning |
| --- | --- |
| **runts** | Frames smaller than the minimum **64-byte** frame size |
| **giants** | Frames larger than the **1518-byte** maximum for a standard untagged frame |
| **CRC** | Frames that failed the CRC check in the Ethernet FCS |
| **frame** | Frames with an incorrect or illegal format |
| **input errors** | Total of various receive-side errors |
| **output errors** | Frames the switch attempted to send but failed due to an error |

## Quick self-check

A 100 Mbps link is up but slow. One end is fixed at full duplex and the other uses auto. What would you check?

<details>
<summary>Show answer</summary>

Run `show interfaces` on both ends. The auto side may detect 100 Mbps but fall back to half duplex. The link can stay up despite the mismatch.

</details>
