# Day 49 — Port Security

## Limit Source MAC Addresses

**Port security** limits which source MAC addresses a switchport accepts. Configure the port in static access or trunk mode on platforms supporting the feature. The usual default is **one secure MAC** and violation mode **shutdown**.

| Secure MAC type | How it is added |
| --- | --- |
| Static | Manually configured with `switchport port-security mac-address MAC_ADDRESS` |
| Dynamic | Learned up to the configured maximum and held in memory |
| Sticky | Learned into the running configuration. Saving preserves the entry across a restart. |

## Example — Secure a Host Port

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 2
SW1(config-if)# switchport port-security mac-address sticky
SW1(config-if)# switchport port-security violation restrict
```

Choose a maximum that fits the port's expected devices, such as a phone and PC. A violation can occur when the limit is reached and an additional source MAC appears, or when a secure MAC appears on a different secure port in the same VLAN.

| Mode | Unauthorised frames | Port | Counters and notifications |
| --- | --- | --- | --- |
| Shutdown | Dropped | Err-disabled | Violation counted and reported |
| Restrict | Dropped | Stays up | Violation counted and reported |
| Protect | Dropped | Stays up | No violation counter increment or notification |

## Aging and Recovery

The default aging time is **0**, so entries do not age out. Use `switchport port-security aging time MINUTES`. **Absolute** aging expires entries after the configured period. **Inactivity** expires entries after that time without traffic. `switchport port-security aging static` permits static-address aging where supported.

Use `show port-security interface g0/1` for port state and violation counts and `show port-security address` for secure entries. After removing the violation cause, recover a shutdown-mode port with `shutdown` then `no shutdown`. Optional automatic recovery uses `errdisable recovery cause psecure-violation` and `errdisable recovery interval SECONDS`.
