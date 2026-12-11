# CCNA — Day 42: Secure Shell (SSH)

## Console Port Security

By default, Cisco IOS does **not** require a password for console access.

To require a console password:

```text
R1(config)# line console 0
R1(config-line)# password PASSWORD
R1(config-line)# login
```

**`login`** checks the password configured on the line.

**`login local`** checks a username and password against the device’s local accounts instead.

## Layer 2 Switch Management IP

A Layer 2 switch does not assign IP addresses directly to its physical switchports for normal management.

A management IP can be configured on an **SVI (Switch Virtual Interface)**.

```text
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.253 255.255.255.0
SW1(config-if)# no shutdown
```

To reach management stations outside the local subnet, configure the switch's default gateway:

```text
SW1(config)# ip default-gateway IP-ADDRESS
```

## Telnet vs SSH

Both provide remote access to the command-line interface (CLI).

| Protocol | TCP port | Protection |
| --- | ---: | --- |
| Telnet (Teletype Network) | **23** | Credentials, commands and output travel in plaintext |
| SSH (Secure Shell) | **22** | Authentication and encryption |

Prefer **SSHv2** for remote administration.

## VTY lines

Telnet and SSH sessions use **VTY (Virtual Teletype)** lines.

```text
R1(config)# line vty 0 15
```

Lines 0 through 15 allow up to **16 sessions** on a device with those lines.

| Line configuration command | Question it answers |
| --- | --- |
| `transport input PROTOCOLS` | Which protocols are allowed? |
| `login local` | Where are credentials checked? |
| `exec-timeout MINUTES SECONDS` | How long can the session stay idle? |
| `access-class ACL in` | Which sources can connect? |

`transport input` also accepts `all` or `none`.

## Telnet Configuration

A complete Telnet setup can use local user authentication and an ACL to restrict which hosts may connect.

```text
SW1(config)# enable secret ccna
SW1(config)# username admin secret ccna
SW1(config)# access-list 1 permit host 192.168.2.1
SW1(config)# line vty 0 15
SW1(config-line)# login local
SW1(config-line)# exec-timeout 5 0
SW1(config-line)# transport input telnet
SW1(config-line)# access-class 1 in
```

`access-class` applies an ACL to the VTY lines.

`ip access-group` applies an ACL to a network interface.

In this lab example, only **192.168.2.1** can connect and the idle timeout is **5 minutes**.

## Checking SSH Support

| Command | What to check |
| --- | --- |
| `show version` | IOS image name, including the K9 cryptography indicator |
| `show ip ssh` | SSH status and supported version |

A version of **1.99** indicates support for both SSHv1 and SSHv2.

**IOS clarification:** NPE means No Payload Encryption.

That label alone doesn’t rule out SSH management support.

## RSA keys and the FQDN

The **FQDN (Fully Qualified Domain Name)** combines the hostname and domain name.

In the example below, `R1` and `example.com` form **R1.example.com**.

IOS uses this name for the RSA public/private key pair, so set both values before generating the keys.

`crypto key generate rsa modulus LENGTH` specifies the key size directly.

The **768-bit** minimum in the older IOS example is device-specific, not a current security recommendation.

## Configure SSH access

Create the keys and local account, then select SSHv2:

```text
Router(config)# hostname R1
R1(config)# ip domain name example.com
R1(config)# crypto key generate rsa
R1(config)# enable secret ENABLE-SECRET
R1(config)# username admin secret USER-SECRET
R1(config)# ip ssh version 2
```

Replace the secret placeholders with separate passwords.

Restrict VTY connections to SSH from the permitted host:

```text
R1(config)# access-list 1 permit host 192.168.2.1
R1(config)# line vty 0 15
R1(config-line)# login local
R1(config-line)# transport input ssh
R1(config-line)# exec-timeout 5 0
R1(config-line)# access-class 1 in
```

**`ip ssh version 2`** selects the SSH version.

**`transport input ssh`** prevents Telnet access on these lines.

## Connect from a client

Use either syntax:

```text
> ssh -l USERNAME IP-ADDRESS
> ssh USERNAME@IP-ADDRESS
```
