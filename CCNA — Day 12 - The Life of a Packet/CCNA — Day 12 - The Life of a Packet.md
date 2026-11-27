# CCNA — Day 12: The Life of a Packet

## End-to-End and Per-Link Addresses

In this example, a packet travels `PC1 → SW1 → R1 → R2 → R4 → SW4 → PC4`.

- PC1: `192.168.1.1/24`; gateway `192.168.1.254` on R1.
- PC4: `192.168.4.1/24`; gateway `192.168.4.254` on R4.
- Source and destination IPs identify the original sender and final receiver and stay unchanged during ordinary forwarding here (no NAT).
- Ethernet source and destination MACs identify the transmitting interface and next device on each link. Routers replace the Ethernet header/trailer at each routed hop.
- The whole IPv4 header is not unchanged: routers decrement TTL and update its checksum.
- Layer 2 switches forward frames without substituting their own source/destination MACs. They learn source MAC-to-port entries.

The lesson abbreviates MAC addresses to four hexadecimal digits; real Ethernet MAC addresses contain 12.

## ARP Before Forwarding

ARP resolves a locally reachable IPv4 next hop to its MAC address.

- A host compares destination and local prefixes. For a remote destination, it ARPs for its gateway, not the remote host.
- For a destination **on the same network**, the host ARPs for and sends directly to the destination's MAC. The gateway isn't involved, even though the frame passes through a switch.
- The first pings can time out while ARP completes; later pings succeed.
- A router looks up the final destination IP and ARPs for the selected next hop on its outgoing Ethernet network. On the destination LAN, it ARPs for the destination host itself.
- If a usable ARP entry already exists, no new exchange is needed.
- An ordinary ARP request uses destination MAC `ffff.ffff.ffff`; its sender IP/MAC belong to the outgoing interface, and its target IP identifies the device being resolved.
- The target learns the sender's IP/MAC and sends a unicast ARP reply. ARP sender/target IP fields are not an IPv4 header.
- Switches flood the request within the VLAN, excluding ingress, and learn from request/reply source MACs. Routers do not forward the ARP broadcast to another network.

## Forward Journey

Each router removes the incoming Ethernet header/trailer, selects the longest matching route, updates TTL/checksum, resolves the next-hop MAC if needed, and re-encapsulates for the outgoing link.

Throughout this journey the data packet is `192.168.1.1 → 192.168.4.1`:

| Ethernet link | Source MAC | Destination MAC | ARP target if unknown |
| --- | --- | --- | --- |
| PC1 → R1 (through SW1) | PC1 `1111` | R1 LAN `aaaa` | Gateway `192.168.1.254` |
| R1 → R2 | R1 outgoing `bbbb` | R2 incoming `cccc` | `192.168.12.2` |
| R2 → R4 | R2 outgoing `dddd` | R4 incoming `eeee` | `192.168.24.4` |
| R4 → PC4 (through SW4) | R4 LAN `fffe` | PC4 `4444` | Host `192.168.4.1` |

R1 routes `192.168.4.0/24` via R2; R2 routes it via R4; R4 has a connected route out G0/2. R1's ARP sender IP is `192.168.12.1`; R2's is `192.168.24.2`; R4's is `192.168.4.254`. These ARP addresses differ from the data packet's endpoint IPs.

## Return Journey

With return routes via the same routers, PC4 replies using IPs `192.168.4.1 → 192.168.1.1`; each link's MAC pair reverses. PC4 first sends to gateway MAC `fffe`; R1 receives from R2 MAC `cccc`; SW1 forwards the last frame with source `aaaa`, not its own MAC.

ARP mappings learned during the forward exchanges normally allow the reply without more ARP, provided they remain valid. Return paths depend on routing and need not always follow the forward path.

## Checking MAC Addresses

```text
C:\> ipconfig /all                      ! Windows PC: "Physical Address" = MAC
R1# show interfaces INTERFACE-ID        ! "address is X (bia Y)"
R1(config-if)# mac-address MAC-ADDRESS  ! override the interface's MAC
```

**BIA (burned-in address)** is the MAC assigned by the manufacturer. If you configure `mac-address`, the interface uses that address instead, so the address shown and the BIA differ.
