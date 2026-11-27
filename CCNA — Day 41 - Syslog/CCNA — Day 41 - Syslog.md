# CCNA — Day 41: Syslog

## Syslog

**Syslog** is a standard used by network devices to generate, store, and send event messages.

Logs are important for troubleshooting because they provide a record of events such as interface state changes, configuration activity, protocol events, and system errors.

Syslog servers listen on **UDP port 514**.

---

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

Example structure:

```text
000123: *Mar 1 12:00:10.123: %LINK-3-UPDOWN: Interface GigabitEthernet0/1, changed state to down
                             |    |   |      |
                          facility severity mnemonic description
```

---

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

When a logging level is configured, messages at that severity **and all more severe levels** are included.

---

## Logging Destinations

By default, Syslog messages at severity levels **0 through 7** are sent to:

- the **console line**
- the local **logging buffer** in RAM

Messages can also be sent to:

- VTY sessions through terminal monitoring
- an external Syslog server

---

## Console Logging

Messages are shown on the console by default. Example: `shutdown` on an interface logs **two** level 5 (notification) messages. One is for the interface status (administratively down) and one is for the line protocol (down).

Configure the maximum severity sent to the console:

```text
R1(config)# logging console LEVEL
```

---

## Buffered Logging

Configure the local logging buffer and severity:

```text
R1(config)# logging buffered [SIZE] LEVEL
R1(config)# logging buffered 8192 debugging      ! example: 8192 bytes, all levels
```

View stored messages:

```text
R1# show logging
```

`show logging` shows the settings for each destination (console, monitor, buffer, trap) and then the messages in the buffer. Trap logging (to a Syslog server) defaults to **informational** (level 6).

---

## VTY / Monitor Logging

Configure the severity displayed on VTY lines:

```text
R1(config)# logging monitor LEVEL
```

When connected through Telnet or SSH, enable log display for the current session:

```text
R1# terminal monitor
```

Syslog messages are **not** shown on VTY lines by default. `terminal monitor` only applies to the **current session**, so you need it again after reconnecting.

---

## Remote Syslog Server

Configure an external Syslog server:

```text
R1(config)# logging SYSLOG-SERVER-IP
```

or:

```text
R1(config)# logging host SYSLOG-SERVER-IP
```

Set the severity sent to the external server:

```text
R1(config)# logging trap LEVEL
```

---

## Logging Synchronous

Syslog messages can interrupt a command being typed on the console or VTY line.

`logging synchronous` redisplays the interrupted command on a new line so the user can continue typing cleanly.

```text
R1(config-line)# logging synchronous
```

---

## Timestamps and Sequence Numbers

Configure timestamps using either the event date/time or device uptime:

```text
R1(config)# service timestamps log {datetime | uptime} [msec]
```

Add sequence numbers:

```text
R1(config)# service sequence-numbers
```

Accurate time from NTP makes Syslog timestamps useful across multiple devices.

---

## Syslog vs SNMP

Both Syslog and SNMP can be used for monitoring, but they serve different purposes.

- **Syslog** primarily reports event messages and stores a textual event history.
- **SNMP** allows an NMS to read or modify managed variables and receive event notifications.

They are commonly used together rather than as replacements for each other.
