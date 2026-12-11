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

A useful mnemonic is:

```text
Every Awesome Cisco Engineer Will Need Ice cream Daily
0     1       2     3        4    5    6         7
```

A configured threshold includes that severity **and all lower numbers**.

**Example:** level 4 includes 0–4, from Emergency through Warning.

It excludes levels 5–7.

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
R1(config)# logging host IP-ADDRESS
R1(config)# logging trap LEVEL
```

The first command sets **where** to send messages.

The second selects **which severities** to send.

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

Both Syslog and SNMP can be used for monitoring, but they serve different purposes.

- **Syslog** primarily reports event messages and stores a textual event history.
- **SNMP** allows an NMS to read or modify managed variables and receive event notifications.

They are commonly used together rather than as replacements for each other.
