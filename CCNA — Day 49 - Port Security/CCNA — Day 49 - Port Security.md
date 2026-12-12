# CCNA — Day 49: Port Security

## Port Security

**Port security** is a Cisco switch security feature that controls which source MAC addresses are allowed to enter a switchport and how many MAC addresses are allowed.

If an unauthorized source MAC address is received, the configured violation action is taken.

## Defaults once port security is enabled

| Setting | Default |
| --- | --- |
| Maximum secure MAC addresses | **1** |
| Violation mode | **Shutdown** |
| Aging time | **0 minutes** (disabled) |
| Aging type | Absolute |
| Aging of static secure addresses | Disabled |

A port can use a combination of statically configured and dynamically learned secure MAC addresses.

## Why Use Port Security?

Port security can limit which devices access a port, but MAC addresses can be spoofed easily.

A particularly useful function is limiting the **number of MAC addresses** that can appear on an interface.

This can reduce the impact of attacks that generate many spoofed source MAC addresses, such as DHCP starvation or attempts to fill the switch MAC address table.

## Enabling Port Security

Port security can be enabled on **statically configured access or trunk ports**.

It cannot be enabled while the port is using dynamic auto or dynamic desirable mode.

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 2
SW1(config-if)# switchport port-security mac-address sticky
SW1(config-if)# switchport port-security violation restrict
```

**Day 46’s phone and PC** can each supply a source MAC on G0/1. The default maximum of one is too small. With both learned, a third unfamiliar source triggers a violation. Save the running configuration **after learning** to retain sticky entries across a reload.

## Secure MAC Addresses

| Method | Where does the secure address come from? |
| --- | --- |
| Static | The administrator enters the MAC address |
| Dynamic | The switch learns the MAC address |
| Sticky | The switch learns the address and adds it to the running configuration |

### Enter an address manually

```text
SW1(config-if)# switchport port-security mac-address MAC-ADDRESS
```

## Violation Modes

Configure the violation mode:

```text
SW1(config-if)# switchport port-security violation {shutdown | restrict | protect}
```

| Mode | Unauthorized frames | Interface disabled | Violation counter | Syslog/SNMP |
| --- | --- | --- | --- | --- |
| **shutdown** | Dropped | Yes, err-disabled | Incremented | Generated |
| **restrict** | Dropped | No | Incremented | Generated |
| **protect** | Dropped | No | Not incremented | Not generated |

> **Memory aid:** All three drop violations. **Protect** stays quiet. **Restrict** reports. **Shutdown** reports and disables the port.

With the example above, a third source is dropped but the phone and PC keep working. `show port-security interface g0/1` should show **Restrict**, a maximum of **2** and an increased violation counter. In protect mode the counter wouldn’t rise.

## Recovering an Err-Disabled Port

After removing the unauthorized device, manually recover the interface:

```text
SW1(config)# interface g0/1
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

ErrDisable Recovery can automatically restore the interface:

```text
SW1(config)# errdisable recovery cause psecure-violation
SW1(config)# errdisable recovery interval SECONDS
```

The default recovery timer is **300 seconds / 5 minutes**, but errdisable recovery is **disabled by default** for all causes.

Display recovery settings:

```text
SW1# show errdisable recovery
```

## Secure MAC Address Aging

Configure the aging time:

```text
SW1(config-if)# switchport port-security aging time MINUTES
```

Configure the aging method:

```text
SW1(config-if)# switchport port-security aging type {absolute | inactivity}
```

- **absolute** — secure MAC addresses age out after the configured time regardless of activity
- **inactivity** — addresses age out only after being inactive for the configured time

Allow statically configured secure MAC addresses to age:

```text
SW1(config-if)# switchport port-security aging static
```

## Verify

| Privileged EXEC command | What to check |
| --- | --- |
| `show mac address-table secure` | Secure MAC addresses |
| `show port-security` | Summary of ports using port security |
| `show port-security interface g0/1` | Detailed port settings and violation counter |
