# Day 09 — Switch Interfaces

## 1. Overview

Switch interfaces can negotiate speed and duplex automatically or use manual settings. This lesson explains their default state, collision behavior, and commands for configuring ports and diagnosing interface errors.

## 2. Core Concepts

### Default Interface State

| Device / condition | State shown by `show ip interface brief` |
| --- | --- |
| Router interface with default `shutdown` | `administratively down/down` |
| Connected switch interface | Normally `up/up` |
| Unconnected switch interface | `down/down` |

Switch interfaces are enabled by default. Their Layer 2 switchports do not need individual IP addresses for the switching operation covered here.

Unused switch ports should be disabled to prevent unauthorized connections.

### Speed and Duplex

**Speed:** "Speed refers to the data rate in bits per second, such as 10, 100, or 1000 megabits per second."

**Half duplex:** "Half duplex means that the device cannot send and receive data at the same time."

If a half-duplex device is receiving a frame, it must wait before sending.

**Full duplex:** "Full duplex means that the device CAN send and receive data at the same time."

Devices attached to a hub must use half duplex; devices attached to a switch can use full duplex.

### Hubs and Collision Domains

A **hub** is a Layer 1 repeater: it repeats received signals through its other ports rather than learning MAC addresses. Simultaneous transmissions can collide.

**Collision domain:** "All devices connected to a hub are part of what’s called a collision domain. The frames they send could collide with frames any of the other devices connected to the hub send."

A switch operates at Layer 2, forwards using MAC addresses, and separates the connected links into collision domains. The three-host example changes from one shared hub collision domain to three switch collision domains.

### CSMA/CD

**CSMA/CD** means **carrier sense multiple access with collision detection**.

**CSMA/CD purpose:** "It describes how devices avoid collisions in a half-duplex situation, and how they react if collisions do occur."

1. Listen until other devices are not transmitting.
2. Send the frame.
3. If a collision occurs, send a **jamming signal** to notify other devices.
4. Wait a random period before trying again.
5. Listen again before retransmitting.

Full-duplex switched links permit simultaneous sending and receiving. Collisions in the switched-network example indicate a problem, such as a duplex mismatch.

### Speed and Duplex Autonegotiation

Multispeed interfaces use `speed auto` and `duplex auto` by default. Neighbors advertise capabilities and select the best speed and duplex supported by both.

The lesson's switch negotiates `10 Mbps`, `100 Mbps`, or `1000 Mbps` to match each connected PC, with full duplex.

When the neighbor does **not** negotiate, the lesson gives these fallback rules:

| Setting | Local interface behavior |
| --- | --- |
| Speed | Try to sense the neighbor's speed |
| Speed, if sensing fails | Use the slowest supported speed |
| Duplex at `10/100 Mbps` | Use half duplex |
| Duplex at `1000 Mbps` or higher | Use full duplex |

For example, a neighbor fixed at `100 Mbps/full` can lead the auto side to use `100 Mbps/half`. This **duplex mismatch** causes collisions and poor performance because the full-duplex side can transmit while the half-duplex side is receiving.

### Reading Switch Interface Status

`show interfaces status` displays:

| Column | Meaning |
| --- | --- |
| Port | Interface identifier |
| Name | Configured description |
| Status | `connected`, `notconnect`, or `disabled` in the examples |
| VLAN | Default `1`, or `trunk` for the switch-to-switch link shown |
| Duplex | Negotiated or configured duplex |
| Speed | Negotiated or configured speed |
| Type | Interface media, such as `10/100BASE-TX` |

**Negotiated:** `a-full`, `a-100`. **Manually configured:** `full`, `100`.

**Transcript correction:** the narration briefly calls the speed value "a-full." Its later comparison establishes `a-100` as the negotiated speed and `a-full` as the negotiated duplex.

After `shutdown`, this command shows `disabled`; `show ip interface brief` shows `administratively down`.

### Interface Counters and Errors

`show interfaces` displays packet and byte counts plus error counters. Ordinary packets, bytes, and broadcasts are not themselves errors.

**Runts:** "These are frames that are smaller than the minimum Ethernet frame size of 64 bytes."

| Counter | Meaning in the lesson |
| --- | --- |
| `giants` | Received frames exceeding the `1518-byte` Ethernet maximum discussed |
| `CRC` | Frames failing the CRC check in the FCS |
| `frame` | Frames with an incorrect or illegal format |
| `input errors` | Total of several receive-error counters, including those above |
| `output errors` | Frames the interface tried but failed to send |

These counters are available on router interfaces as well as switches.

## 4. Cisco IOS Commands

### Inspect Interfaces

```text
SW1# show ip interface brief
SW1# show interfaces status
SW1# show interfaces f0/1
```

Use the first for Layer 1/2 state, the second for switchport settings, and the third for detailed statistics and errors.

### Configure Speed and Duplex

```text
SW1# configure terminal
SW1(config)# interface f0/1
SW1(config-if)# speed 100
SW1(config-if)# duplex full
SW1(config-if)# description Connected to R1
```

The demonstrated FastEthernet port offers `10`, `100`, or `auto` for speed and `half`, `full`, or `auto` for duplex. To use automatic negotiation:

```text
SW1(config-if)# speed auto
SW1(config-if)# duplex auto
```

### Configure Multiple Ports

```text
SW1(config)# interface range f0/5 - 12
SW1(config-if-range)# description Unused
SW1(config-if-range)# shutdown
```

`interface range` applies commands to several ports at once. Nonconsecutive ranges are also supported:

```text
SW1(config)# interface range f0/5 - 6, f0/9 - 12
SW1(config-if-range)# no shutdown
```

This enables the selected ports while leaving `F0/7` and `F0/8` shut down in the demonstration.
