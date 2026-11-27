# CCNA — Day 40: Simple Network Management Protocol (SNMP)

## SNMP Overview

**SNMP** stands for **Simple Network Management Protocol**.

SNMP allows network devices to be monitored and managed from a central system.

There are two main device roles:

- **Managed device** — a router, switch, server, or other monitored device
- **NMS (Network Management Station)** — the system used to monitor and manage the devices

The **SNMP manager** runs on the NMS. An **SNMP agent** runs on each managed device.

```text
                NMS
          SNMP Manager
          /     |      \
         /      |       \
      Agent   Agent    Agent
      Router  Switch   Server
```

---

## MIBs and OIDs

A **MIB (Management Information Base)** is the structure containing the variables that can be monitored or managed through SNMP.

Each variable is identified by an **OID (Object ID)**.

OIDs form a hierarchy. For example, the system name is represented by a position in the SNMP OID tree rather than by a simple flat variable name.

---

## SNMP Versions

| Version | Characteristics |
| --- | --- |
| **SNMPv1** | Original version; basic community-string security |
| **SNMPv2c** | Commonly used v2 version; adds improved operations such as GetBulk; community-string security |
| **SNMPv3** | Most secure; supports stronger authentication and encryption features |

---

## SNMP Message Classes

| Class | Messages | Direction / purpose |
| --- | --- | --- |
| **Read** | Get, GetNext, GetBulk | Manager retrieves information from agent |
| **Write** | Set | Manager changes a value on agent |
| **Notification** | Trap, Inform | Agent reports an event to manager |
| **Response** | Response | Agent responds to manager requests |

---

## Read Messages

**Get** requests the value of one or more specific OIDs.

**GetNext** requests the next variable in the MIB and can be used to discover available variables.

**GetBulk** is a more efficient method of retrieving multiple values and is available in later SNMP versions such as SNMPv2c.

---

## Write Messages

A **Set** message asks the agent to change the value of one or more managed variables.

Because Set can modify device information, read-write SNMP access is more powerful than read-only access.

Example from the lab: a Set on the `sysName` OID, sent with the **RW** community, changed R1's hostname to R11. The change appeared immediately in the CLI prompt and in the running-config. Get requests only need the **RO** community.

---

## Notification Messages

A **Trap** is an **unacknowledged** notification sent by an agent to the manager.

An **Inform** is an **acknowledged** notification.

```text
Trap:    Agent --------> Manager

Inform:  Agent --------> Manager
         Agent <-------- acknowledgement
```

---

## SNMP Ports

| Device / function | UDP port |
| --- | ---: |
| SNMP agent | **161** |
| SNMP manager receiving notifications | **162** |

---

## Basic SNMPv2c Configuration

Configure device contact information:

```text
R1(config)# snmp-server contact CONTACT-INFO
```

Configure location information:

```text
R1(config)# snmp-server location LOCATION
```

Configure a read-only community string:

```text
R1(config)# snmp-server community COMMUNITY-STRING ro
```

Configure a read-write community string:

```text
R1(config)# snmp-server community COMMUNITY-STRING rw
```

Configure the NMS that should receive notifications:

```text
R1(config)# snmp-server host MANAGER-IP version 2c COMMUNITY-STRING
```

Enable the desired trap types:

```text
R1(config)# snmp-server enable traps [TRAP-TYPES]
```
