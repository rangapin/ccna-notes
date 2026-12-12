# CCNA — Day 41: Syslog

## Syslog

**Syslog** is a standard used by network devices to generate, store, and send event messages.

Logs are important for troubleshooting because they provide a record of events such as interface state changes, configuration activity, protocol events, and system errors.

Syslog servers listen on **UDP port 514**.

## Syslog Message Format

A Cisco Syslog message can contain these fields:

```text
seq:timestamp: %facility-severity-mnemonic:description
```

| Field | Meaning |
| --- | --- |
| **Sequence number** | Indicates message order |
| **Timestamp** | When the event occurred |
| **Facility** | Process or subsystem that generated the message |
| **Severity** | Seriousness of the event |
| **Mnemonic** | Short code identifying the event |
| **Description** | Detailed event information |

### Read a log entry

```text
000123: *Mar 1 12:00:10.123: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down
```

In **`%LINK-3-UPDOWN`**, the facility is `LINK`, the severity is `3` and the mnemonic is `UPDOWN`.

The description tells you **G0/1 went down**.

## Syslog Severity Levels

Lower numbers represent more severe events.

| Level | Name |
| ---: | --- |
| **0** | Emergency |
| **1** | Alert |
| **2** | Critical |
| **3** | Error |
| **4** | Warning |
| **5** | Notice / Notification |
| **6** | Informational |
| **7** | Debugging |

> **Memory aid:** **Every Awesome Cisco Engineer Will Need Ice Cream Daily** — count from **0** (Emergency) to **7** (Debugging), treating “Ice Cream” as one item.

A threshold includes its level **and all lower numbers**. The earlier `%LINK-3-UPDOWN` event passes a level 4 threshold because 3 ≤ 4. A level 5 notification does not.

## Logging destinations

The lesson’s default setup sends levels **0–7** to the console and the local RAM buffer.

| Destination | Global configuration command |
| --- | --- |
| Console | `logging console LEVEL` |
| Local RAM buffer | `logging buffered [SIZE] LEVEL` |
| Remote terminal (VTY) | `logging monitor LEVEL` |
| External Syslog server | `logging trap LEVEL` |

Use `R1# show logging` to inspect stored messages.

### View logs over SSH or Telnet

`logging monitor LEVEL` sets the severity threshold for remote terminals.

Enable the display for the **current session** separately:

```text
R1# terminal monitor
```

### Send logs to a server

```text
R1(config)# logging host 192.0.2.50
R1(config)# logging trap warnings
```

R1 sends levels **0–4** to `192.0.2.50`. The console can still show less severe events because each destination has its own threshold.

`logging IP-ADDRESS` is an alternative to `logging host IP-ADDRESS`.

## Logging Synchronous

Syslog messages can interrupt a command being typed on the console or VTY line.

`logging synchronous` redisplays the interrupted command on a new line so the user can continue typing cleanly.

```text
R1(config-line)# logging synchronous
```

## Timestamps and Sequence Numbers

Configure timestamps using either the event date/time or device uptime:

```text
R1(config)# service timestamps log [datetime | uptime]
```

Add sequence numbers:

```text
R1(config)# service sequence-numbers
```

Accurate time from NTP makes Syslog timestamps useful across multiple devices.

## Syslog vs SNMP

When G0/1 goes down, **Syslog** records the event and timestamp. An **SNMP** trap can alert the monitoring system immediately. The next SNMP poll can confirm the current interface state.
