# CCNA — Day 40: Simple Network Management Protocol (SNMP)

## SNMP Overview

**SNMP** stands for **Simple Network Management Protocol**.

SNMP allows network devices to be monitored and managed from a central system.

| System | Software | Role |
| --- | --- | --- |
| NMS (Network Management Station) | SNMP manager | Monitors and manages devices |
| Managed device | SNMP agent | Runs on the monitored router, switch or server |

```text
Manager ── read or write request ──→ Agent
Manager ←──────── response ───────── Agent
Manager ←──── event notification ─── Agent
```

## MIBs and OIDs

A **MIB (Management Information Base)** is the structure containing the variables that can be monitored or managed through SNMP.

Each variable is identified by an **OID (Object ID)**.

OIDs form a hierarchy. To graph traffic on G0/1, the manager reads that interface’s incoming byte counter twice. If it rises by 600,000 bytes in 60 seconds, the average rate is **600,000 × 8 ÷ 60 = 80,000 bps**.

## SNMP Versions

| Version | Characteristics |
| --- | --- |
| **SNMPv1** | Original version; basic community-string security |
| **SNMPv2c** | Commonly used v2 version; adds improved operations such as GetBulk; community-string security |
| **SNMPv3** | Most secure; supports stronger authentication and encryption features |

## Read, write and response messages

| Message | Direction | Purpose |
| --- | --- | --- |
| **Get** | Manager → Agent | Read specific OIDs |
| **GetNext** | Manager → Agent | Find the next variable in the MIB |
| **GetBulk** | Manager → Agent | Retrieve many values efficiently (SNMPv2c and later) |
| **Set** | Manager → Agent | Change one or more managed values |
| **Response** | Agent → Manager | Reply to the request |

**Read-only** access allows monitoring.

**Read-write** access also allows changes through Set.

## Notification Messages

A periodic poll can miss a brief outage between readings. An agent configured for link notifications can report the change as it happens.

| Exchange | Who starts it? | Destination | What comes back? |
| --- | --- | --- | --- |
| Get | Manager | Agent, UDP 161 | Response with the requested value |
| Trap | Agent | Manager, UDP 162 | No acknowledgement |
| Inform | Agent | Manager, UDP 162 | Response confirming receipt |

> **Memory aid:** **161** is where the agent listens for questions. **162** is where the manager listens for news. An Inform expects confirmation, a Trap doesn’t.

## Basic SNMPv2c Configuration

Set the device’s contact and location:

```text
R1(config)# snmp-server contact CONTACT-INFO
R1(config)# snmp-server location LOCATION
```

Choose the access level for the community string:

| Global configuration command | Access |
| --- | --- |
| `snmp-server community PASSWORD ro` | Read-only |
| `snmp-server community PASSWORD rw` | Read-write |

Set the notification destination, then select which traps to send:

```text
R1(config)# snmp-server host IP-ADDRESS version 2c COMMUNITY-STRING
R1(config)# snmp-server enable traps TRAP-TYPES
```
