# Day 46 — Quality of Service (Part 1)

## Voice VLANs

An IP phone can connect a PC to the same switch port. The phone normally tags its voice traffic for the **voice VLAN** and passes the PC's data untagged in the **access VLAN**. This separates voice and data while using one cable.

Create VLANs 10 and 20 before assigning the port. The phone can learn its voice VLAN using CDP or LLDP-MED where supported.

```text
SW1(config)# interface g1/0/2
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
SW1(config-if)# switchport voice vlan 20
```

Check both VLANs with `show interfaces g1/0/2 switchport`.

## Power over Ethernet

**PoE** delivers power and data on the same copper cable. The switch or injector is the **power sourcing equipment (PSE)**. The phone, AP or camera is the **powered device (PD)**.

| Type | IEEE amendment | Max PSE output | Max PD draw |
| --- | --- | ---: | ---: |
| 1 | 802.3af | 15.4 W | 12.95 W |
| 2 | 802.3at | 30 W | 25.5 W |
| 3 | 802.3bt | 60 W | 51 W |
| 4 | 802.3bt | 90 W | 71.3 W |

Check port allocation and the switch's total budget with `show power inline`. On supporting platforms, `power inline police` monitors the device's power draw. The configured action can log a violation or err-disable the port.

## Congestion and Queues

**Bandwidth** is link capacity. **Delay** is travel time, **jitter** is variation in delay, and **loss** is the share of packets that fail to arrive. Common voice design targets are **≤150 ms** one-way delay, **≤30 ms** jitter and **≤1%** loss.

| Behaviour | What happens under congestion |
| --- | --- |
| FIFO | Packets leave in arrival order |
| Tail drop | A full queue drops new arrivals |
| Random early detection (RED) | Begins dropping some packets before the queue fills |
| Weighted RED (WRED) | Uses different early-drop thresholds based on markings or classes |

Tail drop can cause **TCP global synchronisation**. Several flows back off together, then increase their rates together. RED can spread loss across flows and reduce that effect.
