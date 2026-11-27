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

---

## DNS Records

Two important DNS record types are:

| Record | Maps a name to |
| --- | --- |
| **A** | IPv4 address |
| **AAAA** | IPv6 address |
| **CNAME** | Another name (an alias, e.g. `www.jeremysitlab.com` → `jeremysitlab.com`) |

Standard DNS queries and responses normally use **UDP port 53**. **TCP port 53** is used for DNS messages larger than **512 bytes**.

---

## Windows DNS Commands

View basic IP configuration:

```text
> ipconfig
```

View detailed IP configuration, including configured DNS servers:

```text
> ipconfig /all
```

Query DNS:

```text
> nslookup HOSTNAME
```

The result shows the DNS server used and the IP address returned for the requested name.

Limit a Windows ping to a specific number of echo requests:

```text
> ping HOSTNAME -n COUNT
```

---

## DNS Cache

Hosts cache recently learned DNS results to avoid repeating the same lookup every time a name is used.

View the Windows DNS cache:

```text
> ipconfig /displaydns
```

Clear the cache:

```text
> ipconfig /flushdns
```

---

## Hosts File

A host can also maintain a local **hosts file** that manually maps names to IP addresses.

```text
IP address      hostname
192.168.1.10    server1
```

<br>
A locally configured host entry can resolve a name without querying a DNS server.

---

## DNS on Cisco IOS

Configure the router to act as a DNS server:

```text
R1(config)# ip dns server
```

Create a static host-table entry:

```text
R1(config)# ip host HOSTNAME IP-ADDRESS
R1(config)# ip host PC1 192.168.0.1        ! example: R1 can now ping PC1 by name
```

Configure the DNS server that the router should query:

```text
R1(config)# ip name-server DNS-SERVER-IP
R1(config)# ip name-server 1.1.1.1         ! example: Cloudflare (8.8.8.8 = Google)
```

Enable DNS lookups:

```text
R1(config)# ip domain lookup
```

DNS lookup is enabled by default.

Configure the router's domain name:

```text
R1(config)# ip domain name DOMAIN-NAME
```

View the local host table:

```text
R1# show hosts
```

---

## Pinging by Name

When a host pings a name like youtube.com:

1. The host sends a **DNS query** to its DNS server. It goes to the default gateway's MAC, so ARP may be needed first.
2. The DNS response contains the IP address.
3. The host sends the **ICMP** echo to that IP. More ARP may be needed along the path, which is why the first ping can fail.

A ping by name involves **DNS, ARP and ICMP**, not just ICMP.
