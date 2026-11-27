# CCNA — Day 49: Port Security

> **Command notation:** `lowercase` = type exactly · `UPPERCASE` = replace with your own value · `{a | b}` = pick one · `[x]` = optional · `! ...` = comment, don't type it.

## Port Security

**Port security** is a Cisco switch security feature that controls which source MAC addresses are allowed to enter a switchport and how many MAC addresses are allowed.

If an unauthorized source MAC address is received, the configured violation action is taken.

With default settings:

- maximum secure MAC addresses: **1**
- violation mode: **shutdown**
- sticky learning: **disabled**
- aging time: **0 minutes** (secure addresses never age out)
- aging type: **absolute**
- aging of statically configured secure addresses: **disabled**

If you don't configure secure MAC addresses manually, the switch allows the first source MAC address(es) it sees on the port, up to the maximum. A port can use a combination of statically configured and dynamically learned secure MAC addresses.

---

## Why Use Port Security?

Port security can limit which devices access a port, but MAC addresses can be spoofed easily.

A particularly useful function is limiting the **number of MAC addresses** that can appear on an interface. This can reduce the impact of attacks that generate many spoofed source MAC addresses, such as DHCP starvation or attempts to fill the switch MAC address table.

---

## Enabling Port Security

Port security can be enabled only on **statically configured access or trunk ports**. If the port is still in the default `dynamic auto` (or `dynamic desirable`) mode, the command is **rejected**. This is a common mistake.

Check the port's mode first:

```text
SW1# show interfaces INTERFACE-ID switchport      ! look at "Administrative Mode"
```

Syntax:

```text
SW1(config)# interface INTERFACE-ID
SW1(config-if)# switchport mode {access | trunk}
SW1(config-if)# switchport port-security
```

Example:

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
```

Use `interface range` to apply the same settings to several ports at once (as in the lab):

```text
SW1(config)# interface range f0/1 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport port-security
```

---

## Maximum Number of MAC Addresses

```text
SW1(config-if)# switchport port-security maximum NUMBER          ! default 1
```

Set the minimum number needed. A lightweight AP needs only **1**, because client traffic is tunneled and the switch sees only the AP's MAC. A server running VMs needs one per VM.

Example: a PC connected through an IP phone needs `maximum 2` (phone + PC). In the lab, SW2's uplink to SW1 used `maximum 4`. It sees 3 PCs **plus SW1's own MAC address**, because SW1 sends CDP messages out that link.

---

## Secure MAC Addresses

Manually configure (authorize) a secure MAC address:

```text
SW1(config-if)# switchport port-security mac-address MAC-ADDRESS
SW1(config-if)# switchport port-security mac-address 000a.000a.000a   ! example
```

Enable **sticky** learning:

```text
SW1(config-if)# switchport port-security mac-address sticky
```

Sticky learning dynamically learns secure MAC addresses and adds them to the **running-config**. The switch writes this line itself for each address it learns:

```text
switchport port-security mac-address sticky MAC-ADDRESS
```

- Sticky secure MAC addresses **never age out**.
- They're in the running-config only, so save with `write memory` / `copy running-config startup-config` or they're lost on reload.
- Enabling sticky converts existing dynamically learned secure addresses to sticky ones. Disabling it converts them back to regular dynamic secure addresses.

---

## Violation Modes

```text
SW1(config-if)# switchport port-security violation {shutdown | restrict | protect}
```

| Mode | Unauthorized frames | Interface disabled | Violation counter | Syslog/SNMP |
| --- | --- | --- | --- | --- |
| **shutdown** | Dropped | Yes, err-disabled | Incremented | Generated |
| **restrict** | Dropped | No | Incremented | Generated |
| **protect** | Dropped | No | Not incremented | Not generated |

<br>
**Shutdown** is the default mode.

- **shutdown** trigger: the port becomes **err-disabled**, and `show port-security interface` shows port status **secure-shutdown**.
- **restrict** trigger: the port stays **secure-up**, but the violation counter goes up.

---

## Recovering an Err-Disabled Port

Step 1 is always to **remove the unauthorized device**. Otherwise the port goes straight back into err-disabled.

Manually recover the interface:

```text
SW1(config)# interface INTERFACE-ID
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

ErrDisable Recovery can restore the interface automatically:

```text
SW1(config)# errdisable recovery cause psecure-violation        ! psecure-violation is a fixed keyword
SW1(config)# errdisable recovery interval SECONDS               ! default 300
```

Example:

```text
SW1(config)# errdisable recovery cause psecure-violation
SW1(config)# errdisable recovery interval 180
```

The default recovery timer is **300 seconds / 5 minutes**, but errdisable recovery is **disabled by default** for all causes. (Packet Tracer doesn't support errdisable recovery.)

Display recovery settings:

```text
SW1# show errdisable recovery
```

---

## Secure MAC Address Aging

Configure the aging time:

```text
SW1(config-if)# switchport port-security aging time MINUTES       ! default 0 = never age out
SW1(config-if)# switchport port-security aging time 60            ! example: 1 hour
```

Configure the aging method:

```text
SW1(config-if)# switchport port-security aging type {absolute | inactivity}
```

- **absolute**: secure MAC addresses age out after the configured time regardless of activity
- **inactivity**: addresses age out only after being inactive for the configured time

Allow statically configured secure MAC addresses to age:

```text
SW1(config-if)# switchport port-security aging static
```

---

## Secure MACs in the MAC Address Table

Secure MAC addresses appear in the MAC address table like any other address:

- **static** and **sticky** secure addresses show type **STATIC**, even though sticky addresses were dynamically learned
- regular dynamically learned secure addresses show type **DYNAMIC**

---

## Verification

Show all secure MAC addresses:

```text
SW1# show mac address-table secure
```

Show a summary of port-security interfaces (max/current addresses, violation count, action):

```text
SW1# show port-security
```

Show detailed information for one interface (status, violation mode, aging, maximum/total/sticky addresses, last source MAC, violation count):

```text
SW1# show port-security interface INTERFACE-ID
SW1# show port-security interface g0/1        ! example
```

See learned sticky addresses in the config:

```text
SW1# show running-config
```
