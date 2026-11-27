# Day 08 — IPv4 Addressing (Part 2)

## 1. Overview

This lesson calculates usable IPv4 host ranges and applies those addresses to Cisco router interfaces. It also explains interface state, verification commands, and interface descriptions.

## 2. Core Concepts

### Class A Clarification

The Class A first-octet pattern covers `0–127`, but `0` and `127` are reserved. The usable first-octet range described is therefore `1–126`.

### Network and Broadcast Addresses

**Network address / network ID:** "If the host portion is all 0s, it represents the network address, sometimes called the network ID."

The broadcast address has all host bits set to `1`. For the networks in this lesson, these two addresses cannot be assigned to hosts.

To find the range:

1. Keep the network bits and set every host bit to `0`: **network address**.
2. Keep the network bits and set every host bit to `1`: **broadcast address**.
3. Add `1` to the network address: **first usable address**.
4. Subtract `1` from the broadcast address: **last usable address**.

### Maximum Usable Hosts

```text
Host bits = 32 - prefix length
Total addresses = 2^n
Usable host addresses = 2^n - 2

n = number of host bits
```

Subtract two for the network and broadcast addresses.

| Classful prefix | Host bits | Total addresses | Usable hosts |
| --- | --- | --- | --- |
| A — `/8` | `24` | `16,777,216` | `16,777,214` |
| B — `/16` | `16` | `65,536` | `65,534` |
| C — `/24` | `8` | `256` | `254` |

**Transcript correction:** the summary says "2 to the power of 2, minus 2." Its examples and the following definition of `n` establish the intended formula as `2^n - 2`.

### Address Range Examples

```text
Network       192.168.1.0/24
First usable  192.168.1.1
Last usable   192.168.1.254
Broadcast     192.168.1.255

Network       172.16.0.0/16
First usable  172.16.0.1
Last usable   172.16.255.254
Broadcast     172.16.255.255

Network       10.0.0.0/8
First usable  10.0.0.1
Last usable   10.255.255.254
Broadcast     10.255.255.255
```

**Transcript correction:** the `/16` walkthrough briefly says `172.16.1.1` is first usable. Adding one to `172.16.0.0` gives `172.16.0.1`, which the later topology description also uses.

### Router Interface State

Cisco router interfaces have `shutdown` applied by default. They remain **administratively down** even with a cable connected until enabled with `no shutdown`.

The switch interfaces described are enabled by default; their state depends on whether they have an operating connection.

In `show ip interface brief`:

| Column | Meaning |
| --- | --- |
| Interface | Interface name |
| IP-Address | Configured address, or `unassigned` |
| OK? | Address validity indicator |
| Method | How the address was assigned: `unset` or `manual` in this lesson |
| Status | Layer 1 state |
| Protocol | Layer 2 state |

The working Ethernet interfaces shown become **up/up**. Layer 2 cannot operate when Layer 1 is down; **up/down** is possible, but **down/up** is not the state expected for these interfaces.

### Interface Details and Descriptions

Detailed interface output includes physical and line-protocol state, hardware type, MAC address, **BIA** (burned-in address), and IP address.

The operational MAC address can differ from the BIA if a different MAC is configured. The BIA remains the factory address.

Interface descriptions are optional text documenting an interface's purpose or connected device.

## 4. Cisco IOS Commands

Prompts identify the current mode. `(config-if)#` indicates **interface configuration mode**.

### Set the Hostname

```text
Router> enable
Router# configure terminal
Router(config)# hostname HOSTNAME
Router(config)# hostname R1          ! example: prompt changes to R1(config)#
```

### Configure the Three Router Interfaces

Syntax:

```text
R1(config)# interface INTERFACE-ID
R1(config-if)# ip address IP-ADDRESS SUBNET-MASK
R1(config-if)# description TEXT
R1(config-if)# no shutdown
```

Example from the lesson:

```text
R1# configure terminal
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip address 10.255.255.254 255.0.0.0
R1(config-if)# no shutdown
R1(config-if)# interface gigabitethernet 0/1
R1(config-if)# ip address 172.16.255.254 255.255.0.0
R1(config-if)# no shutdown
R1(config-if)# interface gigabitethernet 0/2
R1(config-if)# ip address 192.168.0.254 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# do show ip interface brief
```

The router receives the last usable address in each network. The IP address command requires a **dotted-decimal subnet mask**, another name for netmask.

You can switch directly between interface configuration modes. Short forms shown include `int g0/0`, `ip add`, `no shut`, and `do sh ip int br`. A space before the interface number is optional.

**Transcript correction:** the topology introduction says `192.168.255.254` for the router on `192.168.0.0/24`. The actual configuration uses the correct address, `192.168.0.254`.

### Verify Interface Information

```text
R1# show ip interface brief
R1# show interfaces [INTERFACE-ID]
R1# show interfaces g0/0          ! example
R1# show interfaces description
```

- `show ip interface brief`: compact addressing and status overview.
- `show interfaces g0/0`: detailed information for one interface; omit the interface to display all.
- `show interfaces description`: state and description for each interface.

### Add an Interface Description

```text
R1(config)# interface g0/0
R1(config-if)# description Connected to SW1
R1(config-if)# do show interfaces description
```

The text after `description` is your label. The transcript also uses the abbreviation `desc`.

### Leave Configuration Mode and Save

```text
R1(config-if)# end                ! straight back to R1#
R1# show running-config
R1# copy running-config startup-config
```

- `end` returns directly to privileged EXEC. `exit` goes back one level at a time: `exit` twice from `(config-if)#` gets you to `R1#`.
- Equivalent save commands: `copy running-config startup-config`, `write memory`, `write`, or just `wr`.
- In `show running-config`, each interface shows the default `duplex auto` and `speed auto` lines. Interfaces you didn't enable still show `shutdown`.

## 5. Lab: Configuring IP Addresses on R1

The lab uses the same topology as the lesson with different networks: Class A `15.0.0.0/8`, Class B `182.98.0.0/16` and Class C `201.191.20.0/24`.

```text
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# do show ip interface brief
R1(config)# interface g0/0
R1(config-if)# ip address 15.255.255.254 255.0.0.0
R1(config-if)# description ## to SW1 ##
R1(config-if)# no shutdown
R1(config-if)# interface g0/1
R1(config-if)# ip address 182.98.255.254 255.255.0.0
R1(config-if)# description ## to SW2 ##
R1(config-if)# no shutdown
R1(config-if)# interface g0/2
R1(config-if)# ip address 201.191.20.254 255.255.255.0
R1(config-if)# description ## to SW3 ##
R1(config-if)# no shutdown
R1(config-if)# end
R1# show ip interface brief
R1# show running-config
R1# write
```

Points from the lab:

- **`show` commands run in privileged EXEC.** Typed in global config, `show ip interface brief` is rejected. Put `do` in front of it to run it from any config mode.
- **CLI shortcuts:** the **Up arrow** recalls the previous command. **Ctrl+A** moves the cursor to the start of the line, which is handy for adding `do`.
- **Before configuration**, every interface is `administratively down/down` and Method is `unset`. **After** `ip address` and `no shutdown`, the interfaces are `up/up` and Method is `manual`.
- **Descriptions** are free text. `## to SW1 ##` is just Jeremy's style.
- **PC setup in Packet Tracer:** PC → Config → FastEthernet0 → enter the IP address. Packet Tracer fills in the **classful default mask** automatically (`255.0.0.0` for 15.0.0.1, `255.255.0.0` for 182.98.0.1, `255.255.255.0` for 201.191.20.1). The PCs' **default gateway** is set to R1's interface address in their network; routing is covered later.
- **Verify** from PC1 → Desktop → Command Prompt: `ping 182.98.0.1` (PC2) and `ping 201.191.20.1` (PC3) both succeed, through R1.
