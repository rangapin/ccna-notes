# Introduction to the Cisco IOS CLI

The **CLI (Command-Line Interface)** is used to configure and monitor Cisco devices running IOS (Internetwork Operating System). Unlike a GUI (Graphical User Interface), it accepts text commands.

## 1. Console access

A **console port** provides local management access, even before a device has an IP address.

- RJ45 console port: uses a rollover cable, not an Ethernet crossover cable.
- USB console port: uses a compatible USB cable.
- A terminal emulator (such as PuTTY) provides access to the CLI.

A rollover cable reverses the pin order: 1 to 8, 2 to 7, and so on.

Typical Cisco serial console settings:

| Setting | Value |
| --- | --- |
| Speed / baud rate | 9600 |
| Data bits | 8 |
| Stop bits | 1 |
| Parity | None |
| Flow control | None |

## 2. IOS modes

| Mode | Prompt | Purpose |
| --- | --- | --- |
| User EXEC | `Router>` | Limited access and basic monitoring |
| Privileged EXEC | `Router#` | Full inspection and operational commands |
| Global configuration | `Router(config)#` | Change device configuration |
| Interface configuration | `Router(config-if)#` | Change an individual interface (Day 8) |

Enter and leave modes:

```cisco
Router> enable
Router# configure terminal
Router(config)# exit
Router# disable
Router>
```

`exit` returns to the preceding mode (or closes a session at user EXEC). `end` or Ctrl+Z returns directly from configuration modes to privileged EXEC.

### CLI shortcuts

- `?` lists valid commands or arguments at the current position.
- Tab completes an unambiguous command.
- Commands can be abbreviated if unique, e.g. `en` or `conf t`. An ambiguous abbreviation is rejected.
- `do` runs an EXEC command from configuration mode, e.g. `do show running-config`.
- `no` removes or reverses a configuration command, where supported.

## 3. Hostname and privileged access

The **hostname** identifies the device in the CLI prompt. Configure it in global configuration mode.

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# enable password LabPassword
R1(config)# service password-encryption
R1(config)# enable secret StrongerLabSecret
R1(config)# end
```

These example passwords are for a lab only.

| Command | Behaviour |
| --- | --- |
| `enable password` | Sets a privileged EXEC password, initially stored in plaintext (type 0) |
| `service password-encryption` | Obscures applicable plaintext passwords in configuration using reversible type 7 encryption |
| `enable secret` | Stores a one-way hash rather than a plaintext privileged password |

If both enable password and enable secret are configured, **enable secret takes precedence**.

JITL's IOS example uses type 5 (MD5) for enable secret. Modern IOS versions can support stronger hash types, such as type 8 or 9. Type 7 is weak obfuscation, not strong password protection.

Removing `service password-encryption` does not decrypt existing type 7 entries; it stops automatic encryption of future applicable passwords. Enable secret is unaffected.

Passwords are case-sensitive and are not displayed while typing at the password prompt.

To test privileged access, use `disable` to return to user EXEC, then `enable` and enter the secret. Use `show running-config` to inspect the configured password types.

## 4. Running and startup configuration

| Configuration | Purpose |
| --- | --- |
| Running-config | Active configuration in RAM; changes apply immediately |
| Startup-config | Saved configuration loaded at startup, traditionally in NVRAM |

Changes are not automatically saved for the next reboot.

```cisco
R1# show running-config
R1# show startup-config
R1# copy running-config startup-config
```

Press Enter to accept the default destination filename if prompted.

Equivalent save commands are `write memory` and `write`. Configure each device individually and save its configuration before ending the lab.
