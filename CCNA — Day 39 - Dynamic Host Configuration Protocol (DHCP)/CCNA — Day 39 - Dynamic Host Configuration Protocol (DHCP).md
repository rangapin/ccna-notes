# Day 39 — Dynamic Host Configuration Protocol (DHCP)

## IPv4 Leases and DORA

**DHCP** provides an IPv4 address, mask and settings such as the gateway, DNS server and lease duration. The client uses **UDP 68** and the server uses **UDP 67**.

| Stage | Purpose | Typical initial delivery |
| --- | --- | --- |
| Discover | Find servers | Client broadcasts from `0.0.0.0` to `255.255.255.255` |
| Offer | Propose an address and options | Server to offered address or broadcast |
| Request | Accept one offer and identify the selected server | Client broadcasts during initial selection |
| Ack | Confirm lease and options | Server to client, by unicast or broadcast |

Common options are **3** default router, **6** DNS server, **51** lease time, **53** message type and **54** server identifier. A client normally attempts renewal before its lease expires. On Windows, `ipconfig /release` relinquishes the lease and `ipconfig /renew` requests or renews one.

## Configure an IOS DHCP Server

```text
R2(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
R2(config)# ip dhcp pool LAN1
R2(dhcp-config)# network 192.168.1.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.1.1
R2(dhcp-config)# dns-server DNS_SERVER_IP
R2(dhcp-config)# lease 7
```

Exclude gateway and statically assigned addresses. Lease syntax is `lease DAYS [HOURS [MINUTES]]` or `lease infinite`.

## Relay or Request a Lease

A **DHCP relay** forwards client broadcasts to a server across a routed boundary. Configure `ip helper-address DHCP_SERVER_IP` on the router interface facing the clients. The relay's gateway address field (**giaddr**) identifies the client subnet so the server can select the correct pool. The server needs a return path to the relay. IOS helper functionality can also forward other UDP broadcasts by default.

To make an IOS interface a client, enter `ip address dhcp` and `no shutdown` on that interface.

Check allocation with `show ip dhcp binding` and capacity with `show ip dhcp pool`. On the client, verify the address, mask, gateway and DNS. If a remotely served client receives no lease, check the helper address, routing and a matching server pool for the client subnet.
