# Ethernet LAN Switching (Part 2)

To send data over Ethernet, a host needs a destination MAC address as well as a destination IP address. ARP resolves the local MAC address, and ICMP ping tests reachability.

## 1. Ethernet frame size and padding

A standard untagged Ethernet frame is 64–1518 bytes, excluding the preamble and SFD.

| Component | Size |
| --- | --- |
| Ethernet header | 14 bytes |
| Payload | 46–1500 bytes |
| FCS trailer | 4 bytes |

The minimum payload is 46 bytes because 64 − 18 = 46. If the encapsulated data is shorter, Ethernet adds **padding** bytes to reach the minimum frame size.

For example, a 34-byte packet needs 12 bytes of padding.

## 2. Address Resolution Protocol (ARP)

**ARP** discovers the MAC address associated with a known IPv4 address on the local network.

| Message | Delivery | Purpose |
| --- | --- | --- |
| ARP Request | Broadcast | Asks which device owns the target IPv4 address |
| ARP Reply | Normally unicast | Returns that device's MAC address |

A broadcast frame uses the destination MAC address `FFFF.FFFF.FFFF`, so every host in the local broadcast domain can receive it. Only the host that owns the requested address normally replies.

ARP messages use EtherType `0x0806`. They are carried directly in Ethernet frames rather than inside IPv4 packets.

For a remote destination, the host uses ARP to discover its next-hop router's MAC address, not the remote host's MAC.

### ARP table vs MAC address table

| Table | Maintained by | Maps |
| --- | --- | --- |
| ARP table | IPv4-capable hosts and routers | IPv4 address → MAC address |
| MAC address table | Layer 2 switches | VLAN and MAC address → switch port |

ARP entries learned dynamically are cached so a host does not need to repeat the ARP exchange for every packet.

View the ARP table:
- Windows/macOS: `arp -a`.
- Linux: `ip neigh` (or `arp -a` with legacy tools installed).
- Cisco IOS: `show arp`.

## 3. Broadcast domains

A **broadcast domain** is the group of interfaces reached by a Layer 2 broadcast.

Two switches connected in the same VLAN extend the same broadcast domain. A switch floods broadcasts only within the originating VLAN, not into other VLANs. A routed interface is a boundary: a router does not forward the original Ethernet broadcast onto another network.

Unknown unicast frames are also flooded, but their destination MAC is not the broadcast address.

## 4. Ping and the first packet

**Ping** tests IP reachability and measures round-trip time using ICMP (Internet Control Message Protocol).

- ICMP Echo Request: asks the destination to respond.
- ICMP Echo Reply: response from the destination.

Example: PC1 and PC3 are in the same LAN, connected through two switches. Both switches' MAC tables and both PCs' ARP caches start empty.

<!-- DIAGRAM: Optional compact two-switch topology, PC1/PC2 on SW1 and PC3/PC4 on SW2. Show that the switches share one VLAN; avoid separate diagrams for every frame. -->

1. PC1 broadcasts an ARP request for PC3.
2. Both switches learn PC1's source MAC and flood the request. PC2, PC3 and PC4 receive it.
3. PC3 sends a unicast ARP reply. The switches learn PC3's source MAC and forward the reply toward PC1.
4. PC1 sends the ICMP Echo Request using PC3's MAC address. PC3 returns the Echo Reply. Both are now known unicasts.

The first ping may time out while ARP resolution takes place. Subsequent pings should succeed if addressing and connectivity are correct.

## 5. Inspect and clear learned addresses

From privileged EXEC mode on a switch:

```cisco
SW1# show mac address-table
```

The output shows VLAN, MAC address, entry type (dynamic/static) and learned port. A MAC learned through an uplink may belong to a host on another switch.

| Command | Purpose |
| --- | --- |
| `clear mac address-table dynamic` | Clear all dynamic entries |
| `clear mac address-table dynamic address 001a.2b3c.4d5e` | Clear entries for a specific MAC |
| `clear mac address-table dynamic interface f0/1` | Clear dynamic entries on an interface |

Clearing one switch's table does not clear another switch's table or the PCs' ARP caches. New traffic allows the switch to relearn source MAC addresses.

In Packet Tracer, use a PC's Desktop → Command Prompt and run `ping 192.168.1.3`. Simulation mode with ARP and ICMP filters lets you distinguish the broadcasts and unicasts. To make both switches learn all four hosts, use pings crossing the inter-switch link (e.g. PC1 to PC3 and PC2 to PC4). Then inspect and clear the dynamic table on both switches.
