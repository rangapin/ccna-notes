# Domain Name System (DNS)

**DNS** resolves names to IP addresses, so users and applications do not need to memorize addresses.

| DNS record | Meaning |
| --- | --- |
| A | Hostname → IPv4 address |
| AAAA | Hostname → IPv6 address |

DNS uses port 53 over both UDP and TCP. Ordinary queries typically use UDP; TCP is used when required, e.g. zone transfers or truncated UDP responses.

The traditional UDP DNS limit is 512 bytes (course answer). Modern EDNS allows larger UDP messages, so messages above 512 bytes do not necessarily use TCP.

## 1. Name resolution

1. A host needs the IP of a name, such as www.example.com.
2. It checks local name information (cache/hosts file).
3. If necessary, it sends a DNS query to its configured resolver.
4. The resolver answers from cache or resolves the name through DNS servers.
5. The host caches the result and connects to the returned IP.

DNS does not establish web connections; it supplies the destination IP.

**Cache:** stores previous answers until their TTL (Time To Live) expires, reducing unnecessary queries. DNS TTL is a cache lifetime, not the IPv4 hop-limit field.

**Hosts file:** manually maps names to IP addresses without consulting DNS. Windows: `C:\Windows\System32\drivers\etc\hosts`; Linux: `/etc/hosts`.

## 2. Client verification

| Windows command | Purpose |
| --- | --- |
| `ipconfig` | Basic IP settings |
| `ipconfig /all` | Detailed IP settings, DNS server |
| `nslookup www.example.com` | Query DNS and show result |
| `ipconfig /displaydns` | Display DNS cache |
| `ipconfig /flushdns` | Clear local DNS cache |
| `ping www.example.com -n 4` | Resolve name and send four pings |

A DNS server can be configured manually or supplied by DHCP.

If IP connectivity works but name resolution fails, check DNS server settings and query the server with nslookup. A failed ping by name is not always a DNS problem (the destination may block ICMP).

## 3. Cisco IOS as a DNS client

```
R1(config)# ip name-server 192.0.2.53
R1(config)# ip domain lookup
R1(config)# ip domain name example.com
```

- `ip name-server`: specifies the DNS resolver's IP address.
- `ip domain lookup`: enables DNS lookups (usually default).
- `ip domain name`: sets the local domain suffix (optional).

Older IOS syntax uses `ip domain-lookup` and `ip domain-name`.

To prevent IOS from resolving a mistyped CLI command as a hostname, use `no ip domain lookup`. This also disables normal router DNS queries.

`show hosts` shows static/cached hostname mappings.

## 4. Cisco IOS as a DNS server

The router can answer DNS queries from LAN clients using static host mappings, and forward unresolved queries upstream.

```
R1(config)# ip dns server
R1(config)# ip host R1 192.168.1.1
R1(config)# ip host PC1 192.168.1.10
R1(config)# ip host PC2 192.168.1.20
R1(config)# ip name-server 192.0.2.53
R1(config)# ip domain lookup
```

The clients use R1's reachable address (192.168.1.1) as their DNS server if this is the intended design. R1's upstream resolver is a different device.

The DNS lab uses an external DNS server rather than necessarily making R1 a server. Configure the specified DNS server on clients and router, and add local mappings with `ip host`. Test with `ping PC1` and a remote hostname. The router must have a route to the external resolver and destination.
