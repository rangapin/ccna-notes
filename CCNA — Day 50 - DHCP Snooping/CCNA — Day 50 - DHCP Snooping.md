# CCNA — Day 50: DHCP Snooping

## DHCP Snooping

**DHCP snooping** is a switch security feature that filters DHCP messages received on **untrusted ports**.

It affects DHCP traffic only; non-DHCP traffic is not filtered by DHCP snooping.

All switchports are **untrusted by default**. Typically:

- downlink ports toward clients remain **untrusted**
- uplinks toward a legitimate DHCP server or DHCP relay are configured as **trusted**

```text
DHCP Server/Relay ---- trusted ---- SW ---- untrusted ---- Client
```

---

## DHCP Attacks

### DHCP Starvation

A **DHCP starvation** attack sends many DHCP Discover messages using spoofed MAC addresses. The server leases addresses to the fake clients until the DHCP pool is exhausted, denying service to legitimate clients.

### DHCP Poisoning

A rogue DHCP server can respond to clients before the legitimate server and assign malicious settings, such as the attacker's address as the default gateway.

This can create a **man-in-the-middle** position where the attacker can inspect or modify traffic before forwarding it toward the legitimate gateway.

---

## DHCP Server and Client Messages

| Sent by server | Sent by client |
| --- | --- |
| **OFFER** | **DISCOVER** |
| **ACK** | **REQUEST** |
| **NAK** | **RELEASE** |
|  | **DECLINE** |

---

## DHCP Snooping Processing

A DHCP message received on a **trusted port** is forwarded normally without DHCP snooping inspection.

A DHCP message received on an **untrusted port** is inspected:

### Server messages

Any DHCP server message received on an untrusted port is discarded.

```text
OFFER / ACK / NAK on untrusted port -> DROP
```

### Client DISCOVER / REQUEST

The switch compares:

- the Ethernet frame's **source MAC address**
- the DHCP message's **CHADDR (Client Hardware Address)**

If they match, the message is forwarded. If they do not match, it is discarded.

### Client RELEASE / DECLINE

The switch checks the packet's source IP and receiving interface against the **DHCP snooping binding table**. A mismatch causes the message to be discarded.

---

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

---

## Configuring DHCP Snooping

Enable DHCP snooping globally:

```text
SW1(config)# ip dhcp snooping
```

Enable it for the required VLAN:

```text
SW1(config)# ip dhcp snooping vlan VLAN-ID
```

`ip dhcp snooping` alone doesn't activate snooping. You also need `ip dhcp snooping vlan`.

Configure an interface as trusted:

```text
SW1(config-if)# ip dhcp snooping trust
```

Trust **every uplink toward the DHCP server**, not only the port facing the server itself. In the lab, SW1's port to R1 and SW2's uplink to SW1 were both trusted.

---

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

---

## DHCP Option 82

**DHCP Option 82** is the **DHCP Relay Agent Information Option**. It can carry information about the relay, interface, VLAN, and other details related to where the client's request entered the network.

With DHCP snooping enabled, Cisco switches add Option 82 to client DHCP messages by default, even if the switch is not acting as a DHCP relay.

By default, Cisco switches drop DHCP messages containing Option 82 if they are received on an **untrusted** port.

Disable insertion of Option 82:

```text
SW1(config)# no ip dhcp snooping information option
```

Lab symptom: with two snooping switches, SW2 added Option 82 to PC1's DISCOVER. SW1 received it on an **untrusted** port (SW1's downlink to SW2) and dropped it, with a syslog about an "option82 value on untrusted port". PC1 got no address. The fix was `no ip dhcp snooping information option` on both switches. Use it when the switch isn't acting as a DHCP relay agent.
