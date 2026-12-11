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

DHCP uses UDP.

The server listens on **UDP port 67** and the client uses **UDP port 68**.

## Releasing and Renewing an Address

On Windows, release the current DHCP-learned address:

```text
> ipconfig /release
```

This sends a **DHCP Release** message from the client to the server.

The Release is **unicast**.

Request DHCP configuration again:

```text
> ipconfig /renew
```

## DHCP DORA

**DORA** describes how a client obtains its initial lease.

| Message | Sender | Delivery | Purpose |
| --- | --- | --- | --- |
| **D**iscover | Client | Broadcast | Find a DHCP server |
| **O**ffer | Server | Broadcast or unicast | Offer an address and settings |
| **R**equest | Client | Broadcast | Identify the chosen offer |
| **A**ck | Server | Broadcast or unicast | Confirm the lease |

In this initial exchange, both **client** messages are broadcasts.

The **unicast Release** is a separate operation, not part of DORA.

## DHCP Relay

Routers do not normally forward Layer 2 broadcasts between subnets.

A DHCP server located in another subnet therefore cannot directly receive a client's local broadcast Discover.

A **DHCP relay agent** receives the client's broadcast and forwards it to the configured DHCP server using **unicast**.

```text
Client LAN        Router / Relay          DHCP Server
   |                    |                       |
Broadcast Discover ---->|                       |
                        |---- Unicast --------->|
```

Configure DHCP relay on the interface receiving client broadcasts:

```text
R1(config-if)# ip helper-address IP-ADDRESS
```

## Cisco IOS DHCP Server Configuration

First reserve any addresses that shouldn’t be leased, then create the pool.

```text
R1(config)# ip dhcp excluded-address LOW-ADDRESS HIGH-ADDRESS
R1(config)# ip dhcp pool POOL-NAME
```

The prompt changes to `(dhcp-config)#` because the following settings belong to that pool.

```text
R1(dhcp-config)# network IP-ADDRESS SUBNET-MASK
R1(dhcp-config)# dns-server IP-ADDRESS
R1(dhcp-config)# domain-name DOMAIN-NAME
R1(dhcp-config)# default-router IP-ADDRESS
R1(dhcp-config)# lease DAYS HOURS MINUTES
```

**`network`** defines the client subnet.

**`default-router`** tells clients which gateway to use.

| Alternative pool command | Purpose |
| --- | --- |
| `network IP-ADDRESS /PREFIX-LENGTH` | Specify a prefix length instead of a subnet mask |
| `lease infinite` | Configure a lease without an expiry time |

Check current address bindings with `R1# show ip dhcp binding`.

## Cisco IOS DHCP Client

Configure a router interface to obtain its own IPv4 address through DHCP:

```text
R1(config-if)# ip address dhcp
```
