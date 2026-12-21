# Syslog

**Syslog** records messages about system events, such as interface changes, routing adjacencies, configuration changes and errors.

Devices can store messages locally and send them to a central syslog server (traditionally UDP port 514). NTP helps correlate timestamps across devices.

## 1. Message format

```
000021: Dec 30 12:00:00: %LINK-3-UPDOWN: Interface GigabitEthernet0/0, changed state to down
```

| Field | Example | Meaning |
| --- | --- | --- |
| Sequence | 000021 | Message order |
| Timestamp | Dec 30 12:00:00 | Time generated |
| Facility | LINK | Subsystem generating event |
| Severity | 3 | Importance |
| Mnemonic | UPDOWN | Short event code |
| Description | Interface changed state | Event details |

Sequence numbers and timestamps depend on configuration.

## 2. Severity levels

**Lower number = more serious event.**

| Level | Name | Meaning |
| --- | --- | --- |
| 0 | Emergency | System unusable |
| 1 | Alert | Immediate action required |
| 2 | Critical | Critical condition |
| 3 | Error | Error condition |
| 4 | Warning | Warning condition |
| 5 | Notice / Notification | Normal but significant event |
| 6 | Informational | General information |
| 7 | Debugging | Detailed troubleshooting |

A logging threshold of 4 includes levels **0–4**, not 4–7. Level 7 includes every severity. Cisco commands typically use `notifications` for level 5 and `errors` for level 3.

## 3. Logging destinations

| Destination | Purpose |
| --- | --- |
| Console | Local console session |
| VTY (monitor) | Remote Telnet/SSH session |
| Buffer | Device memory; inspected using show logging |
| External server | Central retention and monitoring |

Console and buffer logging are normally available by default in the course. Actual defaults vary by device.

```
R1(config)# logging console 6
R1(config)# logging monitor 6
R1(config)# logging buffered 8192 6
R1(config)# logging host 192.168.1.100
R1(config)# logging trap 4
```

- `8192`: buffer size in bytes.
- `logging host`: remote syslog server (`logging 192.168.1.100` also works).
- `logging trap 4`: send severity 0–4 to that server. Use `logging trap debugging` (7) for all levels, as in the lab. This is syslog, not SNMP traps.

Use `terminal monitor` in the current SSH/Telnet session to display logs; `terminal no monitor` stops them for that session.

## 4. Improve readability

```
R1(config)# service timestamps log datetime
R1(config)# service sequence-numbers
R1(config)# line console 0
R1(config-line)# logging synchronous
R1(config-line)# exit
R1(config)# line vty 0 15
R1(config-line)# logging synchronous
```

`logging synchronous` prevents log messages from disrupting the CLI prompt by reprinting the partially typed command. It does not stop logging.

## 5. Verify and compare

`show logging` displays logging settings, destinations, buffer and recent messages. Generate an interface state change on a spare lab port and confirm the message reaches the configured destinations.

| Syslog | SNMP |
| --- | --- |
| Text event messages | Structured managed objects/OIDs |
| Mainly event-driven | Polling, Set requests and notifications |
| UDP 514 (traditional) | UDP 161/162 |

Both complement each other: SNMP measures device health; syslog explains events.
