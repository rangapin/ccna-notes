# Day 06 — Ethernet LAN Switching (Part 2)

## 1. Overview

To send traffic to another host in the same LAN, a device needs both its IP address and its MAC address. This lesson explains ARP, ping, Ethernet padding, and commands for inspecting and clearing learned address information.

## 2. Core Concepts

### Ethernet Size and Padding

The **preamble and SFD** accompany every Ethernet transmission but are normally excluded from the Ethernet header and frame-size calculation.

The header contains destination MAC, source MAC, and Type/Length; together with the FCS trailer it totals `18 bytes`. The minimum frame size is `64 bytes`, so the minimum payload is:

```text
64-byte frame - 18-byte header/trailer = 46-byte payload
```

If the payload is shorter, **zero-valued padding bytes** bring it to the minimum. A `34-byte` packet needs `12 bytes` of padding; the Wireshark example's `36-byte` ping needs `10 bytes`.

Two hexadecimal digits represent one byte, so those ten padding bytes appear as twenty hexadecimal zeroes.

### ARP

**ARP** means **Address Resolution Protocol**.

**ARP purpose:** "It is used to discover the Layer 2 address, meaning the MAC address, of a known Layer 3 address, meaning the IP address."

A host can know the destination IP address without knowing the MAC address needed for its Ethernet frame. In this lesson, both devices are on the same LAN.

ARP uses a **request** and a **reply**:

**Broadcast:** "Broadcast means it is sent to all hosts on the network."

**Unicast:** "A unicast frame is sent to only one host, in this case it’s the host that sent the ARP request."

| Message | Delivery | Purpose |
| --- | --- | --- |
| ARP request | Broadcast | Ask which MAC address corresponds to the target IP |
| ARP reply | Unicast | Return that MAC address to the requester |

The Ethernet broadcast destination is `FFFF.FFFF.FFFF`.

### ARP Exchange Within a LAN

PC1 is `192.168.1.1`; PC3 is `192.168.1.3`.

```text
PC1 -- broadcast request --> LAN
      Who has 192.168.1.3?
      Tell 192.168.1.1.

PC1 <-- unicast reply ----- PC3
      192.168.1.3 is at 0c2f.b06a.3900.
```

1. PC1 sends an ARP request with its own source MAC and the broadcast destination MAC.
2. Each switch learns PC1's source MAC and floods the request through its other interfaces.
3. Hosts inspect the requested IP address. PC3 recognizes its own address and replies; the others ignore the request.
4. PC3 already knows PC1's MAC from the request, so its reply is unicast.
5. Switches learn PC3's source MAC and forward the reply toward PC1.
6. PC1 records the IP-to-MAC association in its **ARP table**, then uses it to send the original traffic.

### ARP Table vs MAC Address Table

| Table | Mapping | Purpose |
| --- | --- | --- |
| ARP table | IP address → MAC address | Build the Ethernet frame for the known IP destination |
| Switch MAC address table | MAC address → interface, with VLAN and type | Select the outgoing switch interface |

The Windows ARP output shown contains **Internet address**, **Physical address**, and **Type**. Its dynamic entry was learned through ARP; its static entries were not learned through that request/reply process.

Switch MAC table columns are **VLAN**, **MAC Address**, **Type**, and **Ports**. **VLAN** means **Virtual Local Area Network**; the example uses default VLAN `1`.

Dynamic MAC entries age out after `5 minutes` without traffic from that source. They can also be cleared manually and learned again from later frames.

### Ping and Packet Captures

**Ping:** "It is a network utility that is used to test reachability, for example, to test if two computers can reach each other."

Ping measures **round-trip time** using **ICMP echo requests** and **ICMP echo replies**. In the example, both are unicast.

The Cisco IOS demonstration sends `5` requests of `100 bytes` by default:

- `!` indicates a successful ping.
- `.` indicates a failed ping.
- Output reports the success rate and minimum, average, and maximum round-trip times.

The first request in the demonstration fails while ARP resolves the destination MAC. The next four succeed, giving `80%` success. This is an explanation of the observed result, not a requirement that every first ping fail.

**Wireshark** captures and displays network traffic. The capture shows ARP resolution before the ICMP exchange. **GNS3** runs actual IOS software for the demonstration, while **Packet Tracer** simulates network operation.

## 3. Key Facts & Values

Ethernet Type values identify the encapsulated protocol:

| Protocol | EtherType |
| --- | --- |
| IPv4 | `0x0800` |
| ARP | `0x0806` |
| IPv6 | `0x86DD` |

## 4. Cisco IOS Commands

### Ping and Inspect ARP

```text
PC1# ping 192.168.1.3
PC1# ping 192.168.1.3 size 36
PC1# show arp
```

The transcript uses IOS devices to represent PCs. The first command tests reachability; the second demonstrates padding for a small packet; the last displays the ARP table.

On the computer operating systems discussed, `arp -a` displays the ARP table. It is a host command, not the IOS command shown above.

### Inspect and Clear the MAC Table

```text
SW1# show mac address-table
SW1# clear mac address-table dynamic
SW1# clear mac address-table dynamic address 0c2f.b011.9d00
SW1# clear mac address-table dynamic interface gi0/0
```

- `show mac address-table` displays the table.
- `clear mac address-table dynamic` clears all dynamic entries.
- Adding `address` selects a MAC address.
- Adding `interface` clears entries learned through that interface.

The transcript notes that older IOS versions use `show mac-address-table`, with an additional hyphen.
