# CCNA — Day 38: Domain Name System (DNS)

## The Purpose of DNS

**DNS** stands for **Domain Name System**.

DNS translates human-readable names into IP addresses so users and applications do not need to remember the numerical address of every server.

```text
www.example.com
       ↓ DNS lookup
93.184.216.34
       ↓
Connect to server
```

A host can learn the IP address of its DNS server automatically through **DHCP**.

## DNS Records

Two important DNS record types are:

| Record | Maps a name to |
| --- | --- |
| **A** | IPv4 address |
| **AAAA** | IPv6 address |

Normal queries and replies typically use **UDP port 53**.

DNS also uses **TCP port 53** for larger responses.

**Protocol clarification:** 512 bytes is the original DNS UDP limit, not a universal cutoff when extensions are used.

## Check DNS on Windows

| Command | What it tells you |
| --- | --- |
| `ipconfig` | Basic IP configuration |
| `ipconfig /all` | Detailed configuration, including DNS servers |
| `nslookup HOSTNAME` | Which DNS server answered and which address it returned |
| `ping HOSTNAME -n NUMBER` | Result of sending a specified number of echo requests |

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
