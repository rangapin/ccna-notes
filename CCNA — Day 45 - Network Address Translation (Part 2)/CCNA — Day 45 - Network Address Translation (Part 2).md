# CCNA — Day 45: Network Address Translation (Part 2)

## Static NAT and Outside-In Connections

A static NAT mapping is permanent and one-to-one.

Because the inside local address is always mapped to the same inside global address, an outside host can initiate traffic toward the inside host using that inside global address.

## Dynamic NAT

**Dynamic NAT** automatically creates one-to-one mappings between inside local addresses and available inside global addresses as needed.

| Component | Purpose |
| --- | --- |
| ACL | Selects inside traffic for translation |
| NAT pool | Supplies available inside global addresses |

**Here the ACL selects traffic.

It isn’t an interface filter.**

- **Permit:** select the source for translation.
- **Deny:** skip translation under this rule, not automatically drop the packet.

Each active mapping still requires its own inside global address.

## NAT Pool Exhaustion

If all addresses in the NAT pool are already assigned, the pool is **exhausted**.

A new packet that requires translation cannot be given an inside global address, so the router drops it.

The host cannot reach the outside network through NAT until an address becomes available.

Dynamic NAT entries time out automatically when unused and can also be cleared manually.

## Dynamic NAT Configuration

Mark the inside and outside interfaces:

```text
R1(config)# interface g0/1
R1(config-if)# ip nat inside
R1(config-if)# exit
R1(config)# interface g0/0
R1(config-if)# ip nat outside
R1(config-if)# exit
```

Identify the inside traffic:

```text
R1(config)# access-list 1 permit 192.168.0.0 0.0.0.255
```

Create the pool using **one** of the two equivalent mask formats:

```text
R1(config)# ip nat pool POOL1 100.0.0.0 100.0.0.255 prefix-length 24
```

Alternatively, use the dotted-decimal mask:

```text
R1(config)# ip nat pool POOL1 100.0.0.0 100.0.0.255 netmask 255.255.255.0
```

Connect the two components: **list 1** selects the traffic and **POOL1** supplies the addresses:

```text
R1(config)# ip nat inside source list 1 pool POOL1
```

Verify with:

```text
R1# show ip nat translations
R1# show ip nat statistics
```

## PAT / NAT Overload

**PAT** stands for **Port Address Translation** and is also called **NAT overload**.

PAT translates the IP address and, when necessary, the Layer 4 port number.

This allows many inside hosts to share the same public IP address at the same time.

```text
192.168.0.167:54321  ->  100.0.0.1:54321
192.168.0.168:54321  ->  100.0.0.1:54322
```

Both hosts start with source port **54321**.

The second translation uses **54322**, so the router can distinguish the flows even though they share `100.0.0.1`.

Because TCP and UDP port numbers are **16 bits**, there are more than 65,000 possible port values.

PAT is highly effective at conserving public IPv4 addresses.

## PAT Using a NAT Pool

This is an alternative to the dynamic NAT example, not another step in the same configuration.

Use the same interface roles and ACL, then create the pool:

```text
R1(config)# ip nat pool POOL1 100.0.0.0 100.0.0.3 prefix-length 24
```

Enable overload when mapping the ACL to the pool:

```text
R1(config)# ip nat inside source list 1 pool POOL1 overload
```

The `overload` keyword allows multiple inside hosts to share inside global addresses by using different port numbers.

## PAT Using the Outside Interface Address

PAT can use the router's own outside-interface IP instead of a separate NAT pool.

```text
R1(config)# ip nat inside source list 1 interface g0/0 overload
```

This is a common design because many inside hosts can share the single public IP address configured on the router's outside interface.

## NAT Methods Compared

| Method | Mapping | Public-address efficiency |
| --- | --- | --- |
| **Static NAT** | Manually configured one-to-one | Low |
| **Dynamic NAT** | Dynamically assigned one-to-one | Better, but pool can be exhausted |
| **PAT / NAT overload** | Many inside addresses can share one inside global address using ports | Highest |
