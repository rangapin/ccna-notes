# CCNA — Day 39: Dynamic Host Configuration Protocol (DHCP)

## The Purpose of DHCP

**DHCP** stands for **Dynamic Host Configuration Protocol**.

DHCP allows hosts to learn IPv4 configuration automatically rather than requiring every device to be configured manually.

A DHCP server can provide settings such as:

- IPv4 address and subnet mask
- default gateway
- DNS server
- domain name
- lease duration

DHCP uses UDP. The server listens on **UDP port 67** and the client uses **UDP port 68**.

---

## Releasing and Renewing an Address

On Windows, release the current DHCP-learned address:

```text
> ipconfig /release
```

This sends a **DHCP Release** message from the client to the server. The Release is **unicast**.

Request DHCP configuration again:

```text
> ipconfig /renew
```

---

## DHCP DORA

A client obtains an address using four main messages, remembered as **DORA**:

```text
Client                                 DHCP Server
  |                                         |
  |---- DHCP Discover --------------------->|  Broadcast
  |<--- DHCP Offer -------------------------|  Broadcast or unicast
  |---- DHCP Request ---------------------->|  Broadcast
  |<--- DHCP Ack ---------------------------|  Broadcast or unicast
  |                                         |
             Address configuration complete
```

### Discover

The client does not yet know the DHCP server, so it sends a **broadcast** Discover message.

### Offer

A DHCP server offers configuration to the client. The Offer can be broadcast or unicast.

### Request

The client broadcasts a Request identifying the offer it wants to accept.

### Ack

The selected server confirms the lease with a DHCP Acknowledgement. The Ack can be broadcast or unicast.

The two messages that are **always broadcast** in DORA are **Discover** and **Request**.

---

## DHCP Relay

Routers do not normally forward Layer 2 broadcasts between subnets. A DHCP server located in another subnet therefore cannot directly receive a client's local broadcast Discover.

A **DHCP relay agent** receives the client's broadcast and forwards it to the configured DHCP server using **unicast**.

```text
Client LAN        Router / Relay          DHCP Server
   |                    |                       |
Broadcast Discover ---->|                       |
                        |---- Unicast --------->|
```

Configure DHCP relay on the interface receiving client broadcasts:

```text
R1(config-if)# ip helper-address ip-address
```

---

## Cisco IOS DHCP Server Configuration

Exclude addresses that should not be leased:

```text
R1(config)# ip dhcp excluded-address low-address high-address
```

Create a DHCP pool:

```text
R1(config)# ip dhcp pool pool-name
```

Configure the client subnet:

```text
R1(dhcp-config)# network ip-address subnet-mask
```

or:

```text
R1(dhcp-config)# network ip-address /prefix-length
```

Configure the DNS server:

```text
R1(dhcp-config)# dns-server ip-address
```

Configure the domain name:

```text
R1(dhcp-config)# domain-name domain-name
```

Configure the default gateway:

```text
R1(dhcp-config)# default-router ip-address
```

Configure the lease:

```text
R1(dhcp-config)# lease days hours minutes
```

or:

```text
R1(dhcp-config)# lease infinite
```

View current DHCP bindings:

```text
R1# show ip dhcp binding
```

---

## Cisco IOS DHCP Client

Configure a router interface to obtain its own IPv4 address through DHCP:

```text
R1(config-if)# ip address dhcp
```
