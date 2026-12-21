# Quality of Service (QoS) — Part 1

## 1. IP phones and voice VLANs

Traditional telephony uses PSTN (Public Switched Telephone Network) or POTS (Plain Old Telephone Service). **VoIP (Voice over IP)** sends voice traffic over an IP network.

An IP phone often contains a small switch, allowing a PC and phone to share one switch port. Use separate data and voice VLANs to distinguish traffic.

```
SW1(config)# vlan 10
SW1(config-vlan)# name Data
SW1(config-vlan)# exit
SW1(config)# vlan 20
SW1(config-vlan)# name Voice
SW1(config-vlan)# exit
SW1(config)# interface f0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# switchport voice vlan 20
```

| Traffic | VLAN | Frame on phone–switch link |
| --- | --- | --- |
| PC data | 10 | Untagged |
| Phone voice | 20 | Tagged (802.1Q) |

The port remains an access port with a voice VLAN, not a regular trunk. CDP/LLDP-MED can tell a compatible phone which voice VLAN to use.

On an inter-switch/router trunk, allow both VLANs. For ROAS, assign each its own router subinterface, 802.1Q encapsulation, subnet and gateway. The lab's call-processing configuration is preconfigured; the CCNA requires voice VLAN connectivity, not configuring a phone system.

`show interfaces f0/1 switchport` shows access and voice VLANs. `show interfaces trunk` does not list the phone-facing access port.

## 2. Power over Ethernet (PoE)

**PoE** provides DC power over Ethernet cabling to devices such as phones, cameras and APs.

| Term | Meaning |
| --- | --- |
| PSE (Power Sourcing Equipment) | Supplies power, usually a switch |
| PD (Powered Device) | Receives power |

The PSE detects a compatible PD and negotiates/allocates the required power. The switch's total power budget limits how many devices can be powered.

| Type | Standard | PSE power (approx.) | Pairs powered |
| --- | --- | ---: | ---: |
| Cisco ILP (legacy) | Proprietary | 7 W | 2 |
| PoE Type 1 | IEEE 802.3af | 15.4 W | 2 |
| PoE+ Type 2 | IEEE 802.3at | 30 W | 2 |
| Type 3 (UPOE) | IEEE 802.3bt | 60 W | 4 |
| Type 4 (UPOE+) | IEEE 802.3bt | 90 W | 4 |

The course rounds these to 15/30/60/100 W. Actual power available to the PD is lower due to cabling losses; IEEE Type 4 is rated 90 W at the PSE.

### Power policing

```
SW1(config-if)# power inline police
```

If the PD exceeds its allocated power, the port is err-disabled and a syslog message is generated. On the course platform, `power inline police action log` restarts rather than leaving the port err-disabled and logs the violation.

Verify with `show power inline` and `show power inline police` where supported.

## 3. QoS performance measurements

**QoS** manages how different traffic types are treated, especially during congestion.

| Measurement | Definition |
| --- | --- |
| Bandwidth | Link's capacity (bits/s) |
| Delay / latency | Time for a packet to travel from source to destination |
| Jitter | Variation in packet delay |
| Loss | Percentage of packets that do not arrive |

Interactive voice targets in the course:

| One-way delay | Jitter | Loss |
| ---: | ---: | ---: |
| ≤150 ms | ≤30 ms | ≤1% |

Large file downloads can tolerate delay; interactive voice is sensitive to delay, jitter and loss.

## 4. Queuing and congestion

When packets arrive faster than an interface can transmit, they wait in a queue.

- **FIFO (First In, First Out):** packets leave in arrival order.
- **Tail drop:** an arriving packet is discarded when the queue is full.
- **TCP global synchronization:** many TCP flows lose packets together, reduce their sending rate together, then increase together, causing recurring congestion.

**RED (Random Early Detection)** randomly drops some packets before the queue is full to signal congestion early.

**WRED (Weighted RED)** varies drop probability by traffic marking, allowing higher drop-precedence traffic to be discarded earlier.

QoS cannot create additional bandwidth; it controls how existing bandwidth and buffering are shared.
