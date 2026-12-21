# IPv4 Addressing (Part 2)

This lesson applies IPv4 prefixes to calculate usable host addresses and configure IP addresses on routers.

## 1. Calculate usable hosts

An IPv4 address has 32 bits.

- Host bits = 32 − prefix length.
- Total addresses = 2 to the power of the number of host bits.
- Usable hosts = total addresses − 2 (network and broadcast addresses).

| Prefix | Host bits | Total addresses | Usable hosts |
| --- | ---: | ---: | ---: |
| /8 | 24 | 16,777,216 | 16,777,214 |
| /16 | 16 | 65,536 | 65,534 |
| /24 | 8 | 256 | 254 |

The historical classes have 128 possible Class A network numbers (126 ordinary ones), 16,384 Class B and 2,097,152 Class C. These classful counts are historical, not how modern CIDR allocates networks.

The minus-two rule is for ordinary LAN subnets. /31 point-to-point links and /32 host routes are special cases covered later.

## 2. Find the address range

Given a host address and its prefix:

1. Set all host bits to 0 to obtain the network address.
2. Set all host bits to 1 to obtain the broadcast address.
3. Add 1 to the network address for the first usable address.
4. Subtract 1 from the broadcast address for the last usable address.

Example: `172.16.34.20/16`

| Item | Result |
| --- | --- |
| Network address | 172.16.0.0 |
| Broadcast address | 172.16.255.255 |
| First usable | 172.16.0.1 |
| Last usable | 172.16.255.254 |
| Usable hosts | 65,534 |

An address ending in .0 or .255 is not automatically a network or broadcast address. The prefix determines which bits belong to the host portion.

## 3. Configure IPv4 on a router

Each routed interface connects to a different IP network. Configure an IP address and subnet mask appropriate to the attached network.

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# interface g0/0
R1(config-if)# ip address 192.168.1.254 255.255.255.0
R1(config-if)# description To LAN 1
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface g0/1
R1(config-if)# ip address 172.16.255.254 255.255.0.0
R1(config-if)# description To LAN 2
R1(config-if)# no shutdown
R1(config-if)# end
```

`interface` selects the interface; `ip address` assigns the address and mask; `description` records its purpose; `no shutdown` enables it.

The last usable address is a common gateway choice, but any available usable address in the subnet can be assigned to the router.

## 4. Verify interface status

```cisco
R1# show ip interface brief
```

Example output:

```text
Interface             IP-Address      OK? Method Status  Protocol
GigabitEthernet0/0    192.168.1.254   YES manual up      up
GigabitEthernet0/1    172.16.255.254  YES manual up      up
GigabitEthernet0/2    unassigned      YES unset  administratively down down
```

The **Status** column indicates the Layer 1 status; **Protocol** indicates the Layer 2 line protocol status.

| Status / Protocol | Meaning |
| --- | --- |
| up / up | Physical link and line protocol are operational |
| up / down | Physical link is active, but the line protocol is not |
| down / down | Interface enabled, but physical link is not operational |
| administratively down / down | Interface disabled with shutdown |

In the course, router Ethernet interfaces are disabled by default; switch access ports are enabled by default. Check the actual status rather than assuming.

| Command | Purpose |
| --- | --- |
| `show interfaces g0/0` | Detailed interface information, including prefix, hardware address and counters |
| `show interfaces description` | List interfaces, status and configured descriptions |
| `show running-config` | Verify applied configuration |
| `copy running-config startup-config` | Save the configuration |

## 5. Configure the end hosts

A host needs an IP address and mask matching its LAN. To communicate with other networks, it also needs a **default gateway**, usually the router interface in its own subnet.

| Device | Address | Subnet mask | Default gateway |
| --- | --- | --- | --- |
| PC1 | 192.168.1.1 | 255.255.255.0 | 192.168.1.254 |
| PC2 | 172.16.0.1 | 255.255.0.0 | 172.16.255.254 |

In Packet Tracer, open each PC → Desktop → IP Configuration and set its IPv4 address, subnet mask and default gateway.

First ping the local gateway, then the remote PC:

```text
ping 192.168.1.254
ping 172.16.0.1
```

No static routes are necessary when both networks are directly connected to the same operational router. If the remote ping fails, check both host gateways, masks and router interface states.
