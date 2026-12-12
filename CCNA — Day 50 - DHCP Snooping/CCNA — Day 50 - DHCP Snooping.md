# CCNA — Day 50: DHCP Snooping

## DHCP Snooping

**DHCP snooping** is a switch security feature that filters DHCP messages received on **untrusted ports**.

It affects DHCP traffic only; non-DHCP traffic is not filtered by DHCP snooping.

All switchports are **untrusted by default**.

Typically:

- downlink ports toward clients remain **untrusted**
- uplinks toward a legitimate DHCP server or DHCP relay are configured as **trusted**

```text
DHCP Server/Relay ---- trusted ---- SW ---- untrusted ---- Client
```

## DHCP Attacks

### DHCP Starvation

A **DHCP starvation** attack sends many DHCP Discover messages using spoofed MAC addresses.

The server leases addresses to the fake clients until the DHCP pool is exhausted, denying service to legitimate clients.

### DHCP Poisoning

A rogue DHCP server can respond to clients before the legitimate server and assign malicious settings, such as the attacker's address as the default gateway.

This can create a **man-in-the-middle** position where the attacker can inspect or modify traffic before forwarding it toward the legitimate gateway.

## Decide whether to forward a DHCP message

First check **which port received the message**.

A trusted port forwards DHCP traffic without the snooping checks below.

On an **untrusted port**, the decision depends on the message type.

| Sender | Message | Check on an untrusted port |
| --- | --- | --- |
| Server | OFFER, ACK, NAK | Drop it |
| Client | DISCOVER, REQUEST | Compare the Ethernet source MAC with DHCP CHADDR |
| Client | RELEASE, DECLINE | Check the binding against the receiving interface |

> **Memory aid:** In **DORA**, the server sends **O**ffer and **A**CK. Those replies need to arrive on a trusted port. The same applies to a server NAK.

**CHADDR (Client Hardware Address)** is a field in the DHCP message, separate from the Ethernet header.

For DISCOVER and REQUEST, matching MAC addresses pass this check.

A mismatch causes a drop.

For RELEASE and DECLINE, the notes describe a check against the source IP and receiving interface in the binding table.

## DHCP Snooping Binding Table

When a client successfully leases an IP address, the switch creates a binding entry containing information such as:

- client MAC address
- leased IP address
- lease time
- VLAN
- switch interface

Display the table:

```text
SW1# show ip dhcp snooping binding
```

The table can also be used by other security features such as Dynamic ARP Inspection.

## Configuring DHCP Snooping

SW1 serves clients on G0/1. Legitimate server replies enter through G0/24. Enable snooping globally and on the client VLANs, then trust the **incoming server path**.

```text
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 10,20
SW1(config)# interface g0/24
SW1(config-if)# ip dhcp snooping trust
SW1(config-if)# end
SW1# show ip dhcp snooping
SW1# show ip dhcp snooping binding
```

A Discover from G0/1 can pass while an Offer arriving on that same port is dropped. After a successful lease, look for the PC’s binding, for example `192.168.10.21`, MAC `0011.2233.4455`, VLAN 10, G0/1.

## DHCP Snooping Rate Limiting

Limit the rate of DHCP messages accepted on an interface:

```text
SW1(config-if)# ip dhcp snooping limit rate PACKETS-PER-SECOND
```

If the configured rate is exceeded, the interface is placed in an **err-disabled** state.

Enable automatic errdisable recovery for this cause:

```text
SW1(config)# errdisable recovery cause dhcp-rate-limit
```

Rate limiting can help protect against DHCP starvation attacks.

## DHCP Option 82

**DHCP Option 82** is the **DHCP Relay Agent Information Option**.

It can carry information about the relay, interface, VLAN, and other details related to where the client's request entered the network.

With DHCP snooping enabled, Cisco switches add Option 82 to client DHCP messages by default, even if the switch is not acting as a DHCP relay.

By default, Cisco switches drop DHCP messages containing Option 82 if they are received on an **untrusted** port.

Disable insertion of Option 82:

```text
SW1(config)# no ip dhcp snooping information option
```
