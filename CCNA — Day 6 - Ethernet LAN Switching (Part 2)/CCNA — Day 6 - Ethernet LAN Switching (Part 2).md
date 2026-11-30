# CCNA — Day 6: Ethernet LAN Switching (Part 2)

## Ethernet Frame Size

The **Preamble** and **SFD** are usually not considered part of the Ethernet header.

```text
Destination MAC   6 bytes
Source MAC        6 bytes
Type / Length     2 bytes
FCS               4 bytes
                 --------
Header + trailer 18 bytes
```

The minimum Ethernet frame size is **64 bytes**, measured from the Destination MAC field through the FCS.

```text
64-byte minimum frame
- 18-byte header + trailer
= 46-byte minimum payload
```

<br>
If the encapsulated packet is smaller than **46 bytes**, Ethernet adds **padding** until the payload reaches 46 bytes.

```text
34-byte packet + 12 bytes padding = 46-byte payload
```

---

## ARP

**ARP** stands for **Address Resolution Protocol**.

ARP is used to discover the **Layer 2 MAC address** associated with a known **Layer 3 IPv4 address** on the local network.

ARP uses two messages:

1. **ARP Request** — broadcast to all hosts on the local network
2. **ARP Reply** — unicast back to the host that sent the request

The Ethernet broadcast MAC address is:

```text
FFFF.FFFF.FFFF
```

An ARP packet uses EtherType **0x0806**.

---

## ARP Request and Reply

Suppose PC1 knows PC3's IP address but not its MAC address.

```text
PC1                                      PC3
192.168.1.1                              192.168.1.3
MAC .9D00                                MAC .3900

ARP Request:
"Who has 192.168.1.3?"
Destination MAC = FFFF.FFFF.FFFF
------------------------------->

ARP Reply:
"192.168.1.3 is at MAC .3900"
<-------------------------------
```

<br>
Because the ARP Request is a broadcast, switches flood it through the LAN. The ARP Reply is a unicast frame, so switches can forward it using their MAC address tables once the destination is known.

---

## ARP Table

Devices store learned IP-to-MAC mappings in an **ARP table**.

On Windows, macOS, and Linux:

```text
arp -a
```

On a Cisco device:

```text
show arp
```

An ARP table can contain:

- **dynamic** entries learned through ARP
- **static** entries configured or provided by default

---

## Ping

**Ping** is a network utility used to test reachability to another IP address and measure **round-trip time**.

Ping uses:

- **ICMP Echo Request**
- **ICMP Echo Reply**

```text
ping IP-ADDRESS
```

---

## MAC Address Table Commands

Dynamic MAC addresses age out after **5 minutes of inactivity**. This process is called **aging**.

```text
show mac address-table
```

Displays the switch MAC address table.

```text
clear mac address-table dynamic
```

Clears all dynamically learned MAC addresses.

```text
clear mac address-table dynamic address MAC-ADDRESS
```

Clears a specific dynamic MAC address.

```text
clear mac address-table dynamic interface INTERFACE-ID
```

Clears dynamic MAC addresses learned on a specific interface.
