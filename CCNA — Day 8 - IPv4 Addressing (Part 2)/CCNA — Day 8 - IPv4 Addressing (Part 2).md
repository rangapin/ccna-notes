# CCNA — Day 8: IPv4 Addressing (Part 2)

## Count usable addresses

**Host bits = 32 − prefix length**

**Usable hosts = 2ⁿ − 2**, where n is the number of host bits.

For a normal subnet, subtract one address for the network and one for the broadcast.

| Class | Prefix | Host bits | Total addresses | Maximum usable hosts |
| --- | ---: | ---: | ---: | ---: |
| **A** | `/8` | 24 | 16,777,216 | **16,777,214** |
| **B** | `/16` | 16 | 65,536 | **65,534** |
| **C** | `/24` | 8 | 256 | **254** |

The classful system provides **128 Class A**, **16,384 Class B**, and **2,097,152 Class C** network values.

## Find the first and last usable addresses

**First usable** = network address + 1.

**Last usable** = broadcast address − 1.

| Network | First usable | Last usable | Broadcast |
| --- | --- | --- | --- |
| `192.168.1.0/24` | 192.168.1.1 | 192.168.1.254 | 192.168.1.255 |
| `172.16.0.0/16` | 172.16.0.1 | 172.16.255.254 | 172.16.255.255 |
| `10.0.0.0/8` | 10.0.0.1 | 10.255.255.254 | 10.255.255.255 |

## Configuring an IPv4 Address on a Router

Enter interface configuration mode, assign the IP address and subnet mask, then enable the interface.

```text
R1# configure terminal
R1(config)# interface gigabitethernet 0/0
R1(config-if)# ip address 10.255.255.254 255.0.0.0
R1(config-if)# no shutdown
```

Cisco **router interfaces are administratively down by default**, because the `shutdown` command is applied.

`no shutdown` enables the interface.

Cisco **switch interfaces are not administratively down by default**.

## Verify the interface

```text
R1# show ip interface brief
```

**IP-Address** shows the configured address.

**Status** describes Layer 1, while **Protocol** describes Layer 2.

| Status / Protocol | Interpretation |
| --- | --- |
| `administratively down/down` | Disabled with `shutdown` |
| `up/up` | Physical link and line protocol are operational |
| `up/down` | Physical link is up but the line protocol is down |
| `down/up` | Not a valid combination here: Layer 2 requires Layer 1 |

## Document the connection

```text
R1(config)# interface g0/0
R1(config-if)# description ## to SW1 ##
```

| Command | What to check |
| --- | --- |
| `show interfaces description` | Interface descriptions and status |
| `show interfaces gigabitethernet 0/0` | Layer 1 and 2 details, MAC address, burned-in address (BIA) and IP information |

## Quick self-check

For 155.200.12.34/16, is 155.200.12.255 a usable host address?

<details>
<summary>Show answer</summary>

Yes. The last **two** octets are host bits. The broadcast address is `155.200.255.255`, so ending in `.255` alone doesn’t make an address a broadcast.

</details>
