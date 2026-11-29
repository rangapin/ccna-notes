# Day 36 — CDP and LLDP

## Link-Layer Discovery

**Cisco Discovery Protocol (CDP)** and **Link Layer Discovery Protocol (LLDP)** advertise device information to directly connected neighbours. They operate at Layer 2 and can identify the neighbouring device and port before IP addressing is configured.

| Setting | CDP | LLDP |
| --- | --- | --- |
| Standard | Cisco proprietary | IEEE 802.1AB |
| Destination MAC | `0100.0ccc.cccc` | `0180.c200.000e` |
| Default advertisement interval | 60 seconds | 30 seconds |
| Default hold time | 180 seconds | 120 seconds |
| Other common default | CDPv2 enabled | 2-second reinitialisation delay |

The hold time tells a neighbour how long to retain the entry without another advertisement. Check platform defaults before assuming either protocol is enabled.

## Enable and Inspect Discovery

| Task | CDP | LLDP |
| --- | --- | --- |
| Enable globally | `cdp run` | `lldp run` |
| Enable on an interface | `cdp enable` | `lldp transmit` and `lldp receive` |
| View neighbours | `show cdp neighbors` | `show lldp neighbors` |
| View advertised details | `show cdp neighbors detail` | `show lldp neighbors detail` |

Use the corresponding `no` form to disable a function. LLDP transmit and receive can be controlled separately. Timing commands include `cdp timer SECONDS`, `cdp holdtime SECONDS`, `lldp timer SECONDS`, `lldp holdtime SECONDS` and `lldp reinit SECONDS`.

In neighbour output, **Local Interface** identifies this device's port and **Port ID** identifies the remote port. Capability **R** means router in both protocols. A switch normally advertises **S** in CDP and **B** (bridge) in LLDP. Detail output may include a management address, platform or software version.

For a missing neighbour, check link state, global and interface enablement, then the peer's matching protocol. Use `show cdp interface` or `show lldp interface` and the protocol's `traffic` display to check activity.
