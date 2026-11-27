# CCNA — Day 23: EtherChannel

## Why EtherChannel Is Used

**EtherChannel** combines multiple physical interfaces into one logical interface. It is also called a **Port Channel** or **LAG (Link Aggregation Group)**.

A single uplink can become congested when many access-layer hosts send traffic toward a distribution switch. Simply adding parallel links creates a Layer 2 loop, so STP would normally block the redundant links.

EtherChannel solves both problems by bundling the links together:

```text
ASW1 ==================== DSW1
      4 physical links
        1 EtherChannel
```

<br>
STP treats the entire EtherChannel as **one logical interface**, so the physical links can all forward without being individually blocked by STP.

Up to **8 interfaces** can actively forward in one EtherChannel. LACP can place up to another **8 interfaces in standby**.

---

## EtherChannel Load Balancing

EtherChannel does not normally send individual frames of the same conversation over different physical links. It load balances based on **flows** so frames in one flow remain on the same member interface and do not arrive out of order.

Common inputs for the load-balancing calculation include:

- source MAC address
- destination MAC address
- source and destination MAC addresses
- source IP address
- destination IP address
- source and destination IP addresses

The default on the lab's switches was **src-mac**.

View the current method:

```text
SW1# show etherchannel load-balance
```

Configure the method:

```text
SW1(config)# port-channel load-balance METHOD          ! e.g. src-mac, dst-mac, src-dst-mac, src-dst-ip
```

---

## EtherChannel Negotiation Methods

Cisco switches support three configuration methods.

| Method | Type | Modes |
| --- | --- | --- |
| **PAgP** | Cisco proprietary | `desirable`, `auto` |
| **LACP** | IEEE **802.3ad** | `active`, `passive` |
| **Static** | No negotiation protocol | `on` |

### PAgP

**PAgP** stands for **Port Aggregation Protocol**.

```text
desirable + desirable → EtherChannel
desirable + auto      → EtherChannel
auto + auto            → No EtherChannel
```

### LACP

**LACP** stands for **Link Aggregation Control Protocol**.

```text
active + active   → EtherChannel
active + passive  → EtherChannel
passive + passive → No EtherChannel
```

### Static EtherChannel

Static EtherChannel uses `on` mode on both ends.

```text
on + on → EtherChannel
```

`on` does not negotiate and does not form a channel with PAgP or LACP modes.

---

## Layer 2 EtherChannel Configuration

Add interfaces to an EtherChannel:

```text
SW1(config-if)# channel-group GROUP-NUMBER mode {active | passive | desirable | auto | on}
```

Examples:

```text
SW1(config-if)# channel-group 1 mode active
SW1(config-if)# channel-group 1 mode desirable
SW1(config-if)# channel-group 1 mode on
```

The **channel-group number must match among member interfaces on the same switch**, but it does **not** have to match the number on the neighboring switch.

The negotiation protocol can also be specified manually:

```text
SW1(config-if)# channel-protocol lacp
SW1(config-if)# channel-protocol pagp
```

---

## Member Interface Requirements

Interfaces in the same EtherChannel must have compatible settings, including:

- same speed
- same duplex
- same switchport mode: access or trunk
- for trunks, the same allowed VLANs and native VLAN

An interface with incompatible settings is excluded from the EtherChannel.

Configuration applied to the logical **Port-Channel** interface is applied to the EtherChannel as a whole, and copied to the member interfaces. Configure the trunk there:

```text
SW1(config)# interface port-channel GROUP-NUMBER      ! short form: int po1
SW1(config-if)# switchport mode trunk
```

---

## Verification Commands

Display a summary of EtherChannels:

```text
SW1# show etherchannel summary
```

Display information about Port-Channel interfaces:

```text
SW1# show etherchannel port-channel
```

Key flags in `show etherchannel summary`:

| Flag | Meaning |
| --- | --- |
| `S` | Layer 2 (switched) port-channel |
| `R` | Layer 3 (routed) port-channel |
| `U` | Port-channel in use (up) |
| `D` | Down |
| `P` | Member bundled in the port-channel |
| `I` | Stand-alone: configured as a member but not bundled (e.g. the other side isn't configured yet) |

Healthy result: port-channel **`SU`** (Layer 2) or **`RU`** (Layer 3), members **`P`**.

STP also sees the Port-Channel as one interface:

```text
SW1# show spanning-tree
```

---

## Layer 3 EtherChannel

A Layer 3 EtherChannel is a routed logical interface rather than a switchport.

Convert the physical interfaces to Layer 3 interfaces before adding them to the channel:

```text
SW1(config-if)# no switchport
SW1(config-if)# channel-group 1 mode active
```

The resulting `Port-channel` interface can then be configured with Layer 3 settings such as an IP address:

```text
SW1(config)# interface port-channel GROUP-NUMBER
SW1(config-if)# ip address IP-ADDRESS SUBNET-MASK
```
