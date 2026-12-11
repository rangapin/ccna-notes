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

EtherChannel does not normally send individual frames of the same conversation over different physical links.

It load balances based on **flows** so frames in one flow remain on the same member interface and do not arrive out of order.

The switch can use MAC addresses or IP addresses to identify flows.

For either address type, it can use the source, the destination or both.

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

Use `channel-group NUMBER mode MODE` on the physical interfaces.

Choose **one** method, not all three.

| Method | Interface command |
| --- | --- |
| LACP | `channel-group 1 mode active` |
| PAgP | `channel-group 1 mode desirable` |
| Static | `channel-group 1 mode on` |

The group number must match across members **on the same switch**.

The neighbouring switch can use a different local number.

To specify the protocol explicitly, use `channel-protocol lacp` or `channel-protocol pagp`.

## Member Interface Requirements

Interfaces in the same EtherChannel must have compatible settings, including:

- same speed
- same duplex
- same switchport mode: access or trunk
- for trunks, the same allowed VLANs and native VLAN

An interface with incompatible settings is excluded from the EtherChannel.

Configuration applied to the logical **Port-Channel** interface is applied to the EtherChannel as a whole.

## Verification Commands

| Command | What to check |
| --- | --- |
| `show etherchannel summary` | A **P** beside a physical interface means it is bundled |
| `show etherchannel port-channel` | Details of the logical Port-Channel interfaces |
| `show spanning-tree` | STP sees one logical interface rather than individual members |

## Layer 3 EtherChannel

A Layer 3 EtherChannel is a routed logical interface rather than a switchport.

Convert the physical interfaces to Layer 3 interfaces before adding them to the channel:

```text
SW1(config-if)# no switchport
SW1(config-if)# channel-group 1 mode active
```

The resulting `Port-channel` interface can then be configured with Layer 3 settings such as an IP address.
