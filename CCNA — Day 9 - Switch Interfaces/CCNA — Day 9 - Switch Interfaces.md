# CCNA — Day 9: Switch Interfaces

## Interface Status

Cisco router and switch interfaces have different default administrative states.

| Device | Connected interface | Unconnected interface |
| --- | --- | --- |
| **Router** | `administratively down/down` by default | `administratively down/down` by default |
| **Switch** | normally `up/up` | normally `down/down` |

**Administratively down** means the port is disabled in configuration. **Down** on an enabled port means there’s no physical link.

| Command | What to check |
| --- | --- |
| `show ip interface brief` | IP address, physical status and line protocol |
| `show interfaces status` | Switch port status, speed and duplex |

## Configure speed and duplex

Multispeed Ethernet ports normally use `speed auto` and `duplex auto`.

Set four Fast Ethernet ports to 100 Mbps full duplex. Use manual settings only when the other end is configured to match.

```text
SW1# configure terminal
SW1(config)# interface range f0/1 - 4
SW1(config-if-range)# speed 100
SW1(config-if-range)# duplex full
SW1(config-if-range)# end
SW1# show interfaces status
```

For a single port, use `interface f0/1` instead of `interface range`.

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
4. Each sender waits a random time so they’re less likely to collide again.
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

### A link can be up and still be slow

| End | Setting | Actual link |
| --- | --- | --- |
| SW1 | Manually fixed | 100 Mbps, full duplex |
| SW2 | Auto | Detects 100 Mbps, falls back to half duplex |

SW2 expects only one side to transmit at a time. SW1 can transmit while receiving. This **duplex mismatch** can cause collisions and poor performance. Check `show interfaces status` on **both** switches. Use auto on both ends or match both settings manually.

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

> **Memory aid:** **Runts and giants** describe size. **CRC** checks integrity. Input errors is an umbrella counter, so don’t add it to the individual errors.
