# Port Security

**Port security** limits which source MAC addresses may enter a switch port and/or how many addresses it may learn. It reduces unauthorized device connections and MAC-table flooding.

It is not strong device authentication; a permitted MAC address can be spoofed.

## 1. Enable port security

Supported on statically configured access or trunk ports, not dynamic auto/desirable ports.

```
SW1(config)# interface f0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 1
```

| Default | Value |
| --- | --- |
| Port security | Disabled |
| Maximum secure MAC addresses after enabling | 1 |
| Violation mode | Shutdown |
| Learning | Dynamic secure |
| Aging time | 0 (disabled) |
| Aging type | Absolute |

A violation occurs if an unauthorized source arrives after the maximum is reached, or if a secure MAC learned on one secure port appears on another secure port in the same VLAN.

For a phone and attached PC, allow enough secure MAC addresses for both.

## 2. Secure MAC address types

| Type | How learned | Persists after reboot? |
| --- | --- | --- |
| Static secure | Manually configured | If configuration saved |
| Dynamic secure | Automatically learned | No |
| Sticky secure | Automatically learned and added to running config | If configuration saved |

```
SW1(config-if)# switchport port-security mac-address 0011.2233.4455
```

Static and dynamic secure addresses can coexist within the maximum.

### Sticky learning

```
SW1(config-if)# switchport port-security mac-address sticky
```

Existing dynamic secure addresses become sticky; learned sticky addresses appear in running configuration (e.g. `switchport port-security mac-address sticky 0011.2233.4455`).

Save the configuration if they should survive reboot. Disabling sticky learning with `no switchport port-security mac-address sticky` converts existing sticky addresses to dynamic secure entries on the course platform.

## 3. Violation modes

| Mode | Unauthorized frames | Port disabled | Syslog/SNMP | Violation counter |
| --- | --- | --- | --- | --- |
| Shutdown (default) | Dropped | Yes (err-disabled) | Yes | Increments |
| Restrict | Dropped | No | Yes | Increments |
| Protect | Dropped | No | No | No increment |

Restrict and Protect continue forwarding traffic from allowed MAC addresses.

```
SW1(config-if)# switchport port-security violation restrict
```

### Recover an err-disabled port

Fix the cause first (disconnect unauthorized device or adjust allowed addresses).

```
SW1(config-if)# shutdown
SW1(config-if)# no shutdown
```

Automatic recovery, if desired:

```
SW1(config)# errdisable recovery cause psecure-violation
SW1(config)# errdisable recovery interval 300
```

Recovery is disabled by default; default interval is 300 seconds. An unresolved violation can disable the port again.

## 4. Secure MAC aging

| Type | Behavior |
| --- | --- |
| Absolute | Removed after configured time, even if active |
| Inactivity | Removed only after the configured idle time |

```
SW1(config-if)# switchport port-security aging time 60
SW1(config-if)# switchport port-security aging type inactivity
SW1(config-if)# switchport port-security aging static
```

Aging time is in minutes. Static secure addresses do not age by default; `aging static` enables it. Sticky addresses do not age on the course platform.

## 5. Lab configurations

Host ports on SW1: max 1, shutdown, dynamic learning, age 60 minutes.

```
SW1(config)# interface range f0/1 - 3
SW1(config-if-range)# switchport mode access
SW1(config-if-range)# switchport port-security
SW1(config-if-range)# switchport port-security maximum 1
SW1(config-if-range)# switchport port-security violation shutdown
SW1(config-if-range)# switchport port-security aging time 60
```

SW2's port: max 4, restrict, sticky. Make sure the port is explicitly set to access or trunk as appropriate before enabling port security.

```
SW2(config)# interface g0/1
SW2(config-if)# switchport port-security
SW2(config-if)# switchport port-security maximum 4
SW2(config-if)# switchport port-security violation restrict
SW2(config-if)# switchport port-security mac-address sticky
```

## 6. Verify

| Command | Check |
| --- | --- |
| `show port-security` | All enabled ports, max/current addresses, violations |
| `show port-security interface f0/1` | Mode, status, secure MAC counts and aging |
| `show mac address-table secure` | Learned secure addresses |
| `show interfaces status` | Err-disabled ports |
| `show errdisable recovery` | Recovery causes and timer |

Dynamic secure addresses appear as DYNAMIC in the MAC table; static and sticky may appear as STATIC. Secure addresses are not necessarily permanently stored.
