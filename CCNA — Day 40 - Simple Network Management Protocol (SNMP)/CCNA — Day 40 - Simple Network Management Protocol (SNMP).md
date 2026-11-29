# Day 40 — Simple Network Management Protocol (SNMP)

## Managers, Agents and Objects

An **SNMP manager** is the management application in a network management system (NMS). An **agent** on each managed device exposes data such as interface status and counters.

A **Management Information Base (MIB)** defines managed objects. An **Object Identifier (OID)** is the hierarchical numeric identifier for an object or its instance.

## Messages and Ports

| Message | Purpose |
| --- | --- |
| Get | Read a specific object |
| GetNext | Read the next object in OID order |
| GetBulk | Retrieve multiple values efficiently, available from SNMPv2 |
| Set | Change a writable object |
| Response | Return a result or acknowledge an Inform |
| Trap | Send an event notification without an acknowledgement |
| Inform | Send a notification and expect a response |

The agent listens for queries on **UDP 161**. A manager normally receives notifications on **UDP 162**.

| Version | Security and features |
| --- | --- |
| SNMPv1 | Basic operations and plaintext community strings |
| SNMPv2c | Adds GetBulk and uses plaintext community strings |
| SNMPv3 | Supports authentication and encryption with `authPriv` |

## IOS Lab Example — SNMPv2c

```text
R1(config)# snmp-server contact CONTACT_INFO
R1(config)# snmp-server location LOCATION
R1(config)# snmp-server community READ_COMMUNITY ro
R1(config)# snmp-server host MANAGER_IP version 2c READ_COMMUNITY
R1(config)# snmp-server enable traps snmp linkdown linkup
```

`ro` allows reads. `rw` also allows writes to writable objects. `snmp-server host` sets the notification receiver and `snmp-server enable traps` selects events to send. SNMPv3 with authentication and privacy protects credentials and traffic for managed deployments.

Use `show snmp` to inspect activity. Verify polling and notification delivery separately. Check the version and credentials, UDP 161 towards the agent, and UDP 162 towards the manager.
