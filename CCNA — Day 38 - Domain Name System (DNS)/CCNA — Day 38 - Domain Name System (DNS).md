# Day 38 — Domain Name System (DNS)

## Names and Records

**DNS** resolves names and other resource records. A client normally sends a query to its configured resolver. The resolver can answer from its cache or query other servers for the result. DNS uses **UDP and TCP port 53**.

| Record | Maps a name to |
| --- | --- |
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Canonical name for an alias |

Cached answers expire according to their **time to live (TTL)**. A local hosts file provides static mappings on that machine. On Windows it is normally at `C:\Windows\System32\drivers\etc\hosts`.

## Check DNS on Windows

| Command | Purpose |
| --- | --- |
| `ipconfig /all` | Check configured DNS servers |
| `nslookup HOSTNAME` | Query DNS directly |
| `ipconfig /displaydns` | Display the Windows resolver cache |
| `ipconfig /flushdns` | Clear that cache |

For a name that fails, compare a DNS query with connectivity to the known IP. A ping by name first needs name resolution, then an ICMP reply.

## Configure an IOS DNS Example

```text
R1(config)# ip dns server
R1(config)# ip host PC1 192.168.0.1
R1(config)# ip name-server UPSTREAM_DNS_IP
R1(config)# ip domain lookup
R1(config)# end
R1# show hosts
```

`ip dns server` lets supported IOS devices answer DNS queries. `ip host` creates a local static mapping. `ip name-server` sets an upstream resolver. DNS lookup is commonly enabled by default in IOS; `no ip domain lookup` disables IOS name lookups.

Point a lab client to R1's reachable address as its DNS server. Query `PC1` for the local mapping and an external name to check upstream resolution.
