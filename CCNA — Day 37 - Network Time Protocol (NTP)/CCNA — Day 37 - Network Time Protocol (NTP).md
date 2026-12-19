# Network Time Protocol (NTP)

**NTP (UDP 123)** synchronizes device clocks. Accurate timestamps help correlate logs across routers, switches and servers.

## 1. Software clock and hardware calendar

| Command | Purpose |
| --- | --- |
| `show clock` | Display software clock |
| `show clock detail` | Clock and time source |
| `show calendar` | Hardware clock (where supported) |
| `show logging` | Device logs |

An asterisk (*) next to the software time means it is not authoritative. The hardware calendar retains time across reboots on supported devices.

```
R1# clock set 12:00:00 30 Dec 2020
R1# calendar set 12:00:00 30 Dec 2020
```

- `clock read-calendar`: hardware → software.
- `clock update-calendar`: software → hardware.

### Time zone

Default is UTC. Time zone affects display, not NTP synchronization (which uses UTC).

```
R1(config)# clock timezone CET 1
R1(config)# clock summer-time CEST recurring last Sunday March 02:00 last Sunday October 03:00
```

Syntax: `clock timezone name hours-offset [minutes-offset]`. Summer-time recurring specifies start/end weekday, month and clock time (default offset 60 minutes).

## 2. NTP hierarchy

**Stratum** is the number of synchronization steps from the authoritative reference clock.

| Stratum | Meaning |
| --- | --- |
| 0 | Reference clock (GPS/atomic clock) |
| 1 | Primary server directly synchronized to stratum 0 |
| 2–15 | Secondary servers synchronized through other servers |
| 16 | Unsynchronized |

Lower stratum is generally preferred among otherwise suitable sources. An NTP device can be both a client and a server.

## 3. Configure an NTP client and server

R1 synchronizes to an upstream NTP server, then supplies time to R2.

```
R1(config)# ntp server 192.0.2.10 prefer
R1(config)# ntp master 8
R1(config)# ntp update-calendar

R2(config)# ntp server 10.0.12.1
R2(config)# ntp update-calendar
```

- `ntp server`: specifies the device to synchronize to.
- `prefer`: marks a preferred time source.
- `ntp master 8`: allows R1 to act as a local reference if the upstream source is unavailable. Default stratum is 8.
- `ntp update-calendar`: copies NTP-synchronized software time to hardware calendar.

192.0.2.10 is a lab/example upstream address. R2's server address must be R1's actual reachable IP. When R1 has a better valid external time source it can serve clients without relying on its local master clock.

To use a consistent source IP: `ntp source loopback0`. The interface must exist and its IP must be reachable.

### Symmetric active mode

Two peers can synchronize with each other, providing redundancy.

```
R2(config)# ntp peer 10.0.23.3
R3(config)# ntp peer 10.0.23.2
```

Use the other peer's reachable IP on each device. This is different from the normal client/server association.

## 4. NTP authentication

Classic IOS example using MD5 authentication (legacy course configuration). Both devices need matching keys.

```
R1(config)# ntp authenticate
R1(config)# ntp authentication-key 1 md5 LABKEY
R1(config)# ntp trusted-key 1

R2(config)# ntp authenticate
R2(config)# ntp authentication-key 1 md5 LABKEY
R2(config)# ntp trusted-key 1
R2(config)# ntp server 10.0.12.1 key 1
```

The client explicitly associates key 1 with its server. For authenticated symmetric peers, use `ntp peer IP key 1`. Authentication verifies the time source; it does not encrypt the time.

## 5. Verify synchronization

| Command | Check |
| --- | --- |
| `show ntp associations` | Configured peers, stratum and selected source |
| `show ntp status` | Synchronized/unsynchronized, reference and local stratum |
| `show clock detail` | Time source |
| `show calendar` | Updated hardware time |

In association output, * identifies the selected system peer. Synchronization may take time. If it fails, check reachability, UDP 123, authentication settings and server status.
