# Day 08 — IPv4 Addressing (Part 2)

## Usable IPv4 Addresses

With `h = 32 − prefix length` host bits, an ordinary subnet has **`2^h − 2` usable host addresses**. Exclude the network and broadcast addresses.

| Network | First usable | Last usable | Broadcast | Usable hosts |
| --- | --- | --- | --- | ---: |
| `10.0.0.0/8` | `10.0.0.1` | `10.255.255.254` | `10.255.255.255` | 16,777,214 |
| `172.16.0.0/16` | `172.16.0.1` | `172.16.255.254` | `172.16.255.255` | 65,534 |
| `192.168.0.0/24` | `192.168.0.1` | `192.168.0.254` | `192.168.0.255` | 254 |

## Configure Router Interfaces

This example gives each router interface the last usable address in its subnet. IOS expects a **dotted-decimal mask**. Use an optional description to label the link.

```text
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface g0/0
R1(config-if)# ip address 10.255.255.254 255.0.0.0
R1(config-if)# description To SW1
R1(config-if)# no shutdown
R1(config-if)# interface g0/1
R1(config-if)# ip address 172.16.255.254 255.255.0.0
R1(config-if)# no shutdown
R1(config-if)# interface g0/2
R1(config-if)# ip address 192.168.0.254 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# end
R1# show ip interface brief
R1# copy running-config startup-config
```

## Check Interface State

In `show ip interface brief`, **Status** reports Layer 1 or administrative state and **Protocol** reports the Layer 2 state.

| Status / Protocol | Meaning | Check |
| --- | --- | --- |
| `administratively down/down` | Disabled in configuration | Apply `no shutdown` if the port should be active |
| `down/down` | Physical link down | Cable, transceiver and peer port |
| `up/down` | Physical link up, line protocol down | Layer 2 settings and the peer |
| `up/up` | Both layers operational | Addressing and reachability |

Use `show interfaces description` for labels and `show interfaces INTERFACE_ID` for link, IP and MAC details. The **burned-in address (BIA)** is the factory MAC. An interface can use a different operational MAC.
