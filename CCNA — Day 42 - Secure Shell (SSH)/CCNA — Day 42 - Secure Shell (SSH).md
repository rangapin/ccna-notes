# Day 42 — Secure Shell (SSH)

## Console and Remote Access

The physical console uses `line console 0`. A line password requires both `password CONSOLE_PASSWORD` and `login`. For local usernames, configure `username USERNAME secret USER_SECRET` globally and use `login local` under the line. `exec-timeout 3 30` ends an idle session after 3 minutes and 30 seconds.

| Remote protocol | Server port | Session |
| --- | --- | --- |
| Telnet | TCP 23 | Plaintext, including credentials |
| SSH | TCP 22 | Encrypted |

Remote sessions use **VTY lines**. `transport input ssh` allows only SSH. Apply an IPv4 ACL to VTY access with `access-class ACL_ID in`; interface packet filtering uses `ip access-group`.

## Configure SSHv2 on a Layer 2 Switch

This example uses an existing management VLAN 10 with at least one active forwarding port. The management SVI supplies the switch IP. On a Layer 2 switch with IP routing disabled, `ip default-gateway` enables off-subnet management.

```text
Switch(config)# hostname SW1
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.1.253 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1
SW1(config)# ip domain name example.net
SW1(config)# username USERNAME secret USER_SECRET
SW1(config)# crypto key generate rsa modulus 2048
SW1(config)# ip ssh version 2
SW1(config)# line vty 0 15
SW1(config-line)# login local
SW1(config-line)# transport input ssh
SW1(config-line)# exec-timeout 5 0
SW1(config-line)# end
```

Use a non-default hostname and domain name before generating the RSA key in this workflow. Key-generation syntax and VTY ranges vary by platform. Apply the policy to every available VTY line. An IOS SSH version of **1.99** indicates compatibility with both protocol versions; `ip ssh version 2` selects v2 only.

Check `show ip ssh`, then connect from an authorised host with `ssh USERNAME@192.168.1.253`. If the session fails, verify SVI and gateway reachability, RSA keys, VTY transport and login settings, and any VTY ACL. Save with `copy running-config startup-config` after testing.
