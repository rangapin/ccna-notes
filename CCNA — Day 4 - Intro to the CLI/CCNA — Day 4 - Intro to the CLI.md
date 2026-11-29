# Day 04 — Intro to the CLI

## Cisco IOS and Console Access

**Cisco IOS** is an operating system used on Cisco network devices. The **command-line interface (CLI)** accepts text commands for viewing device information and changing settings.

1. Connect to the device's console port. An RJ-45 console uses a **rollover cable**, which reverses the pin order from `1–8` to `8–1`. Some devices have a USB console port.
2. Open a terminal emulator in **serial** mode. Common Cisco defaults are **9600 bps, 8 data bits, 1 stop bit, no parity and no flow control**.
3. If the initial configuration dialog appears, enter `no` to configure the device manually.

## IOS Command Modes

The prompt shows the device name and current mode. Type the command after the prompt.

| Prompt | Mode | Use |
| --- | --- | --- |
| `Router>` | User EXEC | Limited monitoring |
| `Router#` | Privileged EXEC | View configuration, save changes and run administrative commands |
| `Router(config)#` | Global configuration | Change device settings |

- `enable` moves from user EXEC to privileged EXEC. `disable` moves back.
- `configure terminal` enters global configuration from privileged EXEC.
- `exit` leaves the current configuration level or ends an EXEC session. `end` returns directly from configuration mode to privileged EXEC.
- `do COMMAND` runs an EXEC command from configuration mode.

## Help and Abbreviations

| Input | What it does |
| --- | --- |
| `?` | Lists commands in the current mode |
| `e?` | Lists command words beginning with `e` |
| `enable password ?` | Lists valid next arguments |
| Tab | Completes an unambiguous command word |
| `<cr>` in help | Indicates that Enter can run the command as entered |

IOS accepts a unique prefix for each command word. For example, `conf t` is short for `configure terminal`. If a prefix matches multiple commands, add characters or use `?`.

## Running and Startup Configurations

| Configuration | Meaning | Show command |
| --- | --- | --- |
| **Running-config** | Active settings. Configuration commands change these immediately. | `show running-config` |
| **Startup-config** | Saved settings loaded at restart. | `show startup-config` |

`copy running-config startup-config` saves the active configuration from privileged EXEC. `write memory` and `write` are alternatives. Press Enter to accept the default destination filename if prompted.

## Protect Privileged EXEC Access

| Command | Effect |
| --- | --- |
| `enable secret ENABLE_SECRET` | Sets a hashed credential that takes precedence over `enable password`. The hash type varies by IOS release and platform. |
| `enable password ENABLE_PASSWORD` | Sets a legacy credential stored in plaintext by default. |
| `service password-encryption` | Applies weak, reversible **Type 7** obfuscation to applicable existing and future plaintext passwords. |

Use `enable secret` for privileged EXEC access. Passwords are case-sensitive, and IOS hides characters as you type them at the authentication prompt.

Use the `no` form of a configuration command to remove or disable a setting. `no service password-encryption` stops future Type 7 conversion. Previously stored Type 7 values remain obfuscated, and the enable secret remains hashed.

### Configure, Verify and Save an Enable Secret

Replace `ENABLE_SECRET` with your chosen value.

```text
Router> enable
Router# configure terminal
Router(config)# enable secret ENABLE_SECRET
Router(config)# do show running-config
Router(config)# end
Router# copy running-config startup-config
Router# show startup-config
```

Check for the `enable secret` entry in the running configuration, then confirm it appears in the startup configuration after saving. A number before the stored hash identifies the credential format. **Type 5** is the legacy MD5-based hash.
