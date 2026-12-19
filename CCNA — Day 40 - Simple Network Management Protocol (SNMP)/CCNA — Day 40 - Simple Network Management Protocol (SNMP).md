# Simple Network Management Protocol (SNMP)

**SNMP** allows a Network Management Station (NMS) to monitor and manage network devices, for example interface status, bandwidth counters, CPU usage and uptime.

## 1. Components

| Component | Purpose |
| --- | --- |
| NMS (Network Management Station) | Runs SNMP manager software |
| Managed device | Router, switch or other monitored device |
| SNMP agent | Software on managed device that provides information |
| MIB (Management Information Base) | Structured collection/definition of managed objects |
| OID (Object Identifier) | Uniquely identifies an object in the MIB |

An OID is a hierarchical dotted number. For example, 1.3.6.1.2.1.1.5 identifies sysName; the scalar instance is 1.3.6.1.2.1.1.5.0.

A manager polls agents using UDP 161. Agents send notifications to the manager using UDP 162.

## 2. SNMP messages

| Class | Message | Purpose |
| --- | --- | --- |
| Read | Get | Retrieve a specific object value |
| Read | GetNext | Retrieve the next OID in the MIB tree |
| Read | GetBulk | Retrieve several values efficiently |
| Write | Set | Modify a writable managed object |
| Notification | Trap | Unsolicited notification, no acknowledgment |
| Notification | Inform | Notification requiring acknowledgment |
| Response | Response | Replies to requests, including Inform |

GetBulk and Inform were introduced in SNMPv2. Polling is initiated by the manager; traps/informs are initiated by the agent. Example: link goes down → agent sends a trap without waiting for a poll.

## 3. SNMP versions

| Version | Security / features |
| --- | --- |
| SNMPv1 | Community string, no encryption |
| SNMPv2c | Community string, no encryption; supports GetBulk and Inform |
| SNMPv3 | Supports authentication, integrity and encryption |

A community string acts as a shared password; it is sent in clear text in v1/v2c.

| v3 security level | Authentication | Encryption |
| --- | --- | --- |
| noAuthNoPriv | No | No |
| authNoPriv | Yes | No |
| authPriv | Yes | Yes |

SNMPv3 with authPriv is preferable for secure management.

## 4. Configure SNMPv2c (course lab)

```
R1(config)# snmp-server contact netadmin@example.com
R1(config)# snmp-server location Lab
R1(config)# snmp-server community LAB_READ ro
R1(config)# snmp-server community LAB_WRITE rw
R1(config)# snmp-server host 192.168.1.10 version 2c LAB_READ
R1(config)# snmp-server enable traps snmp linkdown linkup
R1(config)# snmp-server enable traps config
```

- ro: read-only community (polling).
- rw: read-write community (permits Set operations on supported objects).
- `snmp-server host`: notification destination, version and community.
- `snmp-server enable traps`: selects notification types to send.

The contact/location settings are optional. The NMS must use the matching community when polling. Polling can work without a configured notification host; the host and traps commands are for notifications.

This v2c example is for the isolated course lab. Avoid using plaintext communities or unnecessary read-write access in production.

## 5. Verify and query

| Object | Standard scalar OID |
| --- | --- |
| System uptime (sysUpTime) | 1.3.6.1.2.1.1.3.0 |
| System name (sysName) | 1.3.6.1.2.1.1.5.0 |
| Interface count (ifNumber) | 1.3.6.1.2.1.2.1.0 |

Interface tables can be explored via GetNext/GetBulk. In Packet Tracer's MIB Browser, enter the device IP, version and community, then issue Get requests for these objects.

| Command | Check |
| --- | --- |
| `show snmp` | SNMP counters and agent information |
| `show snmp community` | Configured communities (where supported) |
| `show snmp host` | Notification targets |

If polling fails, verify agent IP reachability, SNMP version/community, management ACLs and UDP 161. If polling works but traps do not, check the notification host, trap enablement and UDP 162.
