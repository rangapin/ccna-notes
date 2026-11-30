# CCNA — Day 9: Switch Interfaces

## Interface Status

Cisco router and switch interfaces have different default administrative states.

| Device | Connected interface | Unconnected interface |
| --- | --- | --- |
| **Router** | `administratively down/down` by default | `administratively down/down` by default |
| **Switch** | normally `up/up` | normally `down/down` |

<br>
Router interfaces have `shutdown` applied by default. Switch interfaces do not.

Useful commands include:

```text
show ip interface brief
show interfaces status
```

---

## Configuring Speed and Duplex

Ethernet interfaces that support multiple speeds normally use:

```text
speed auto
duplex auto
```

Configure values manually from interface configuration mode:

```text
SW1(config-if)# speed 100
SW1(config-if)# duplex full
```

Use `interface range` to configure multiple interfaces at once.

```text
SW1(config)# interface range g0/1 - 4
```

---

## Full and Half Duplex

**Full duplex** allows an interface to send and receive data at the same time.

**Half duplex** allows only one direction at a time. A device must wait before transmitting if another device is already sending.

Ethernet hubs require attached devices to use **half duplex**. Devices attached to switches can use **full duplex**.

---

## Ethernet Hubs and Collision Domains

An Ethernet **hub** operates at **Layer 1**. All devices connected to a hub share the same **collision domain**.

```text
PC1 ----\
         Hub ---- PC3
PC2 ----/

One shared collision domain
```

<br>
A switch separates collision domains; each switch interface is its own collision domain.

---

## CSMA/CD

**CSMA/CD** stands for **Carrier Sense Multiple Access with Collision Detection**.

It is used on half-duplex Ethernet to detect and recover from collisions.

1. A device listens before transmitting.
2. If the medium is free, it sends the frame.
3. If a collision occurs, a **jamming signal** informs the other devices.
4. Each device waits a random period of time.
5. The devices attempt to transmit again.

Full-duplex switched Ethernet does not need CSMA/CD because collisions do not occur under normal operation.

---

## Speed and Duplex Autonegotiation

With autonegotiation, neighboring interfaces advertise their capabilities and choose the best speed and duplex setting supported by both sides.

If autonegotiation is disabled on the neighboring device:

### Speed

The switch attempts to sense the neighbor's speed. If it cannot determine the speed, it uses its **slowest supported speed**.

Example: a 10/100/1000 interface falls back to **10 Mbps** if speed detection fails.

### Duplex

If duplex cannot be negotiated:

- at **10 or 100 Mbps** → use **half duplex**
- at **1000 Mbps or higher** → use **full duplex**

A **duplex mismatch** occurs when one side operates in full duplex and the other in half duplex. This causes collisions and poor performance.

---

## Interface Error Counters

The `show interfaces` command includes useful error counters.

| Counter | Meaning |
| --- | --- |
| **runts** | Frames smaller than the minimum **64-byte** frame size |
| **giants** | Frames larger than the maximum **1518-byte** frame size |
| **CRC** | Frames that failed the CRC check in the Ethernet FCS |
| **frame** | Frames with an incorrect or illegal format |
| **input errors** | Total of various receive-side errors |
| **output errors** | Frames the switch attempted to send but failed due to an error |
