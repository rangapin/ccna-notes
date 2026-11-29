# Day 09 — Switch Interfaces

## Speed, Duplex and Collisions

**Speed** is the link's bit rate. **Half duplex** permits transmission in one direction at a time. **Full duplex** allows both ends to send and receive simultaneously.

A hub repeats signals and creates one shared **collision domain**. A switch gives each link a separate segment. Full-duplex links operate without collisions.

**CSMA/CD** (carrier sense multiple access with collision detection) applies to shared half-duplex Ethernet. Listen for an idle medium, then transmit. If a collision occurs, send a jam signal and wait a random interval before retrying.

## Autonegotiation

With `speed auto` and `duplex auto`, peers agree on a supported setting. If a 10/100 Mbps peer uses fixed settings, the automatic side can detect the speed and fall back to half duplex. A peer fixed at **100 Mbps/full** can therefore cause a duplex mismatch.

Use auto on both ends or match the fixed settings. Available speeds depend on the interface.

## Configure and Check Ports

Switchports are normally enabled by default. Layer 2 access ports forward traffic without individual IP addresses.

```text
SW1# configure terminal
SW1(config)# interface f0/1
SW1(config-if)# description To R1
SW1(config-if)# speed 100
SW1(config-if)# duplex full
SW1(config-if)# exit
SW1(config)# interface range f0/5 - 12
SW1(config-if-range)# description Unused
SW1(config-if-range)# shutdown
SW1(config-if-range)# end
SW1# show interfaces status
SW1# show interfaces f0/1
SW1# copy running-config startup-config
```

The example assumes R1 is also set to 100 Mbps/full. Use commas for nonconsecutive ranges, as in `interface range f0/5 - 6, f0/9 - 12`.

`show interfaces status` reports `connected`, `notconnect` or `disabled`. The VLAN column shows the access VLAN or `trunk`. Values such as `a-full` and `a-100` indicate automatic settings.

## Interface Error Counters

| Counter | Meaning |
| --- | --- |
| Runts | Frames below the 64-byte Ethernet minimum |
| Giants | Frames above the applicable maximum, normally 1518 bytes for untagged Ethernet |
| CRC | Frames that failed the FCS check |
| Frame | Receive framing or alignment errors |
| Input errors | Aggregate of several receive-error counters |
| Output errors | Errors while attempting transmission |

Compare speed and duplex at both ends if performance is poor or collisions are unexpected. Check the cable and peer port if the link is down or CRC errors keep increasing.
