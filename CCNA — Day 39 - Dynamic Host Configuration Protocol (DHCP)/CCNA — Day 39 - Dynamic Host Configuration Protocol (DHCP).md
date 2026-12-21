# Dynamic Host Configuration Protocol (DHCP)

**DHCP** automatically supplies hosts with IPv4 configuration: address, subnet mask, default gateway, DNS server and other options.

DHCP uses UDP port 67 (server) and 68 (client). Leases allow addresses to be reused after expiry.

## 1. DHCP DORA

| Message | Direction | Delivery | Purpose |
| --- | --- | --- | --- |
| Discover | Client → server | Broadcast | Find available servers |
| Offer | Server → client | Broadcast or unicast | Offer an address and settings |
| Request | Client → server | Broadcast (initial exchange) | Select an offer |
| ACK | Server → client | Broadcast or unicast | Confirm lease |

Initial Discover uses source IP 0.0.0.0 and destination 255.255.255.255. Request identifies the selected offer so other servers know it was not chosen.

For later renewals, a client can send a unicast Request to its server instead. A DHCP Release is normally unicast to release an existing lease.

## 2. Configure a Cisco IOS DHCP server

Example: R2 serves two LANs and the transit link where R1 itself is a DHCP client. R1 is the gateway for 192.168.1.0/24; R2 is the gateway for 192.168.2.0/24.

| Pool | Subnet | Gateway | Excluded |
| --- | --- | --- | --- |
| POOL1 | 192.168.1.0/24 | 192.168.1.1 (R1) | .1–.10 |
| POOL2 | 192.168.2.0/24 | 192.168.2.1 (R2) | .1–.10 |
| POOL3 | 203.0.113.0/30 | 203.0.113.1 (R2) | .1 |

Configure on R2:

```
R2(config)# ip dhcp excluded-address 192.168.1.1 192.168.1.10
R2(config)# ip dhcp excluded-address 192.168.2.1 192.168.2.10
R2(config)# ip dhcp excluded-address 203.0.113.1
R2(config)# ip dhcp pool POOL1
R2(dhcp-config)# network 192.168.1.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.1.1
R2(dhcp-config)# dns-server 8.8.8.8
R2(dhcp-config)# domain-name example.com
R2(dhcp-config)# lease 0 5 30
R2(dhcp-config)# exit
R2(config)# ip dhcp pool POOL2
R2(dhcp-config)# network 192.168.2.0 255.255.255.0
R2(dhcp-config)# default-router 192.168.2.1
R2(dhcp-config)# dns-server 8.8.8.8
R2(dhcp-config)# domain-name example.com
R2(dhcp-config)# exit
R2(config)# ip dhcp pool POOL3
R2(dhcp-config)# network 203.0.113.0 255.255.255.252
R2(dhcp-config)# default-router 203.0.113.1
```

| Command | Meaning |
| --- | --- |
| `ip dhcp excluded-address` | Prevents DHCP leasing reserved infrastructure IPs |
| `network` | Subnet for the whole pool, not starting lease address |
| `default-router` | Client's actual gateway IP on that subnet (not necessarily DHCP server) |
| `lease 0 5 30` | Lease lasts 5h 30m (days hours minutes; `lease infinite` also possible) |

Default IOS lease is one day unless configured otherwise. POOL1 can allocate .11–.254 if available. Reserve static infrastructure addresses, not just the gateway. A separate pool is required for every subnet whose clients need DHCP. POOL3 has only one leasable IP, 203.0.113.2, for R1’s upstream interface.

## 3. DHCP relay agent

Routers do not normally forward the initial DHCP broadcast across subnets. A DHCP relay forwards the request to a remote server as unicast.

On R1, assuming its G0/1 faces clients and R2's reachable server address is 203.0.113.1:

```
R1(config)# interface g0/1
R1(config-if)# ip helper-address 203.0.113.1
```

Place the helper on the **client-facing interface** (or SVI), not the interface facing the server.

The relay sets the gateway IP address field (giaddr) to its client-facing subnet address. R2 uses this to select POOL1 and returns the reply to the relay, which delivers it to the client.

- Server needs a pool for the relayed subnet.
- Server and relay need routing in both directions.
- For multiple remote VLANs, add the helper on each client-facing gateway interface requiring DHCP.

A directly connected DHCP server subnet does not require a separate relay. IOS `ip helper-address` also relays certain other UDP broadcasts by default.

## 4. Router as a DHCP client

A router can learn its own interface IPv4 address dynamically (commonly an upstream/ISP link).

```
R1(config)# interface g0/0
R1(config-if)# ip address dhcp
R1(config-if)# no shutdown
```

R1 should obtain 203.0.113.2/30 from POOL3. Without POOL3, R1 cannot obtain this address even if the two LAN pools exist. R2 needs a route back to 192.168.1.0/24 via R1 (203.0.113.2 in this example), and R1 needs a route toward the other LAN through R2. The lab may already provide these routes.

`ip address dhcp` requests an address for R1 itself; `ip helper-address` forwards DHCP messages for other devices.

## 5. Verify and troubleshoot

| Command | Purpose |
| --- | --- |
| `show ip dhcp pool` | Pool size and utilization |
| `show ip dhcp binding` | Leased address/client ID |
| `show ip dhcp conflict` | Conflicting IP addresses |
| `show ip interface g0/1` | Helper address on client-facing interface |
| `show ip interface brief` | DHCP-learned router address and state |
| Windows: `ipconfig /release`, `ipconfig /renew` | Release and request client lease |
| Windows: `ipconfig /all` | Lease, DHCP server, gateway and DNS |

If a client fails to obtain an address, check link/VLAN, matching pool subnet, available addresses, relay location and reachability. If the lease works but remote ping fails, check default gateway and return routes.
