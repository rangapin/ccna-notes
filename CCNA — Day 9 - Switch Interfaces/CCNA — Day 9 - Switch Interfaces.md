# Switch Interfaces

Switch interfaces must use compatible speed and duplex settings to operate correctly. Incorrect settings can cause poor performance, frame errors or a failed link.

## 1. Check interface status

```cisco
SW1# show ip interface brief
SW1# show interfaces status
```

Layer 2 switchports normally do not have IP addresses. Unlike router interfaces in the course, they are enabled by default.

`show interfaces status` provides switchport-specific information.

| Column | Meaning |
| --- | --- |
| Port | Interface identifier |
| Name | Configured description |
| Status | connected, notconnect, disabled, etc. |
| VLAN | Access VLAN number or trunk |
| Duplex | half, full or auto-negotiated value |
| Speed | Operational speed in Mbps or auto |
| Type | Physical interface/media type |

The prefix `a-` indicates autonegotiation (e.g. `a-full`, `a-100`). A manually configured full-duplex setting is displayed as `full`.

## 2. Half duplex and full duplex

**Half duplex:** A device can transmit or receive at a given moment, but not both simultaneously.

**Full duplex:** A device can transmit and receive simultaneously. Normal full-duplex Ethernet does not experience collisions.

### Hubs and collision domains

A **hub** is a Layer 1 device that repeats an incoming signal through its other ports. All attached devices share the same transmission medium and must operate in half duplex.

A **collision domain** is a segment where simultaneous transmissions can interfere. All devices connected to a hub share one collision domain.

A switch gives each connected port a separate Ethernet link. In conventional CCNA counting, each link is a separate collision domain, even though collisions do not occur during normal full-duplex operation.

<!-- DIAGRAM: Compact side-by-side comparison: hub with three PCs sharing one collision domain; switch with three PCs on three separate links. No decorative images. -->

| Device | Collision domains | Broadcast domains |
| --- | --- | --- |
| Hub | One shared | One shared |
| Layer 2 switch | One per connected link | One per VLAN |
| Router | Separates connected Ethernet segments | Separates routed networks |

A link connecting two switches is counted once, not once for each end. A broadcast domain describes how far a Layer 2 broadcast can travel; a collision domain describes which devices share a medium.

### CSMA/CD

**CSMA/CD (Carrier Sense Multiple Access with Collision Detection)** is used on shared, half-duplex Ethernet.

1. Listen to the medium before transmitting.
2. Transmit when the medium is idle.
3. If a collision occurs, send a jamming signal and stop.
4. Wait a randomized backoff period and attempt transmission again.

Full-duplex Ethernet does not use CSMA/CD.

## 3. Speed and duplex autonegotiation

Interfaces that support multiple speeds normally default to `speed auto` and `duplex auto`. They exchange capabilities and select the best mutually supported settings.

For example, a 1 Gbps switchport connected to a 100 Mbps PC normally negotiates 100 Mbps full duplex.

On traditional 10/100 Ethernet, if the peer is manually configured and does not negotiate, the auto side may detect its speed but cannot determine its duplex. The course's fallback behaviour is:

| Detected speed | Duplex fallback |
| --- | --- |
| 10 or 100 Mbps | Half |
| 1000 Mbps or higher | Full |

The course also describes falling back to the lowest supported speed if speed cannot be detected. Actual behaviour depends on the media and platform; Gigabit copper normally requires autonegotiation for link establishment.

### Duplex mismatch

If SW1 is manually set to 100 Mbps full duplex and SW2 is set to auto, SW2 may detect 100 Mbps but fall back to half duplex.

The link can come up, but collisions/errors occur on the half-duplex side and performance suffers.

Use autonegotiation on both ends when possible. If manual settings are required, configure matching speed and duplex on both ends.

## 4. Configure switch interfaces

Example: configure a 100 Mbps full-duplex link between two switch interfaces that support this speed.

```cisco
SW1(config)# interface g0/2
SW1(config-if)# description To SW2
SW1(config-if)# speed 100
SW1(config-if)# duplex full
SW1(config-if)# no shutdown
SW1(config-if)# exit

SW2(config)# interface g0/1
SW2(config-if)# description To SW1
SW2(config-if)# speed 100
SW2(config-if)# duplex full
SW2(config-if)# no shutdown
```

Choose the appropriate interface names and supported speed for the actual devices. Apply the same principle to a router-to-switch link.

To restore automatic settings, use `speed auto` and `duplex auto` on both interfaces, where supported.

### Configure multiple interfaces

`interface range` selects several interfaces so the same command can be applied to all of them.

For example, a switch has PCs on F0/1–2 and uplinks on G0/1–2. Disable its unused Fast Ethernet ports:

```cisco
SW1(config)# interface range f0/3 - 24
SW1(config-if-range)# description Unused
SW1(config-if-range)# shutdown
```

Non-contiguous ranges can be separated by commas, e.g. `interface range f0/3 - 6, f0/9 - 24`.

Check which ports are actually in use before disabling them. A second switch with an unused G0/2 port also needs that port shut down separately. Check unused router interfaces as well; they may already be administratively down.

## 5. Interface counters and errors

```cisco
SW1# show interfaces g0/1
```

| Counter | Meaning |
| --- | --- |
| Runts | Frames smaller than 64 bytes |
| Giants | Frames larger than the permitted frame size (normally 1518 bytes untagged) |
| CRC | Frames that failed the FCS error check |
| Frame | Frames with alignment/format errors |
| Input errors | Aggregate of several receive-error counters |
| Output errors | Frames that could not be transmitted successfully |

The frame-size limits can differ for tagged or jumbo-frame-capable interfaces.

If a link is slow or unreliable, compare speed and duplex on both ends, inspect error counters and verify the cable. Increasing CRC errors can indicate cabling or physical-layer problems; collisions on a switched link are a reason to check duplex settings.

Recheck `show interfaces status` and `show ip interface brief` after changes.
