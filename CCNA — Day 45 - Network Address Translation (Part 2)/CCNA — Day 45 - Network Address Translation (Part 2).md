# CCNA — Day 45: Network Address Translation (Part 2)

## Static NAT and Outside-In Connections

A static NAT mapping is permanent and one-to-one. Because the inside local address is always mapped to the same inside global address, an outside host can initiate traffic toward the inside host using that inside global address.

---

## Dynamic NAT

**Dynamic NAT** automatically creates one-to-one mappings between inside local addresses and available inside global addresses as needed.

Two components identify what should be translated and which public addresses may be used:

- an **ACL** identifies the inside traffic to translate
- a **NAT pool** defines the available inside global addresses

If a packet's source address is **permitted** by the ACL, it is translated. If it is **denied** by the ACL, it is not translated; the ACL is being used for traffic identification here, so the packet is not automatically dropped just because the ACL denies it.

```text
Inside local addresses
        |
        | ACL selects traffic
        v
     Dynamic NAT
        |
        | chooses address
        v
NAT pool of inside global addresses
```

Dynamic NAT mappings remain one-to-one while active.

---

## NAT Pool Exhaustion

If all addresses in the NAT pool are already assigned, the pool is **exhausted**.

A new packet that requires translation cannot be given an inside global address, so the router drops it. The host cannot reach the outside network through NAT until an address becomes available.

Dynamic NAT entries time out automatically when unused and can also be cleared manually.

---

## Dynamic NAT Configuration

Mark the inside and outside interfaces:

```text
R1(config)# interface g0/1
R1(config-if)# ip nat inside
R1(config-if)# interface g0/0
R1(config-if)# ip nat outside
```

Identify the inside traffic:

```text
R1(config)# access-list ACL-NUMBER permit SOURCE-IP WILDCARD-MASK
R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255        ! example
```

Create the NAT pool:

```text
R1(config)# ip nat pool POOL-NAME START-IP END-IP {prefix-length PREFIX-LENGTH | netmask SUBNET-MASK}
R1(config)# ip nat pool POOL1 100.0.0.0 100.0.0.255 prefix-length 24    ! example
```

The subnet mask can be supplied instead:

```text
R1(config)# ip nat pool POOL1 100.0.0.0 100.0.0.255 netmask 255.255.255.0
```

Map the ACL to the pool:

```text
R1(config)# ip nat inside source list ACL-NUMBER pool POOL-NAME
R1(config)# ip nat inside source list 1 pool POOL1            ! example
```

Example of pool exhaustion from the lab: the pool had only 2 addresses (100.0.0.1–100.0.0.2). PC1 and PC2 got them, and PC3's pings failed.

Verify with:

```text
R1# show ip nat translations
R1# show ip nat statistics
```

---

## PAT / NAT Overload

**PAT** stands for **Port Address Translation** and is also called **NAT overload**.

PAT translates the IP address and, when necessary, the Layer 4 port number. This allows many inside hosts to share the same public IP address at the same time.

```text
192.168.0.167:54321  ->  100.0.0.1:54321
192.168.0.168:54321  ->  100.0.0.1:54322
```

<br>
The router tracks each flow using the translated address and port number. Because TCP and UDP port numbers are **16 bits**, there are more than 65,000 possible port values.

PAT is highly effective at conserving public IPv4 addresses.

---

## PAT Using a NAT Pool

Configure the inside/outside interfaces and ACL as for dynamic NAT, then create a pool:

```text
R1(config)# ip nat pool POOL1 100.0.0.0 100.0.0.3 prefix-length 24
```

Enable overload when mapping the ACL to the pool:

```text
R1(config)# ip nat inside source list 1 pool POOL1 overload
```

The `overload` keyword allows multiple inside hosts to share inside global addresses by using different port numbers.

---

## PAT Using the Outside Interface Address

PAT can use the router's own outside-interface IP instead of a separate NAT pool.

```text
R1(config)# ip nat inside source list ACL-NUMBER interface INTERFACE-ID overload
R1(config)# ip nat inside source list 1 interface g0/0 overload      ! example
```

Entering a new `ip nat inside source list 1 ...` **replaces** the old statement for that ACL, so you don't need to delete it first. The unused pool stays in the config until you remove it with `no ip nat pool POOL-NAME`.

In `show ip nat translations`, all inside local addresses map to the same inside global (the interface IP). Each flow is told apart by its **protocol and port**.

This is a common design because many inside hosts can share the single public IP address configured on the router's outside interface.

---

## NAT Methods Compared

| Method | Mapping | Public-address efficiency |
| --- | --- | --- |
| **Static NAT** | Manually configured one-to-one | Low |
| **Dynamic NAT** | Dynamically assigned one-to-one | Better, but pool can be exhausted |
| **PAT / NAT overload** | Many inside addresses can share one inside global address using ports | Highest |
