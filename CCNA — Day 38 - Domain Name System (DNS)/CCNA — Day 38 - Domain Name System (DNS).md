# CCNA — Day 38: Domain Name System (DNS)

## The Purpose of DNS

**DNS** stands for **Domain Name System**.

DNS translates human-readable names into IP addresses so users and applications do not need to remember the numerical address of every server.

For example, DNS returns `192.0.2.10` for `web.example.com` in a lab. The browser then opens a separate connection to that address.

A host can learn the IP address of its DNS server automatically through **DHCP**.

## DNS Records

Two important DNS record types are:

| Record | Maps a name to |
| --- | --- |
| **A** | IPv4 address |
| **AAAA** | IPv6 address |

> **Memory aid:** One **A** gives IPv4. Four As (**AAAA**) give IPv6, whose 128-bit address is four times as long.

Normal queries and replies typically use **UDP port 53**.

If a UDP reply is truncated, the client can retry over **TCP port 53**. DNS extensions allow UDP replies larger than the original 512-byte limit.

## Check DNS on Windows

| Command | What it tells you |
| --- | --- |
| `ipconfig` | Basic IP configuration |
| `ipconfig /all` | Detailed configuration, including DNS servers |
| `nslookup HOSTNAME` | Which DNS server answered and which address it returned |
| `ping HOSTNAME -n NUMBER` | Result of sending a specified number of echo requests |

### Separate name resolution from connectivity

| Observation | What it tells you |
| --- | --- |
| `nslookup web.example.com` times out | Check which DNS server the PC uses and whether it can reach that server. |
| The server returns `NXDOMAIN` | The server answered but reports that the name doesn’t exist. Check the spelling and record. |
| `ping web.example.com` prints an IP, then times out | The PC resolved the name. The missing ICMP reply is a separate issue. |

## DNS cache

A cache stores recently learned results so the host doesn’t have to repeat every lookup.

Use `ipconfig /displaydns` to inspect the cache.

Use `ipconfig /flushdns` to clear it.

## Hosts File

A host can also maintain a local **hosts file** that manually maps names to IP addresses.

```text
IP address      hostname
192.168.1.10    server1
```

A locally configured host entry can resolve a name without querying a DNS server.

## DNS on Cisco IOS

**`ip dns server` makes the router a DNS server.**

**`ip name-server` tells the router which DNS server to ask.**

| Global configuration command | Purpose |
| --- | --- |
| `ip dns server` | Answer DNS queries |
| `ip host HOSTNAME IP-ADDRESS` | Add a static name-to-address mapping |
| `ip name-server IP-ADDRESS` | Specify the DNS server to query |
| `ip domain lookup` | Enable lookups (enabled by default) |
| `ip domain name DOMAIN-NAME` | Set the router’s domain name |

Check the local host table with `R1# show hosts`.
