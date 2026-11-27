# Day 04 — Intro to the CLI

## 1. Overview

The Cisco IOS CLI lets you inspect and configure network devices through text commands. This lesson covers console access, command modes, password protection, and saving configuration changes.

## 2. Core Concepts

### Cisco IOS and Console Access

**Cisco IOS:** "Cisco IOS is the operating system used on Cisco devices, like Windows on a PC, or macOS on an iMac."

**CLI** means **command-line interface**; **GUI** means **graphical user interface**. Cisco IOS is unrelated to Apple's iOS.

For the initial configuration shown, connect a computer to the device's **console port** and open a terminal emulator such as **PuTTY** in serial mode.

The switch shown has **RJ-45** and **USB Mini-B** console ports. The RJ-45 console connection uses a **rollover cable**, commonly RJ-45 to DB9, with a USB adapter if the computer has no serial port.

Rollover wiring reverses the pins:

```text
1 <-> 8
2 <-> 7
3 <-> 6
4 <-> 5
```

A rollover cable differs from the Ethernet crossover cable in Day 02. At first boot, answer `no` to the initial configuration dialog, then press Enter to reach the CLI.

**Packet Tracer:** "Packet tracer is a network simulator."

It is suitable for the course labs, but supports fewer commands and features than real devices.

### IOS Modes

The prompt displays the **hostname** and current mode. The default router hostname in the lesson is `Router`.

| Prompt | Mode | Purpose |
| --- | --- | --- |
| `Router>` | User EXEC / user mode | Limited viewing; no configuration changes |
| `Router#` | Privileged EXEC | Full configuration viewing and administrative operations, including saving and restarting |
| `Router(config)#` | Global configuration | Changes the active configuration |

### Running and Startup Configurations

**Running-config:** "This is the current, active configuration file on the device."

**Startup-config:** "The startup-config is the configuration file that will be loaded upon restart of the device."

CLI configuration commands change the running-config. Save it to the startup-config to retain those changes after a restart. Before the first save in the demonstration, `show startup-config` reports that the startup configuration is not present.

### Password Protection

Passwords are **case-sensitive**. At the authentication prompt, typed characters are hidden. Three incorrect attempts cause the enable attempt shown to be denied.

| Setting | Behavior in the lesson |
| --- | --- |
| `enable password` | Stores the enable password in plaintext unless password encryption is enabled |
| `service password-encryption` | Applies weak, reversible Cisco Type `7` encryption to applicable current and future passwords |
| `enable secret` | Automatically stores a protected value; takes precedence over `enable password` |

The lesson's enable secret uses Type `5`, **MD5**. **Terminology correction:** the transcript calls MD5 "encryption"; MD5 is a hash. Jeremy also notes that it can be cracked.

If both enable credentials exist, **only the enable secret is accepted**. The enable password remains in the configuration but is ignored.

Disabling `service password-encryption` leaves already encrypted passwords encrypted; newly configured applicable passwords remain plaintext. The command does not affect the enable secret in either state.

## 3. Key Facts & Values

Console serial settings used in the lesson:

| Setting | Value |
| --- | --- |
| Speed / baud rate | `9600 bps` |
| Data bits | `8` |
| Stop bits | `1` |
| Parity | None |
| Flow control | None |

The stop bit marks the end of each group of data bits; parity is used for error detection.

## 4. Cisco IOS Commands

Prompts in examples show the mode; type only the command after the prompt.

### Enter and Leave Configuration Mode

```text
Router> enable
Router# configure terminal
Router(config)# exit
Router#
```

- `enable` enters privileged EXEC.
- `configure terminal` enters global configuration.
- `exit` leaves the current mode. From the console EXEC session shown, it logs out; pressing Enter then returns to user EXEC.
- `do` runs a privileged EXEC command from configuration mode, as in `do show running-config`.

### Context-Sensitive Help and Shortcuts

| Input | Result |
| --- | --- |
| `?` | Lists commands available in the current mode |
| `e?` | Lists words beginning with `e`, such as `enable` and `exit` |
| `enable password?` | Lists completions of the current word |
| `enable password ?` | Lists the next argument's options |

**Tab** completes an unambiguous word. Unique abbreviations also work without Tab: `en`, `ex`, and `conf t` stand for `enable`, `exit`, and `configure terminal`.

An ambiguous abbreviation such as `e` is rejected. Uppercase help labels such as `LINE` mean supply a value; `<cr>` means Enter can complete the command. These notes follow the same idea: in command syntax, `UPPERCASE` words are values you supply and `lowercase` words are typed exactly.

### Configure Enable Credentials

Syntax (`UPPERCASE` = your own value):

```text
Router(config)# enable password PASSWORD
Router(config)# enable secret PASSWORD
```

On devices that support it, choose a stronger hash with `algorithm-type`. **Type 9 = scrypt** (strongest) and **Type 5 = MD5** (the default `secret`). The same option exists for user accounts:

```text
SW1(config)# enable algorithm-type scrypt secret PASSWORD
SW1(config)# username USERNAME algorithm-type scrypt secret PASSWORD
```

Check which type was used with `show running-config | include secret`. The number before the hash (`5` or `9`) is the type.

These are the demonstration passwords from the transcript:

```text
Router(config)# enable password CCNA
Router(config)# service password-encryption
Router(config)# enable secret Cisco
Router(config)# do show running-config
```

The first command creates the enable password; the last credential configured here is the enable secret, which takes precedence.

Prefix a configuration command with `no` to remove or disable it:

```text
Router(config)# no service password-encryption
```

### Inspect and Save Configurations

```text
Router# show running-config
Router# show startup-config
Router# copy running-config startup-config
```

The first two display the active and saved configurations. The last saves the running-config as the startup-config.

The lesson also demonstrates `write` and `write memory` as alternative save commands, all in privileged EXEC mode.
