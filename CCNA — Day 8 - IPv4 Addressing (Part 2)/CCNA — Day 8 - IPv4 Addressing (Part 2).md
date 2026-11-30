# CCNA — Day 8: IPv4 Addressing (Part 2)

## Maximum Hosts per Network

For a normal IPv4 network, the maximum number of usable host addresses is:

```text
2^n - 2

n = number of host bits
```

The two excluded addresses are the **network address** and **broadcast address**.

| Class | Prefix | Host bits | Total addresses | Maximum usable hosts |
| --- | ---: | ---: | ---: | ---: |
| **A** | `/8` | 24 | 16,777,216 | **16,777,214** |
| **B** | `/16` | 16 | 65,536 | **65,534** |
| **C** | `/24` | 8 | 256 | **254** |

<br>
The classful system provides **128 Class A**, **16,384 Class B**, and **2,097,152 Class C** network values.

---

## First and Last Usable Addresses

The first usable address is **network address + 1**.

The last usable address is **broadcast address - 1**.

### `/24` Example

```text
Network:        192.168.1.0/24
First usable:   192.168.1.1
Last usable:    192.168.1.254
Broadcast:      192.168.1.255
```

### `/16` Example

```text
Network:        172.16.0.0/16
First usable:   172.16.0.1
Last usable:    172.16.255.254
Broadcast:      172.16.255.255
```

### `/8` Example

```text
Network:        10.0.0.0/8
First usable:   10.0.0.1
Last usable:    10.255.255.254
Broadcast:      10.255.255.255
```

---

## Configuring an IPv4 Address on a Router

Enter interface configuration mode, assign the IP address and subnet mask, then enable the interface.

```text
R1# configure terminal
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip address 10.255.255.254 255.0.0.0
R1(config-if)# no shutdown
```

<br>
Cisco **router interfaces are administratively down by default**, because the `shutdown` command is applied. `no shutdown` enables the interface.

Cisco **switch interfaces are not administratively down by default**.

---

## `show ip interface brief`

```text
R1# show ip interface brief
```

This command provides a compact view of interface addressing and status.

Important fields:

- **IP-Address** — configured IPv4 address
- **Status** — Layer 1 status
- **Protocol** — Layer 2 status

```text
Status: administratively down
```

means the interface has been disabled with `shutdown`.

A correctly configured and connected interface normally appears as:

```text
Status      Protocol
up          up
```

An interface cannot operate at Layer 2 if Layer 1 is down, so `down/up` is not a valid combination. The reverse, `up/down`, is possible.

---

## Interface Information and Descriptions

Display detailed information for an interface with:

```text
R1# show interfaces gigabitethernet 0/0
```

This includes Layer 1 and Layer 2 information, the MAC address/BIA, and configured IP information.

An interface description can document what the interface connects to:

```text
R1(config)# interface g0/0
R1(config-if)# description ## to SW1 ##
```

View interface descriptions with:

```text
R1# show interfaces description
```
