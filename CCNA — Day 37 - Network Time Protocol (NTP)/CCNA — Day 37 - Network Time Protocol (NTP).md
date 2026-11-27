# CCNA — Day 37: Network Time Protocol (NTP)

## Why Accurate Time Matters

Network devices use time when recording events in logs. If device clocks disagree, reconstructing the order of events during troubleshooting becomes difficult.

Cisco devices contain:

- a **software clock** used by IOS
- a **hardware clock**, also called the **calendar**

The default time zone is **UTC (Coordinated Universal Time)**.

View the software clock:

```text
R1# show clock
```

View the software clock and its time source:

```text
R1# show clock detail
```

An asterisk `*` next to the displayed time means the time is **not considered authoritative**.

View the hardware calendar:

```text
R1# show calendar
```

The hardware calendar is the default source for the software clock, but hardware clocks drift over time and are not ideal as the long-term time source.

---

## Manual Clock Configuration

Set the software clock:

```text
R1# clock set HH:MM:SS DAY MONTH YEAR
R1# clock set 12:00:00 Dec 30 2020        ! example (privileged EXEC, not config mode)
```

`show clock detail` then shows the time source as **user configuration**. After NTP syncs, it shows **NTP**.

Set the hardware calendar:

```text
R1# calendar set HH:MM:SS DAY MONTH YEAR
```

Copy the hardware-calendar time to the software clock:

```text
R1# clock read-calendar
```

Copy the software-clock time to the hardware calendar:

```text
R1# clock update-calendar
```

---

## Time Zones and Daylight Saving Time

Configure the local time zone:

```text
R1(config)# clock timezone ZONE-NAME HOURS-OFFSET [MINUTES-OFFSET]
R1(config)# clock timezone JST 9          ! example: UTC+9
```

The configured time zone changes how the local clock is displayed. **NTP itself uses UTC**.

Configure recurring daylight saving / summer time:

```text
R1(config)# clock summer-time ZONE-NAME recurring [START END [OFFSET]]
```

The start and end parameters identify the week, weekday, month, and time at which the adjustment occurs.

---

## Network Time Protocol

**NTP** stands for **Network Time Protocol**. It allows devices to synchronize their clocks to reliable time sources across the network.

NTP uses **UDP port 123**.

A device can be both an NTP client and an NTP server.

---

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

<br>
Reference clocks such as atomic clocks and GPS sources are **stratum 0**. Servers directly synchronized to them are **stratum 1**.

Lower stratum values are preferred. Values above **15** are considered unreliable for synchronization.

---

## Configuring an NTP Client

Configure an NTP server:

```text
R1(config)# ntp server NTP-SERVER-IP
```

Mark one server as preferred:

```text
R1(config)# ntp server NTP-SERVER-IP prefer
```

View configured NTP associations:

```text
R1# show ntp associations
```

An asterisk `*` (**sys.peer**) next to a server means the device has synchronized to it. The output also shows the server's stratum. Syncing can take several minutes.

View NTP synchronization status:

```text
R1# show ntp status
```

A client is one stratum higher than its server. For example, R1 syncs to a stratum 1 server, so R1 is **stratum 2**.

Choose the source interface for NTP packets:

```text
R1(config)# ntp source INTERFACE-ID
```

This is used when clients point at the server's **loopback**. Without it, replies come from the physical interface's IP and the client won't sync.

Update the hardware calendar from NTP:

```text
R1(config)# ntp update-calendar
```

---

## Configuring an NTP Server

Make the device act as an NTP server:

```text
R1(config)# ntp master [STRATUM]
```

The default stratum configured by `ntp master` is **8**.

A router that already syncs to an upstream server can also be configured with `ntp master`. It then acts as a **backup clock** for its clients if the upstream server becomes unreachable.

---

## NTP Symmetric Active Mode

Two NTP servers can peer with each other so that either device can synchronize to the other when appropriate.

```text
R1(config)# ntp peer PEER-IP
```

This is called **symmetric active mode**.

---

## NTP Authentication

Enable NTP authentication:

```text
R1(config)# ntp authenticate
```

Create an authentication key:

```text
R1(config)# ntp authentication-key KEY-NUMBER md5 KEY
```

Mark the key as trusted:

```text
R1(config)# ntp trusted-key KEY-NUMBER
```

Specify the key when configuring the server:

```text
R1(config)# ntp server NTP-SERVER-IP key KEY-NUMBER
```

Configure the first three commands on **both** the server and the client, with the same key number and key. Only the client adds `key KEY-NUMBER` to `ntp server`.

Example from the lab (R1 = server, R2 = client):

```text
R1(config)# ntp authenticate
R1(config)# ntp authentication-key 1 md5 jeremysitlab
R1(config)# ntp trusted-key 1

R2(config)# ntp authenticate
R2(config)# ntp authentication-key 1 md5 jeremysitlab
R2(config)# ntp trusted-key 1
R2(config)# ntp server 192.168.12.1 key 1
```
