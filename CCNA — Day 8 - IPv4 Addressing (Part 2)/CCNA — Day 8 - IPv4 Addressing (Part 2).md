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

## Find the first and last usable addresses

**First usable** = network address + 1.

**Last usable** = broadcast address − 1.

| Network | First usable | Last usable | Broadcast |
| --- | --- | --- | --- |
| `192.168.1.0/24` | 192.168.1.1 | 192.168.1.254 | 192.168.1.255 |
| `172.16.0.0/16` | 172.16.0.1 | 172.16.255.254 | 172.16.255.255 |
| `10.0.0.0/8` | 10.0.0.1 | 10.255.255.254 | 10.255.255.255 |

**Why `172.16.12.255` is usable on this /16:** both final octets are host bits. Only `172.16.255.255` sets all 16 host bits to 1.

## Configure a router interface

Use the last usable address from the /8 example above. A Cisco router interface normally starts disabled. Assigning an IP address alone leaves it that way.

```text
R1# configure terminal
R1(config)# interface gigabitethernet 0/0
R1(config-if)# description To SW1
R1(config-if)# ip address 10.255.255.254 255.0.0.0
R1(config-if)# no shutdown
R1(config-if)# end
```

## Verify the interface

```text
R1# show ip interface brief
Interface              IP-Address      OK? Method Status  Protocol
GigabitEthernet0/0     10.255.255.254  YES manual up      up
```

**IP-Address** shows the configured address.

**Status** describes Layer 1, while **Protocol** describes Layer 2.

| Status / Protocol | Interpretation |
| --- | --- |
| `administratively down/down` | Disabled with `shutdown` |
| `down/down` | No physical link. Check the cable and the far-end port. |
| `up/up` | Physical link and line protocol are operational |
| `up/down` | Physical link is up but the line protocol is down |

> **Memory aid:** Read **up/down** left to right — Layer **1** has a link, Layer **2** has a problem. **Administratively down** points to configuration first.

`no shutdown` enables the interface. An **up/up** result also requires a working link.

## Verify IP settings on an end host

| Operating system | Commands |
| --- | --- |
| Windows | `ipconfig /all` |
| Linux | `ip addr`, `ip route` |
| macOS | `ifconfig`, `netstat -rn` |

Check the IP address, subnet mask or prefix, default gateway and DNS settings. On Linux systems using systemd-resolved, use `resolvectl status` for DNS. On macOS, use `scutil --dns`.
