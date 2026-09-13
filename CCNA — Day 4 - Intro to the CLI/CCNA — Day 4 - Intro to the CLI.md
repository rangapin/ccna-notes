# CCNA — Day 4: Intro to the CLI

## Cisco IOS and the CLI

Cisco routers and switches run **Cisco IOS (Internetwork Operating System)**.

A **CLI (Command-Line Interface)** allows the device to be configured by entering text commands. This differs from a **GUI (Graphical User Interface)**, which uses graphical controls.

---

## Connecting to the Console Port

Common Cisco console ports are:

- **RJ-45**
- **USB Mini-B**

An RJ-45 console connection uses a **rollover cable**. A terminal emulator such as **PuTTY** provides access to the IOS CLI.

Default console settings are:

| Setting | Default |
| --- | --- |
| Speed | **9600 bps** |
| Data bits | **8** |
| Stop bits | **1** |
| Parity | **None** |
| Flow control | **None** |

---

## IOS Modes

Cisco IOS uses different command modes with different levels of access.

| Prompt | Mode | Access |
| --- | --- | --- |
| `Router>` | **User EXEC** | Limited monitoring; cannot change configuration |
| `Router#` | **Privileged EXEC** | Full monitoring and administrative EXEC commands |
| `Router(config)#` | **Global Configuration** | Changes the device configuration |

<br>
Move between the modes with:

```text
Router> enable
Router# configure terminal
Router(config)# exit
Router#
```

---

## Command Help and Shortcuts

Use `?` to display commands or options available at the current position.

```text
Router> ?
Router> e?
enable  exit
```

A command can be abbreviated as long as the abbreviation is unique. Pressing **Tab** completes a valid abbreviated command.

If the abbreviation could refer to more than one command, IOS reports an **ambiguous command**.

---

## Protecting Privileged EXEC Mode

Configure an enable password from global configuration mode:

```text
Router(config)# enable password PASSWORD
```

Passwords are **case-sensitive** and do not display while being typed.

`enable password` stores the password unencrypted unless password encryption is enabled.

```text
Router(config)# service password-encryption
```

<br>
`service password-encryption` uses **Type 7** encryption. It encrypts current and future applicable plaintext passwords, but it is weak and is intended to prevent passwords from being casually readable in the configuration.

A more secure privileged EXEC password is configured with:

```text
Router(config)# enable secret PASSWORD
```

<br>
`enable secret` uses **Type 5 (MD5)** encryption. If both `enable password` and `enable secret` are configured, the **enable secret** is used.

Removing `service password-encryption` does not decrypt passwords that are already encrypted; it only prevents future applicable passwords from being encrypted automatically.

---

## Running-Config and Startup-Config

Cisco devices keep two main configuration files:

- **running-config** — the current active configuration; commands entered in configuration mode modify it immediately
- **startup-config** — the saved configuration loaded when the device restarts

View them with:

```text
Router# show running-config
Router# show startup-config
```

Changes to the running configuration are not automatically saved to startup-config.

Save the configuration with any of these commands:

```text
Router# write
Router# write memory
Router# copy running-config startup-config
```

---

## `do` and `no`

From global configuration mode, the **`do`** keyword allows a privileged EXEC command to be executed without leaving configuration mode.

```text
Router(config)# do show running-config
```

Use **`no`** before a configuration command to remove or reverse that configuration.

```text
Router(config)# no service password-encryption
```

---

## Command Reference

| Command | Purpose |
| --- | --- |
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `enable password PASSWORD` | Configure a plaintext privileged EXEC password |
| `service password-encryption` | Encrypt applicable current and future passwords using Type 7 |
| `enable secret PASSWORD` | Configure the more secure enable secret |
| `show running-config` | Display the active configuration |
| `show startup-config` | Display the saved startup configuration |
| `write` / `write memory` | Save running-config to startup-config |
| `copy running-config startup-config` | Save running-config to startup-config |
| `do COMMAND` | Run a privileged EXEC command from configuration mode |
| `no COMMAND` | Remove a configured command |
