# Day 31 — IPv6 (Part 1)

## IPv6 Address Format

IPv4 uses 32-bit addresses. IPv6 expands the address space to **128 bits**, written as **eight groups of four hexadecimal digits**. Each hex digit represents four bits. For example, `2f` in hex is `0010 1111` in binary.

The IANA coordinates global address space. Regional Internet Registries distribute address blocks through their regions. Use **`2001:db8::/32`** for documentation examples.

## Shorten and Expand an Address

1. Remove leading zeros within each group. A group of all zeros becomes `0`.
2. Replace one run of consecutive zero groups with `::`. Use it at most once. In canonical text, compress the longest run of at least two groups and choose the leftmost run if tied.
3. To expand the address, replace `::` with enough zero groups to reach eight groups, then pad each group to four digits.

```text
Full address    2001:0db8:0000:0000:0000:0000:0000:0001
Without padding 2001:db8:0:0:0:0:0:1
Compressed      2001:db8::1
```

## Find and Subdivide a Prefix

The prefix length counts leading network bits. Keep those bits and zero the rest to find the network prefix.

- **On a group boundary** — `2001:db8:abcd:1234::1/64` belongs to `2001:db8:abcd:1234::/64`.
- **Inside a group** — For `2001:db8:abcd:9abc::1/52`, keep the first hexadecimal digit in group four and zero the rest. The prefix is `2001:db8:abcd:9000::/52`.

Dividing `2001:db8:abcd::/48` into `/64` networks gives **16 subnet bits**, or **65,536 subnets**. The fourth group ranges from `0000` to `ffff`.

## Configure an IPv6 Router Interface

```text
R1(config)# ipv6 unicast-routing
R1(config)# interface g0/0
R1(config-if)# ipv6 address 2001:db8:0:1::1/64
R1(config-if)# no shutdown
R1(config-if)# end
R1# show ipv6 interface brief
```

`ipv6 unicast-routing` enables IPv6 forwarding. Verify the prefix and interface state with `show ipv6 interface g0/0` and the installed routes with `show ipv6 route`.
