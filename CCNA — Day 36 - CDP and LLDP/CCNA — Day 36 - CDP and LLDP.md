# CCNA — Day 36: CDP and LLDP

## Layer 2 Discovery Protocols

Layer 2 discovery protocols allow directly connected devices to advertise information about themselves and learn information about their neighbors.

Information can include:

- device hostname
- IP address
- device type and capabilities
- local and remote interface information
- software/platform information

Discovery messages are processed by the directly connected neighbor and are **not forwarded** to other devices.

Because these protocols reveal information about network devices, they can also represent a security concern if enabled where they are not needed.

| Protocol | Type | Standard |
| --- | --- | --- |
| **CDP** | Cisco proprietary | — |
| **LLDP** | Industry standard | **IEEE 802.1AB** |

A device can run CDP and LLDP at the same time.

---

## Cisco Discovery Protocol

**CDP** stands for **Cisco Discovery Protocol**.

CDP is enabled globally and on interfaces by default on Cisco devices.

| CDP setting | Default |
| --- | --- |
| Destination MAC | `0100.0CCC.CCCC` |
| Advertisement interval | **60 seconds** |
| Holdtime | **180 seconds** |
| Version | **CDPv2** |

<br>
If a neighbor advertisement is not received within the holdtime, the neighbor is removed from the CDP neighbor table.

CDP can advertise Cisco-specific information such as VTP information.

---

## CDP Verification

```text
R1# show cdp
```

Shows global CDP information such as timers and version.

```text
R1# show cdp traffic
```

Shows CDP packets sent and received.

```text
R1# show cdp interface
```

Shows interfaces on which CDP is enabled.

```text
R1# show cdp neighbors
```

Shows the CDP neighbor table.

```text
R1# show cdp neighbors detail
```

Shows detailed information about all CDP neighbors.

```text
R1# show cdp entry NEIGHBOR-NAME
```

Shows detailed information for one neighbor.

---

## CDP Configuration

Enable or disable CDP globally:

```text
R1(config)# cdp run
R1(config)# no cdp run
```

Enable or disable CDP on one interface:

```text
R1(config-if)# cdp enable
R1(config-if)# no cdp enable
```

Configure the advertisement interval:

```text
R1(config)# cdp timer SECONDS
```

Configure the holdtime:

```text
R1(config)# cdp holdtime SECONDS
```

Enable CDPv2:

```text
R1(config)# cdp advertise-v2
```

---

## Link Layer Discovery Protocol

**LLDP** stands for **Link Layer Discovery Protocol**. It is standardized as **IEEE 802.1AB**.

LLDP is usually disabled on Cisco devices by default.

| LLDP setting | Default |
| --- | --- |
| Destination MAC | `0180.C200.000E` |
| Advertisement interval | **30 seconds** |
| Holdtime | **120 seconds** |
| Reinitialization delay | **2 seconds** |

<br>
The reinitialization delay controls how long LLDP waits before initializing after it is enabled.

Unlike CDP, transmit and receive functions can be enabled independently on an interface.

---

## LLDP Configuration

Enable LLDP globally:

```text
R1(config)# lldp run
```

Enable transmission on an interface:

```text
R1(config-if)# lldp transmit
```

Enable reception on an interface:

```text
R1(config-if)# lldp receive
```

Configure LLDP timers:

```text
R1(config)# lldp timer SECONDS
R1(config)# lldp holdtime SECONDS
R1(config)# lldp reinit SECONDS
```

---

## LLDP Verification

```text
R1# show lldp
R1# show lldp traffic
R1# show lldp interface
R1# show lldp neighbors
R1# show lldp neighbors detail
R1# show lldp entry NEIGHBOR-NAME
```

These commands provide the LLDP equivalents of the CDP verification commands.
