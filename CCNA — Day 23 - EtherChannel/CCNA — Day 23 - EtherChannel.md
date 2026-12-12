# CCNA — Day 23: EtherChannel

## Why EtherChannel Is Used

**EtherChannel** combines multiple physical interfaces into one logical interface.

It is also called a **Port Channel** or **LAG (Link Aggregation Group)**.

A single uplink can become congested when many access-layer hosts send traffic toward a distribution switch.

Simply adding parallel links creates a Layer 2 loop, so STP would normally block the redundant links.

EtherChannel solves both problems by bundling the links together:

```text
ASW1 ==================== DSW1
      4 physical links
        1 EtherChannel
```

STP treats the entire EtherChannel as **one logical interface**, so the physical links can all forward without being individually blocked by STP.

Up to **8 interfaces** can actively forward in one EtherChannel.

LACP can place up to another **8 interfaces in standby**.

## EtherChannel Load Balancing

**Four 1 Gbps links provide 4 Gbps in aggregate.** A single flow normally stays on one member to keep frames in order, so it can use at most 1 Gbps. If one member fails, the three remaining links provide 3 Gbps in aggregate.

The switch can select a member using source, destination or both MAC or IP addresses. With source MAC alone, every flow from the same source MAC takes the same link, even when the destinations differ.

View the current method:

```text
SW1# show etherchannel load-balance
```

Configure the method:

```text
SW1(config)# port-channel load-balance METHOD
```

## EtherChannel Negotiation Methods

| Method | Forms a channel | Doesn’t form a channel |
| --- | --- | --- |
| PAgP | `desirable + desirable` or `desirable + auto` | `auto + auto` |
| LACP | `active + active` or `active + passive` | `passive + passive` |
| Static | `on + on` | `on` with PAgP or LACP |

**PAgP (Port Aggregation Protocol)** is Cisco proprietary.

**LACP (Link Aggregation Control Protocol)** is the IEEE 802.3ad method.

With either negotiation protocol, at least one side must initiate: **desirable** for PAgP or **active** for LACP.

Static mode uses **on** at both ends and doesn’t negotiate.

## Layer 2 EtherChannel Configuration

Bundle two ports with LACP, then configure the logical trunk on each switch.

```text
SW1(config)# interface range g0/1 - 2
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk

SW2(config)# interface range g0/3 - 4
SW2(config-if-range)# channel-group 2 mode passive
SW2(config-if-range)# exit
SW2(config)# interface port-channel 2
SW2(config-if)# switchport mode trunk
```

**`exit`** leaves the physical interface range. Select the Port-Channel to apply trunk settings to the whole bundle. Members on one switch share a group number. The other switch can use its own number.

To specify the protocol explicitly, use `channel-protocol lacp` or `channel-protocol pagp`.

## Member Interface Requirements

Interfaces in the same EtherChannel must have compatible settings, including:

- same speed
- same duplex
- same switchport mode: access or trunk
- for trunks, the same allowed VLANs and native VLAN

An interface with incompatible settings is excluded from the EtherChannel.

## Verification Commands

```text
SW1# show etherchannel summary
Group  Port-channel  Protocol  Ports
1      Po1(SU)       LACP      Gi0/1(P) Gi0/2(P)
```

`S` means Layer 2, `U` means in use. Check **both** members for `P`. A working Port-Channel can still have a missing member.

| Command | What to check |
| --- | --- |
| `show etherchannel summary` | A **P** beside a physical interface means it is bundled |
| `show etherchannel port-channel` | Details of the logical Port-Channel interfaces |
| `show spanning-tree` | STP sees one logical interface rather than individual members |

## Layer 3 EtherChannel

A Layer 3 EtherChannel is a routed logical interface rather than a switchport.

For this separate example, start with unused ports. Convert them to Layer 3 before adding them to the channel.

```text
SW1(config)# interface range g0/1 - 2
SW1(config-if-range)# no switchport
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# ip address 10.0.0.1 255.255.255.252
```

The IP belongs to **Po1**. An operational routed bundle appears as `Po1(RU)`.
