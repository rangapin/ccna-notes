# CCNA — Day 4: Intro to the CLI

**Cisco IOS (Internetwork Operating System)** runs on many Cisco routers and switches.

The **CLI (Command-Line Interface)** uses text commands rather than the graphical controls of a **GUI (Graphical User Interface)**.

## Connect to the console

Use a terminal emulator such as PuTTY.

Common Cisco console ports include **RJ-45** and **USB Mini-B**.

An RJ-45 console connection uses a **rollover cable**, not an Ethernet patch cable.

| Speed | Data bits | Parity | Stop bits | Flow control |
| --- | --- | --- | --- | --- |
| 9600 bps | 8 | None | 1 | None |

## Read the prompt

The prompt shows which commands are available.

Type only the command after the prompt.

| Prompt | Mode | What you can do |
| --- | --- | --- |
| `Router>` | User EXEC | Basic monitoring |
| `Router#` | Privileged EXEC | Inspect and save configurations, enter configuration mode |
| `Router(config)#` | Global configuration | Change device settings |

```text
Router> enable
Router# configure terminal
Router(config)# exit
Router#
```

**`enable`** changes your access level.

**`configure terminal`** lets you change the running configuration.

**`exit`** goes back one mode; it doesn’t save changes.

## Find a command

| Input | Result |
| --- | --- |
| `?` | Show commands available in this mode |
| `e?` | Show commands starting with e, such as enable and exit |
| `show ?` | Show available options after show |
| Tab | Complete a uniquely identifiable command |

IOS accepts unique abbreviations such as `conf t` for `configure terminal`.

An **ambiguous command** means more than one command matches.

Type more letters.

## Protect privileged EXEC mode

Prefer **`enable secret`**.

If both an enable password and an enable secret exist, IOS uses the secret.

| Global configuration command | Effect |
| --- | --- |
| `enable password PASSWORD` | Stores the password in plaintext by default |
| `service password-encryption` | Applies weak, reversible Type 7 protection to eligible current and future plaintext passwords |
| `enable secret PASSWORD` | Stores a one-way hash rather than a reversible password |

Replace `PASSWORD` with your own value.

Passwords are case-sensitive and aren’t echoed at the login prompt.

Older IOS examples use **Type 5 (MD5)** for the secret.

This is a hash, not encryption.

The hash type depends on the IOS version and configuration.

## Check and save changes

| Configuration | When it matters | View it |
| --- | --- | --- |
| Running-config | Active now; changes take effect immediately | `show running-config` |
| Startup-config | Saved settings loaded at startup | `show startup-config` |

```text
Router(config)# enable secret PASSWORD
Router(config)# do show running-config
Router(config)# exit
Router# copy running-config startup-config
Router# show startup-config
```

**`do`** runs an EXEC command without leaving configuration mode.

**`copy running-config startup-config`** saves the active settings for the next restart.

Other save commands are `write memory` and `write`.

## Remove a setting

Use **`no`** before a configuration command to remove or disable that setting.

```text
Router(config)# no service password-encryption
```

This stops automatic Type 7 protection for future passwords.

It does **not** decrypt passwords already stored in Type 7 form.

## Quick self-check

A change works immediately but disappears after a reboot. Which two configurations would you compare before rebooting?

<details>
<summary>Show answer</summary>

Compare `show running-config` with `show startup-config`. If the change is only in the running configuration, save it before rebooting with `copy running-config startup-config`.

</details>
