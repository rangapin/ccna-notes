# CCNA — Day 37: Network Time Protocol (NTP)

## Why Accurate Time Matters

Network devices use time when recording events in logs.

If device clocks disagree, reconstructing the order of events during troubleshooting becomes difficult.

## Software clock vs hardware calendar

| Clock | Purpose | View | Set manually |
| --- | --- | --- | --- |
| Software clock | Time used by IOS | `show clock` | `clock set HH:MM:SS DAY MONTH YEAR` |
| Hardware clock (calendar) | Default source for the software clock | `show calendar` | `calendar set HH:MM:SS DAY MONTH YEAR` |

The hardware clock can drift, so it isn’t ideal as a long-term time source.

Use `show clock detail` to see the software clock and its time source.

An asterisk `*` beside the time means IOS doesn’t consider it authoritative.

The default time zone is **UTC (Coordinated Universal Time)**.

## Time Zones and Daylight Saving Time

Configure the local time zone:

```text
R1(config)# clock timezone NAME HOURS-OFFSET [MINUTES-OFFSET]
```

The configured time zone changes how the local clock is displayed.

**NTP itself uses UTC**.

## Network Time Protocol

**NTP** stands for **Network Time Protocol**.

It allows devices to synchronize their clocks to reliable time sources across the network.

NTP uses **UDP port 123**.

A device can be both an NTP client and an NTP server.

## NTP Stratum

**Stratum** represents a device's distance from the original reference clock.

```text
Reference clock               Stratum 0
      |
Primary NTP server            Stratum 1
      |
Secondary NTP server          Stratum 2
      |
Another NTP server/client     Stratum 3
```

A GPS clock is stratum 0. Each synchronised device adds **one** to its source’s stratum. A client using a stratum 3 server becomes stratum 4, regardless of how many IP routers the packets cross. **Stratum 16** means unsynchronised.

## Configuring an NTP Client

| Global configuration command | Purpose |
| --- | --- |
| `ntp server IP-ADDRESS` | Synchronise with this server |
| `ntp server IP-ADDRESS prefer` | Prefer this server |
| `ntp source INTERFACE` | Choose the source interface for NTP packets |
| `ntp update-calendar` | Update the hardware clock using NTP |

### Check which server won

```text
R1(config)# ntp server 192.0.2.10
R1(config)# end
R1# show ntp associations
R1# show ntp status
```

Look for `*` beside the selected source in the associations table. Then check that the status says **Clock is synchronized**. A configured server can appear in the table before the router has synchronised.

## Configuring an NTP Server

Make the device act as an NTP server:

```text
R1(config)# ntp master [STRATUM]
```

The default stratum configured by `ntp master` is **8**.

## NTP Authentication

NTP can use authentication to verify trusted time sources. Both devices must use matching authentication settings.
