# Day 41 — Syslog

## Message Format and Severity

**Syslog** records events such as interface state changes and configuration updates. A typical IOS message contains optional sequence and timestamp fields, then `%FACILITY-SEVERITY-MNEMONIC: description`. In `%LINK-3-UPDOWN`, LINK is the facility, 3 is the severity and UPDOWN identifies the event.

| Level | Severity | Level | Severity |
| ---: | --- | ---: | --- |
| 0 | Emergency | 4 | Warning |
| 1 | Alert | 5 | Notice / Notification |
| 2 | Critical | 6 | Informational |
| 3 | Error | 7 | Debugging |

Lower values are more severe. A threshold includes the selected level and all lower numbers. For example, **informational** includes 0–6.

## Logging Destinations

| Destination | IOS setting | Where to read messages |
| --- | --- | --- |
| Console | `logging console LEVEL` | Local console |
| RAM buffer | `logging buffered SIZE LEVEL` | `show logging` |
| Remote CLI | `logging monitor LEVEL` | Run `terminal monitor` in the current VTY session |
| Syslog server | `logging host SERVER_IP` and `logging trap LEVEL` | Remote collector, traditionally UDP 514 |

The RAM buffer is finite and is lost on reload. `logging synchronous` under a console or VTY line keeps log output from disrupting the command currently being typed.

## Configure Remote Logging

```text
R1(config)# service timestamps log datetime msec
R1(config)# service sequence-numbers
R1(config)# logging buffered 8192 informational
R1(config)# logging host SYSLOG_SERVER_IP
R1(config)# logging trap informational
R1(config)# end
R1# show logging
```

Use synchronised clocks to correlate events. If local messages appear but the collector stays silent, check the severity threshold, server address, routing, receiver and UDP 514 path.

Syslog sends event messages. SNMP provides structured monitoring and can also send traps or informs. The IOS command `logging trap` sets the remote Syslog threshold.
