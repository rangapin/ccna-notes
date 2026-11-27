# CCNA — Day 42: Secure Shell (SSH)

## Console Port Security

By default, Cisco IOS does **not** require a password for console access.

Enter console-line configuration mode:

```text
R1(config)# line console 0
```

Configure a line password:

```text
R1(config-line)# password PASSWORD
```

Require authentication using the line password:

```text
R1(config-line)# login
```

`login local` instead authenticates against locally configured usernames and passwords:

```text
R1(config-line)# login local
```

---

## Layer 2 Switch Management IP

A Layer 2 switch does not assign IP addresses directly to its physical switchports for normal management. A management IP can be configured on an **SVI (Switch Virtual Interface)**.

```text
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.253 255.255.255.0
SW1(config-if)# no shutdown
```

To reach management stations outside the local subnet, configure the switch's default gateway:

```text
SW1(config)# ip default-gateway GATEWAY-IP
```

The SVI can be shut down by default, so don't forget `no shutdown`.

---

## Telnet

**Telnet** stands for **Teletype Network**. It provides remote CLI access over **TCP port 23**.

Telnet does **not encrypt** the traffic, including usernames, passwords, and command output. It should therefore be replaced by SSH when secure remote administration is required.

---

## VTY Lines

Remote Telnet and SSH connections use **VTY (Virtual Teletype)** lines.

Enter all VTY lines:

```text
R1(config)# line vty 0 15
```

Configure the allowed remote-access protocols:

```text
R1(config-line)# transport input {telnet | ssh | telnet ssh | all | none}
```

Example — Telnet only:

```text
R1(config-line)# transport input telnet
```

Configure an inactivity timeout:

```text
R1(config-line)# exec-timeout MINUTES [SECONDS]
```

`exec-timeout 5` is the same as `exec-timeout 5 0`.

Restrict incoming VTY connections with an ACL:

```text
R1(config-line)# access-class ACL-NUMBER in
```

`access-class` only filters connections **to the VTY lines**. A blocked host can still ping the device, but its SSH/Telnet connection is refused.

---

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

`access-class` applies an ACL to the VTY lines. `ip access-group` applies an ACL to a network interface.

Up to **16 VTY sessions** can be available when lines `0 15` are configured.

---

## SSH

**SSH** stands for **Secure Shell**. It provides encrypted remote CLI access over **TCP port 22**.

SSH provides features such as **encryption and authentication**. SSHv2 is the preferred version.

A device supporting both SSHv1 and SSHv2 can report SSH version **1.99**.

---

## Checking SSH Support

View the IOS image:

```text
R1# show version
```

IOS images supporting cryptographic features such as SSH include **K9** in the image name.

**NPE (No Payload Encryption)** images do not support cryptographic features such as SSH.

View current SSH status and settings:

```text
R1# show ip ssh
```

---

## RSA Keys and the FQDN

SSH requires an RSA public/private key pair.

The device's **FQDN (Fully Qualified Domain Name)** is built from:

```text
hostname + domain name
```

and is used to name the RSA keys.

Configure a hostname and domain name:

```text
Router(config)# hostname R1
R1(config)# ip domain name example.com
```

Generate RSA keys:

```text
R1(config)# crypto key generate rsa
```

Without a domain name, key generation **fails**. Configure `ip domain name` first.

An alternate form can specify the modulus size directly:

```text
R1(config)# crypto key generate rsa modulus KEY-LENGTH
```

For SSHv2, the RSA modulus must be at least **768 bits** in the IOS example used here.

---

## Local User Authentication

Create a local user account:

```text
R1(config)# username USERNAME {secret | password} PASSWORD
```

Use `secret`. With `password`, the password is stored in plain text, and `service password-encryption` only adds weak encryption.

Configure an `enable secret` too. Without one, remote users (Telnet/SSH) **can't enter privileged EXEC mode**.

SSH VTY access requires local authentication rather than a simple VTY line password:

```text
R1(config)# line vty 0 15
R1(config-line)# login local
```

---

## Restricting VTY Access to SSH

Enable SSHv2 only:

```text
R1(config)# ip ssh version 2
```

Allow only SSH on VTY lines:

```text
R1(config-line)# transport input ssh
```

An ACL can further restrict which source addresses are allowed to connect:

```text
R1(config)# access-list 1 permit host 192.168.2.1
R1(config)# line vty 0 15
R1(config-line)# access-class 1 in
```

---

## SSH Configuration Sequence

A practical SSH setup follows this order:

```text
1. Configure hostname
2. Configure DNS domain name
3. Generate RSA key pair
4. Configure enable password/secret and local username/password
5. Enable SSHv2
6. Configure VTY lines for login local and SSH
```

Example:

```text
R1(config)# hostname R1
R1(config)# ip domain name example.com
R1(config)# crypto key generate rsa
R1(config)# username admin secret ccna
R1(config)# ip ssh version 2
R1(config)# line vty 0 15
R1(config-line)# login local
R1(config-line)# transport input ssh
R1(config-line)# exec-timeout 5 0
```

Connect from a client:

```text
> ssh -l USERNAME IP-ADDRESS
```

or:

```text
> ssh USERNAME@IP-ADDRESS
```
