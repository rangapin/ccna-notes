# CCNA — Day 36: CDP and LLDP

**CDP (Cisco Discovery Protocol)** and **LLDP (Link Layer Discovery Protocol)** let directly connected devices learn about one another at Layer 2.

A device can run both protocols at the same time.

Discovery messages stop at the neighbouring device.

## What a neighbour can learn

| Information | Examples |
| --- | --- |
| Identity | Hostname and IP address |
| Connection | Local and remote interfaces |
| Device details | Type, capabilities, platform and software |

CDP can also advertise Cisco-specific information such as VTP details.

These details can expose network information on links where discovery isn’t needed.

## Compare the defaults

| Setting | CDP | LLDP |
| --- | --- | --- |
| Standard | Cisco proprietary | IEEE 802.1AB |
| Cisco default in these notes | Enabled globally and on interfaces | Usually disabled |
| Destination MAC | `0100.0CCC.CCCC` | `0180.C200.000E` |
| Advertisement interval | **60 seconds** | **30 seconds** |
| Holdtime | **180 seconds** | **120 seconds** |

> **Memory aid:** **CDP 60 × 3 = 180. LLDP 30 × 4 = 120.** Multiply the default announcement interval by three or four to recall the holdtime.

**Advertisement interval:** how often a device announces itself.

**Holdtime:** how long a neighbour entry is kept without a fresh advertisement.

CDP uses **version 2** by default.

LLDP’s **reinitialisation delay** is **2 seconds** by default.

This controls how long LLDP waits before initialising after it is enabled.

## Configure CDP

| Scope | Enable | Disable |
| --- | --- | --- |
| Global | `cdp run` | `no cdp run` |
| Interface | `cdp enable` | `no cdp enable` |

Set the advertisement interval, holdtime and version in global configuration mode:

```text
R1(config)# cdp timer SECONDS
R1(config)# cdp holdtime SECONDS
R1(config)# cdp advertise-v2
```

## Configure LLDP

Enable LLDP globally, then select which directions to enable on the interface.

```text
R1(config)# lldp run
R1(config)# interface g0/0
R1(config-if)# lldp transmit
R1(config-if)# lldp receive
R1(config-if)# exit
```

**One-way discovery:** R1 sees SW1, but SW1 can’t see R1. The working direction proves SW1 transmits and R1 receives. Check **R1 transmit** and **SW1 receive** for the missing direction. Old entries can remain until their holdtime expires.

Configure the three timers in global configuration mode:

```text
R1(config)# lldp timer SECONDS
R1(config)# lldp holdtime SECONDS
R1(config)# lldp reinit SECONDS
```

## Verify discovery

In the neighbour table, **Local Interface** is your end of the cable. **Port ID** identifies the far end. A row showing SW1, local Gi0/0 and remote Gi0/2 means R1 Gi0/0 connects to SW1 Gi0/2.

| What to check | CDP | LLDP |
| --- | --- | --- |
| Global settings | `show cdp` | `show lldp` |
| Packets sent and received | `show cdp traffic` | `show lldp traffic` |
| Enabled interfaces | `show cdp interface` | `show lldp interface` |
| Neighbour table | `show cdp neighbors` | `show lldp neighbors` |
| Details for all neighbours | `show cdp neighbors detail` | `show lldp neighbors detail` |
| Details for one neighbour | `show cdp entry HOSTNAME` | `show lldp entry HOSTNAME` |
