# Day 37 — Network Time Protocol (NTP)

## Time and Stratum

Consistent clocks make logs and events comparable across devices. **NTP** synchronises time using **UDP 123** and a UTC time basis. The configured time zone affects local display.

| Stratum | Meaning |
| ---: | --- |
| 0 | Reference clock, such as a GPS receiver |
| 1 | Server directly attached to a reference clock |
| 2–15 | Additional synchronisation levels |
| 16 | Unsynchronised |

Stratum measures distance from a reference source. A client synchronised to a stratum 2 server normally reports stratum 3.

## IOS Clock Commands

| Task | Command |
| --- | --- |
| View software clock | `show clock detail` |
| Set software clock manually | `clock set HH:MM:SS DAY MONTH YEAR` |
| View / set hardware calendar, where present | `show calendar` / `calendar set HH:MM:SS DAY MONTH YEAR` |
| Copy calendar → clock / clock → calendar | `clock read-calendar` / `clock update-calendar` |
| Maintain calendar from NTP | `ntp update-calendar` |

Configure the display offset with `clock timezone ZONE HOURS_OFFSET [MINUTES_OFFSET]` and recurring daylight saving with `clock summer-time ZONE recurring`, adding the appropriate start and end rules when needed.

## Configure Synchronisation

```text
R1(config)# ntp source loopback0
R1(config)# ntp server SERVER_IP prefer
```

Use an addressed, reachable source interface. `prefer` marks a preferred source among suitable associations. `ntp peer PEER_IP` creates a symmetric association, where each router can synchronise to the other as appropriate. `ntp master [STRATUM]` allows a router to act as a local time source from its own clock when no better reference is available. The default local-master stratum is **8**.

For shared-key authentication, configure a matching key ID and secret on both devices using `ntp authentication-key KEY_ID md5 SHARED_SECRET` for the classic IOS example. Use `ntp authenticate` and `ntp trusted-key KEY_ID` on the client, then associate the key with `ntp server SERVER_IP key KEY_ID`. This validates updates using the shared key.

Allow time for synchronisation. Use `show ntp associations` to check the selected source and `show ntp status` for local synchronisation and stratum. If synchronisation fails, check reachability, UDP 123, source addressing and authentication settings.
