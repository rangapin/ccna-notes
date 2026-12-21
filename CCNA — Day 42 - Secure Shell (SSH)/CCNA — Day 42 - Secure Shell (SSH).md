# Secure Shell (SSH)

SSH provides encrypted remote CLI access. Telnet provides similar functionality but sends data and credentials in clear text.

| Protocol | Transport | Encryption |
| --- | --- | --- |
| Telnet | TCP 23 | No |
| SSH | TCP 22 | Yes |

## 1. Secure local console access

By default, the course devices permit console access without a password.

### Line password

```
R1(config)# line console 0
R1(config-line)# password LABCONSOLE
R1(config-line)# login
```

`login` requires the configured line password.

### Local username/password (preferred)

```
R1(config)# username admin secret LABSECRET
R1(config)# enable secret LABENABLE
R1(config)# line console 0
R1(config-line)# login local
R1(config-line)# exec-timeout 5 0
```

`login local` authenticates against the local username database instead of a line password. `enable secret` protects access to privileged EXEC mode for users without privilege 15.

## 2. Management address on a Layer 2 switch

Remote access requires a reachable IP address. Use a management SVI on the switch.

```
SW1(config)# vlan 10
SW1(config-vlan)# name Management
SW1(config-vlan)# exit
SW1(config)# interface vlan 10
SW1(config-if)# ip address 192.168.10.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.10.1
```

VLAN 10 must exist and have at least one active forwarding port. The gateway is needed to reach management clients in other subnets when IP routing is disabled.

## 3. Configure SSH

On classic IOS, SSH requires a cryptographic-capable image (K9; NPE means No Payload Encryption).

```
SW1(config)# hostname SW1
SW1(config)# ip domain name example.com
SW1(config)# crypto key generate rsa
```

The device's Fully Qualified Domain Name (FQDN), SW1.example.com, identifies the RSA key pair. Choose a suitable key size (e.g. 2048 bits where supported).

```
SW1(config)# ip ssh version 2
SW1(config)# enable secret LABENABLE
SW1(config)# username admin secret LABSECRET
SW1(config)# access-list 1 permit host 192.168.20.10
SW1(config)# line vty 0 15
SW1(config-line)# login local
SW1(config-line)# transport input ssh
SW1(config-line)# exec-timeout 5 0
SW1(config-line)# access-class 1 in
```

| Command | Purpose |
| --- | --- |
| `line vty 0 15` | Select remote terminal lines (number varies by platform) |
| `login local` | Use local username database |
| `transport input ssh` | Permit SSH only |
| `exec-timeout 5 0` | Disconnect idle session after 5 minutes |
| `access-class 1 in` | Only permitted source IPs can connect to VTY |

VTY access uses `access-class`, not interface `ip access-group`. Ensure ACL permits your management client before applying it.

SSH version 1.99 indicates support for both SSHv1 and v2; force v2.

### Telnet configuration (recognition)

VTY configuration is similar but `transport input telnet` permits Telnet. `transport input all` permits all supported protocols; `transport input none` blocks inbound remote sessions.

Use SSH in real networks.

## 4. Verify remote access

| Command | Check |
| --- | --- |
| `show version` | IOS image/features |
| `show ip ssh` | SSH version and parameters |
| `show ip interface brief` | Management SVI state |
| `show running-config` | Local user, VTY and ACL settings |
| `show users` | Current terminal sessions |

From another IOS device:

```
R2# ssh -l admin 192.168.10.2
```

From a PC/Linux host: `ssh admin@192.168.10.2`. Packet Tracer PCs use `ssh -l admin 192.168.10.2`.

If unreachable, verify IP routing first. If reachable but login fails, check RSA keys, VTY transport, ACL and credentials.
