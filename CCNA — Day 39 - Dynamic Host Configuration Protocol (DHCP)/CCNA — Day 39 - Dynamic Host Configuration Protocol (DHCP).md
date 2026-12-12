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

> **Memory aid:** **DORA alternates speakers** — client Discovers, server Offers, client Requests, server Acknowledges. Server **67**, client **68**.

In this initial exchange, both **client** messages are broadcasts.

The **unicast Release** is a separate operation, not part of DORA.

## DHCP Relay

A new client broadcasts Discover on `192.168.10.0/24`. Its server, `192.0.2.10`, is on another subnet. R1 won’t route the broadcast, so configure a relay **where the Discover arrives**.

```text
R1(config)# interface g0/0
R1(config-if)# ip helper-address 192.0.2.10
```

R1 forwards the request by unicast. It includes its client-facing interface address (`192.168.10.1`) so the server can choose the correct subnet pool and send the reply back to R1.

## Cisco IOS DHCP Server Configuration

On a separate IOS router acting as the server, exclude the addresses reserved for infrastructure.

```text
R2(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.20
R2(config)# ip dhcp pool USERS
R2(dhcp-config)# network 192.168.10.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.10.1
R2(dhcp-config)# dns-server 192.0.2.53
R2(dhcp-config)# domain-name example.com
R2(dhcp-config)# lease 1 0 0
R2(dhcp-config)# end
R2# show ip dhcp binding
```

- **Leasable range** is `.21–.254`. Clients use R1’s `.1` address as their gateway.
- **Lease** uses days, hours and minutes. `1 0 0` means one day. `lease infinite` removes the expiry.
- **Bindings** show which client holds each leased address. The pool also accepts `network 192.168.10.0 /24`.

## Cisco IOS DHCP Client

Configure a router interface to obtain its own IPv4 address through DHCP:

```text
R1(config-if)# ip address dhcp
```
