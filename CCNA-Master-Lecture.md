# CCNA — From One Packet to an Entire Network

The course is not really 63 separate subjects. It is the study of how devices communicate, how networks make that communication possible, and how we keep it reliable, secure and manageable.

This lecture follows one connection from beginning to end. Along the way, we will revisit the concepts behind the CCNA 200-301 v1.1 exam, including the practical distinctions that matter when configuring and troubleshooting Cisco networks.

## 1. Start with a simple problem

Imagine that you arrive at work and connect your laptop to the company's Internal Wi-Fi. You open a web application hosted outside the company.

It seems like one action. In reality, a whole network must cooperate:

- Your laptop must establish a connection to the local network.
- It must obtain an IP address and discover where to send traffic.
- The network must deliver its frames through the correct VLAN.
- Routers must find a path to the remote network.
- Security policies must permit the communication.
- The remote application must receive and respond to the request.
- Network administrators must be able to monitor and troubleshoot every part of that journey.

Here is the example network we will keep returning to:

```text
Laptop — Wi-Fi AP — Access switch — Distribution / gateway — Edge router — Internet — Web server
                                          |
                                    Internal services
```

A wireless LAN controller (WLC) manages the APs and may carry client traffic through tunnels. The distribution layer can contain two redundant multilayer switches, rather than a single gateway.

| Component | Example |
| --- | --- |
| Internal WLAN / VLAN 10 | 192.168.10.64/26 |
| Laptop | 192.168.10.77 |
| Virtual default gateway | 192.168.10.65 |
| Two gateway interfaces | 192.168.10.66 and .67 |
| Guest WLAN / VLAN 20 | 192.168.20.0/24 |
| DHCP/DNS servers in services VLAN 30 | 192.168.30.10 / 192.168.30.53 |
| External web server | 198.51.100.20 |

The public-looking addresses used in this lecture are documentation examples, not real services.

### What each network device actually does

| Device | Main job |
| --- | --- |
| Endpoint | Consumes or provides network services |
| Switch | Connects devices within a Layer 2 network using MAC addresses |
| Router | Moves packets between IP networks |
| Multilayer switch | Performs both switching and routing |
| Access point (AP) | Connects wireless clients to the network |
| Wireless LAN controller | Centrally manages APs and WLAN configuration |
| Firewall | Enforces traffic policy |
| Next-generation firewall / IPS | Adds advanced inspection; an intrusion prevention system can detect and block malicious activity |

The distinction between switch and router is foundational. A switch forwards frames within a broadcast domain. A router forwards packets between networks and normally does not forward Layer 2 broadcasts.

### The physical connection

Before discussing IP addresses, remember that nothing works without a functioning physical link.

Copper Ethernet transmits electrical signals; fiber uses light. Twisted-pair copper commonly supports up to 100 m for standard Ethernet installations. Multimode fiber is generally used for shorter optical links; single-mode fiber supports much longer distances.

A full-duplex link can transmit and receive simultaneously. Half-duplex devices share access to the medium. Old shared Ethernet used CSMA/CD (Carrier Sense Multiple Access with Collision Detection). Modern full-duplex switched Ethernet does not need it.

Power over Ethernet (PoE) delivers electrical power through an Ethernet cable, for example to an AP or IP phone. IEEE 802.3af, 802.3at and 802.3bt provide progressively higher power capabilities.

When a cable is connected but communication fails, start with:

```text
show interfaces status
show interfaces g0/1
show ip interface brief
```

An administratively down interface needs enabling; an interface showing down/down normally has a physical-link problem. An up/down interface has a physical signal but a line-protocol issue. CRC/FCS errors suggest corruption, cabling or another physical problem; late collisions can suggest a duplex mismatch on legacy half-duplex links. Check negotiated speed and duplex at both ends.

### Understand the layers, rather than memorize a stack

The **OSI model** describes seven layers; the practical five-layer TCP/IP teaching model groups the upper three OSI layers into Application.

| OSI layer | Job | Typical technology or PDU |
| --- | --- | --- |
| 7 Application | Network services to applications | HTTP, DNS, DHCP |
| 6 Presentation | Representation, encoding, encryption | Data formats, cryptographic functions |
| 5 Session | Manage application dialogs | Sessions |
| 4 Transport | Process-to-process communication | TCP segment / UDP datagram |
| 3 Network | Addressing and routing between networks | IP packet |
| 2 Data link | Local-link delivery | Ethernet frame, MAC |
| 1 Physical | Send signals over the medium | Bits |

When your browser sends something, the data goes down through the stack. Transport adds port numbers; IP adds source and destination IP addresses; Ethernet adds MAC addresses and a trailer. The receiving end removes these headers in reverse order.

Why have both MAC and IP addresses?

**IP identifies the logical destination across networks. The destination MAC identifies the intended receiver on the local Ethernet link.** A TCP or UDP port identifies the application endpoint.

At each routed hop, the router removes the incoming Layer 2 frame and constructs a new frame appropriate to the outgoing link. The end-to-end IP addresses normally remain unchanged, except for mechanisms such as NAT. The TTL (Time To Live) decreases at each IPv4 router, and the IPv4 header checksum is updated.

A switch transporting the frame within a VLAN does not perform that routed rewrite.

## 2. Connect the laptop to the network

Before the laptop can communicate with the web server, it must join Wi-Fi.

Unlike full-duplex Ethernet, Wi-Fi normally shares its radio channel in half-duplex. Devices use **CSMA/CA** (Carrier Sense Multiple Access with Collision Avoidance): listen, wait if busy, use random backoff, and acknowledge received transmissions. RTS/CTS can help prevent collisions between devices that cannot hear each other.

### Wireless coverage and identity

Wi-Fi uses IEEE 802.11. The radio frequency determines how quickly radio waves oscillate; amplitude relates to signal strength, and wavelength is inversely related to frequency.

| Band | What matters |
| --- | --- |
| 2.4 GHz | More range and wall penetration, but more interference |
| 5 GHz | More available non-overlapping channels, generally shorter coverage |
| 6 GHz | More spectrum for compatible equipment, e.g. Wi-Fi 6E |

Use channels **1, 6 and 11** as the conventional non-overlapping 2.4 GHz plan. With 5 GHz, many 20 MHz channels do not overlap; wider channel bonding and regulatory restrictions still matter.

802.11b is associated with 11 Mbps at 2.4 GHz; 802.11a/g with 54 Mbps (5/2.4 GHz respectively); Wi-Fi 4 is 802.11n, Wi-Fi 5 is ac, and Wi-Fi 6 is ax. These are PHY standards, not guaranteed application throughput.

| Term | Meaning |
| --- | --- |
| SSID | Visible wireless network name, e.g. Internal |
| BSSID | Identifies a specific basic service set, normally using a MAC address |
| BSS | One AP and its associated clients |
| ESS | Multiple connected BSSs sharing an SSID, allowing roaming |
| IBSS | Ad hoc network without an AP |
| MBSS | Mesh network using wireless AP-to-AP links |

The laptop can listen to beacon frames (passive scanning) or send probe requests (active scanning). It authenticates and associates with an AP. Association is not the same thing as successful WPA key establishment or obtaining an IP address.

802.11 uses management frames (beacon, probe, association), control frames (RTS, CTS, ACK) and data frames. Wireless frame addresses account for the relationship between the wireless station, AP and distribution system; an Ethernet frame usually needs only two MAC addresses.

### Who manages the access points?

A single home AP may be autonomous. In an enterprise, configuring every AP individually would make consistency difficult.

| Architecture | Management | Client traffic |
| --- | --- | --- |
| Autonomous | Individually on each AP | Normally switched locally |
| Lightweight / split-MAC | Central WLC | Normally tunneled to WLC in Local mode |
| Cloud-managed | Central cloud dashboard | Often locally switched |

In a split-MAC design, **CAPWAP** connects the lightweight AP to the controller: UDP 5246 for control (protected with DTLS) and UDP 5247 for data (not encrypted by default in the course architecture).

Local mode serves clients and normally central-switches traffic. FlexConnect can switch client traffic locally at a branch. Monitor and Sniffer modes are used for monitoring or capture, Rogue Detector uses wired observations, SE-Connect performs spectrum analysis, and Bridge/Mesh provides wireless backhaul.

An AP central-switching client traffic typically connects to an access port in the management VLAN. The controller's distribution-system connection is typically a trunk carrying client VLANs, potentially through a static link aggregation group (LAG) on the AireOS platform used in the course. Autonomous or locally switching APs may use trunks for multiple WLANs.

### Wireless security and the WLAN configuration

Authentication establishes identity, encryption protects confidentiality, and message integrity detects modification.

| Technology | What to remember |
| --- | --- |
| WEP | Obsolete, insecure RC4-based encryption |
| WPA | Transitional TKIP-based security |
| WPA2 | AES-CCMP commonly used |
| WPA3 | SAE for Personal mode; protected management frames and modern AES cipher suites |

WPA2-Personal uses a pre-shared key (PSK). WPA3-Personal uses SAE (Simultaneous Authentication of Equals), resisting offline password guessing from captured handshakes. Enterprise mode uses 802.1X/EAP and commonly RADIUS with individualized credentials. In 802.1X, the laptop is the supplicant, the AP/WLC is the authenticator, and the RADIUS server validates credentials. EAP-TLS uses certificates on both sides; PEAP commonly uses a server certificate and a password inside a protected tunnel.

In the course AireOS WLC, configuring the Internal WLAN means:

1. Create a dynamic interface for VLAN 10.
2. Assign its IP/mask, gateway and DHCP server.
3. Create and enable a WLAN with the Internal SSID.
4. Map it to the dynamic interface for VLAN 10.
5. Under Layer 2 security, enable WPA2 with AES and select PSK rather than 802.1X if using Personal mode.
6. Apply and verify that the client joins and receives the appropriate address.

The WLAN ID is independent of the VLAN ID. A management interface is used to reach the WLC and for CAPWAP; a service port is used for out-of-band management; a dynamic interface maps a WLAN to a wired VLAN. A redundancy port connects a high-availability peer. A virtual interface serves internal controller functions.

The QoS profiles are Platinum (voice), Gold (video), Silver (best effort) and Bronze (background). A CPU ACL restricts traffic addressed to the WLC itself, not normal client traffic passing through it.

If the laptop associates but receives no IP address, don't assume the wireless password is wrong. The failure could be the WLAN-to-VLAN mapping, the WLC's trunk or DHCP.

## 3. Follow the first Ethernet frame

Whether a frame originates from a wired PC or reaches the wired network through a WLC, switches forward it using Ethernet MAC addresses.

A standard Ethernet frame contains a destination MAC (6 bytes), source MAC (6), EtherType/length (2), a payload and a Frame Check Sequence (FCS, 4 bytes). A standard untagged frame is 64–1518 bytes from destination MAC through FCS. Short payloads are padded to satisfy the minimum. An 802.1Q tag adds 4 bytes.

A switch has one fundamental forwarding algorithm:

| Received frame | Switch action |
| --- | --- |
| Any valid incoming frame | Learn its source MAC on the ingress port in that VLAN |
| Known unicast destination | Forward toward the recorded destination port |
| Unknown unicast destination | Flood within the VLAN, except the ingress port |
| Broadcast destination | Flood within the VLAN, except the ingress port |

The switch learns by looking at the **source**, but forwards by looking at the **destination**. These two operations are not the same.

The broadcast MAC is FF:FF:FF:FF:FF:FF (Cisco notation FFFF.FFFF.FFFF). A switch does not normally flood it into another VLAN. Unknown unicast flooding also does not change the destination MAC into a broadcast address.

Learned MAC table entries age out (commonly 300 seconds by default on Cisco switches), so the first frame after a long idle period might be flooded while subsequent frames are forwarded directly.

### Collision and broadcast domains

A collision domain is where simultaneous transmissions could collide on shared or half-duplex Ethernet. A broadcast domain is the area over which a Layer 2 broadcast can be flooded.

| Device | Collision domains | Broadcast domains |
| --- | --- | --- |
| Hub | One shared | One shared |
| Switch | Separate per port; full duplex avoids collisions | One per VLAN |
| Router | Separate per routed interface | Separate per routed interface |

Adding a switch does not by itself create a new broadcast domain. Creating a VLAN does; routing between VLANs requires a Layer 3 device.

### VLANs and trunks

The company does not want visitors to be in the same Layer 2 network as employees. VLAN 10 is Internal, VLAN 20 is Guest and VLAN 30 is Services.

An **access port** carries traffic for one normal data VLAN. End hosts normally send and receive untagged Ethernet frames. A **trunk** carries multiple VLANs between network devices using 802.1Q tags. The native VLAN is untagged by default on an 802.1Q trunk.

Example access port:

```text
SW1(config)# vlan 10
SW1(config-vlan)# name Internal
SW1(config-vlan)# exit
SW1(config)# interface f0/1
SW1(config-if)# switchport mode access
SW1(config-if)# switchport access vlan 10
```

Assuming VLANs 10, 20, 30 and 99 already exist on both switches, configure each end of the trunk:

```text
SW1(config)# interface g0/1
SW1(config-if)# switchport mode trunk
SW1(config-if)# switchport trunk native vlan 99
SW1(config-if)# switchport trunk allowed vlan 10,20,30,99

SW2(config)# interface g0/1
SW2(config-if)# switchport mode trunk
SW2(config-if)# switchport trunk native vlan 99
SW2(config-if)# switchport trunk allowed vlan 10,20,30,99
```

The native VLAN must agree at both ends. The allowed list must include every VLAN that needs to traverse the link. Creating a VLAN on one switch does not automatically create it on another.

`show vlan brief` verifies access membership; `show interfaces trunk` verifies operational trunks, allowed VLANs and native VLAN. `show mac address-table` verifies learned MAC addresses and their VLANs.

Dynamic Trunking Protocol (DTP) can negotiate Cisco trunks: dynamic desirable actively negotiates, dynamic auto waits. Auto + auto does not trunk. A statically configured trunk with `switchport nonegotiate` avoids DTP negotiations. VTP (VLAN Trunking Protocol) distributes VLAN information within a domain, not trunk negotiation. Server/client modes synchronize; transparent mode maintains its own VLANs. A reused VTP v1/v2 switch with an unsuitable high revision can overwrite a domain's database, so sanitize it before connection. VTP is useful background, not a substitute for checking actual VLAN membership.

A voice VLAN lets an access port carry a PC's untagged data traffic and an IP phone's tagged voice traffic. The command `switchport voice vlan 50` configures the voice VLAN separately from the data VLAN.

### Why redundant switch links cannot all forward freely

The company has two distribution switches so that one failure does not disconnect everyone. Without loop protection, an Ethernet broadcast could circulate forever because Ethernet has no TTL equivalent.

Spanning Tree Protocol (STP) creates a loop-free active topology by blocking redundant Layer 2 paths.

The election follows a clear order:

1. Elect the root bridge: lowest Bridge ID (priority, VLAN system ID, MAC).
2. Each non-root switch chooses its root port, the best path toward the root.
3. On each segment, elect the designated port with the best path toward the root.
4. Other redundant ports stay non-forwarding.

Once the root is known, lower wins for STP: lower root path cost, then lower upstream Bridge ID, then upstream port ID (with local port ID as a final tie-break when needed). The root has no root port; its ordinary links are designated.

Default short path costs are 100 for 10 Mbps, 19 for 100 Mbps, 4 for 1 Gbps and 2 for 10 Gbps. RSTP also supports long path costs. Do not mix the cost scales when interpreting an exam diagram.

Classic STP progresses through Blocking, Listening, Learning and Forwarding (plus Disabled). Listening does not learn MAC addresses; Learning learns but does not forward user traffic. Rapid STP (RSTP) consolidates the early states into Discarding and adds rapid convergence through alternate ports, edge ports and proposal/agreement on point-to-point links.

Cisco Rapid PVST+ runs a rapid STP instance per VLAN. One switch can be the root for VLAN 10 and another for VLAN 20.

```text
DSW1(config)# spanning-tree mode rapid-pvst
DSW1(config)# spanning-tree vlan 10 root primary
DSW1(config)# spanning-tree vlan 20 root secondary
```

What makes the guard features easy to remember is the event they respond to:

| Feature | Trigger | Result |
| --- | --- | --- |
| PortFast | Endpoint link comes up | Forward immediately; STP is still active |
| BPDU Guard | Any received BPDU | Err-disable protected port |
| Root Guard | Superior BPDU | Root-inconsistent until superior BPDUs stop |
| Loop Guard | Expected BPDUs disappear | Loop-inconsistent, preventing unsafe forwarding |
| BPDU Filter | Configured BPDU suppression | Global edge-port behavior differs from interface-level suppression |

An interface-level BPDU Filter suppresses sending and processing BPDUs, effectively disabling STP on the port. Global PortFast BPDU Filter allows normal STP to resume if a BPDU arrives.

Typical endpoint protection:

```text
SW1(config-if)# spanning-tree portfast
SW1(config-if)# spanning-tree bpduguard enable
```

Check `show spanning-tree vlan 10`, `show spanning-tree inconsistentports` and `show interfaces status` before assuming a blocked or err-disabled port is broken.

### What if we actually want to use both parallel links?

EtherChannel bundles compatible physical links into one logical Port-channel. STP sees one logical Layer 2 path. Two 1 Gbps links offer up to 2 Gbps aggregate per direction, but one flow normally hashes to a single member rather than using both simultaneously.

| Protocol | Initiates | Waits | Valid combinations |
| --- | --- | --- | --- |
| LACP (standard) | active | passive | active/active, active/passive |
| PAgP (Cisco) | desirable | auto | desirable/desirable, desirable/auto |
| Static | on | — | on/on |

Passive + passive and auto + auto don't form a bundle. Group numbers are locally significant.

```text
SW1(config)# interface range g0/1 - 2
SW1(config-if-range)# channel-group 1 mode active
SW1(config-if-range)# exit
SW1(config)# interface port-channel 1
SW1(config-if)# switchport mode trunk
```

Configure compatible members and the peer (active or passive). Speed, duplex, trunk mode, native VLAN and allowed VLANs must agree. On a Layer 3 EtherChannel, convert members to routed ports with `no switchport` and place the IP address on the Port-channel rather than on individual members.

Verify with `show etherchannel summary`: Po1(SU) is Layer 2 and in use; Po1(RU) is routed and in use. Each intended member should have the P (bundled) flag. A working Port-channel may still have missing members.

The local switching infrastructure is now ready. But the laptop still needs an IP identity before it can communicate outside its own network.

## 4. Give the laptop an identity: addressing and DHCP

An IP address is not just a device number. Its prefix tells the device which destinations are local and which require a router.

The laptop is assigned 192.168.10.77/26. The /26 prefix means that 26 of the 32 IPv4 bits identify the network, leaving 6 host bits.

| Calculation | Result |
| --- | --- |
| Mask | 255.255.255.192 |
| Block size | 256 − 192 = 64 |
| Network boundaries in final octet | 0, 64, 128, 192 |
| Network address | 192.168.10.64 |
| Broadcast address | 192.168.10.127 |
| Usable range | 192.168.10.65–126 |
| Usable hosts | 2⁶ − 2 = 62 |

The laptop can send directly to any ordinary host within that subnet. To communicate with the DNS server at 192.168.30.53, it must send through its default gateway.

### Subnetting without memorizing hundreds of ranges

IPv4 subnetting has three basic operations:

- To find capacity: 2 raised to the number of host bits, minus 2 for ordinary subnets. /31 point-to-point links and /32 host routes are special cases.
- To find the subnet containing an IP: locate the interesting octet, calculate the block size (256 − mask octet), and round the address octet down to a block boundary.
- To split a parent network into smaller equal subnets: borrow n additional prefix bits to obtain 2ⁿ subnets.

| Prefix | Mask's final octet (for /24–/32) | Block size | Ordinary usable hosts |
| --- | ---: | ---: | ---: |
| /25 | 128 | 128 | 126 |
| /26 | 192 | 64 | 62 |
| /27 | 224 | 32 | 30 |
| /28 | 240 | 16 | 14 |
| /29 | 248 | 8 | 6 |
| /30 | 252 | 4 | 2 |

The same approach applies across octets. For 172.16.189.12/21, the mask is 255.255.248.0 and the interesting octet is the third. Its block size is 8. The network is 172.16.184.0, broadcast 172.16.191.255, and the usable range is 172.16.184.1–172.16.191.254.

For Variable Length Subnet Masks (VLSM), allocate the largest subnet first. If you have 192.168.50.0/24 and need 100, 50 and 20 hosts, allocate .0/25, .128/26, then .192/27. Prefixes must begin at their correct boundaries and cannot overlap.

Historically, addresses used fixed Classes A (/8), B (/16) and C (/24). CIDR allows variable prefix lengths. Modern routing uses prefixes rather than assuming a classful mask.

The IPv4 private ranges are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. They are not globally routed on the public Internet. 169.254.0.0/16 is link-local addressing (a common sign of failed DHCP on Windows), and 127.0.0.0/8 is loopback.

### How did the laptop obtain its address?

The DHCP (Dynamic Host Configuration Protocol) server is on the services subnet. The client begins without a usable IPv4 address, so it cannot simply send an ordinary unicast application request to that server.

DHCP's initial process is DORA:

| Message | Meaning |
| --- | --- |
| Discover | Client searches for available DHCP servers |
| Offer | Server proposes an address and configuration |
| Request | Client requests the selected offer |
| Acknowledgment (ACK) | Server confirms the lease |

DHCP uses UDP client port 68 and server port 67. Initial messages use broadcasts; later messages can use unicast, depending on the state and flags.

The options tell the laptop more than its IP address: subnet mask, default gateway, DNS servers, lease duration and other settings.

A router normally will not forward the initial broadcast from VLAN 10 to VLAN 30. A DHCP relay on the gateway SVI receives the broadcast and relays it toward the DHCP server, identifying the client subnet so the correct pool can be selected.

```text
DSW1(config)# interface vlan 10
DSW1(config-if)# ip helper-address 192.168.30.10
```

Configure the relay on the appropriate gateway interfaces in the redundant design. The helper is placed on the interface **receiving the client broadcast**, not the server-facing interface.

If the DHCP server were a Cisco IOS router instead, a pool for Internal could look like this:

```text
R1(config)# ip dhcp excluded-address 192.168.10.65 192.168.10.69
R1(config)# ip dhcp pool INTERNAL
R1(dhcp-config)# network 192.168.10.64 255.255.255.192
R1(dhcp-config)# default-router 192.168.10.65
R1(dhcp-config)# dns-server 192.168.30.53
```

Exclusions prevent the DHCP server leasing infrastructure addresses, including the virtual gateway and the two physical gateways. The router can also run as a DHCP client with `ip address dhcp` on an interface.

If leasing fails, use `show ip dhcp binding` and `show ip dhcp pool` on the router/server, inspect the relay and return path, and verify trunk VLANs. On Windows check `ipconfig /all`, on Linux `ip addr` and `ip route`, and on macOS `ifconfig` and `route -n get default`. Renew the lease only after fixing the underlying issue.

## 5. Find the next hop, then route the packet

The laptop wants to contact the DNS server at 192.168.30.53. It applies its subnet mask and discovers that the destination does not belong to 192.168.10.64/26.

It knows the gateway's IP address (.65) from DHCP, but does not yet know the MAC address needed for the Ethernet frame.

### ARP: the link between IP and MAC

ARP (Address Resolution Protocol) resolves an IPv4 address to a MAC address on the local link.

The laptop sends a broadcast Ethernet frame asking who owns 192.168.10.65. The gateway replies, normally using unicast. The laptop saves the mapping in its ARP cache.

A switch forwards this broadcast within VLAN 10 and learns the laptop's source MAC. The gateway's reply lets the switch learn the gateway's MAC. Two separate tables are being populated:

| Table | Mapping | Typical command |
| --- | --- | --- |
| MAC address table | MAC + VLAN → switch port | `show mac address-table` |
| ARP table | IPv4 address → local-link MAC | `show ip arp` or `arp -a` |
| Routing table | IP prefix → next hop/exit interface | `show ip route` |

If the laptop sends traffic to a remote server, it does **not** ARP for that server. It ARPs for its own next hop. The remote server's MAC is not meaningful on the laptop's local link.

An initial ping may time out while ARP resolution takes place. A repeated failure, however, requires investigation.

### Inter-VLAN routing

A trunk carries frames from multiple VLANs, but cannot move one VLAN's traffic into another VLAN by itself.

With router-on-a-stick (ROAS), a router has one physical trunk and several logical subinterfaces:

```text
R1(config)# interface g0/0
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# interface g0/0.10
R1(config-subif)# encapsulation dot1q 10
R1(config-subif)# ip address 192.168.10.65 255.255.255.192
```

The neighboring switch port must be a trunk. The router needs a separate subinterface for each routed VLAN, with its own address. A native VLAN subinterface requires the `native` keyword on the corresponding encapsulation command when configured for untagged traffic.

Our enterprise instead uses a multilayer switch with Switch Virtual Interfaces (SVIs):

```text
DSW1(config)# ip routing
DSW1(config)# interface vlan 10
DSW1(config-if)# ip address 192.168.10.66 255.255.255.192
DSW1(config-if)# no shutdown
```

The VLAN must exist and normally needs at least one active Layer 2 member or trunk carrying it for the SVI line protocol to become up. Configure an SVI for each routed VLAN. On an ordinary Layer 2 switch, a management SVI allows management traffic; `ip default-gateway` specifies its gateway, rather than enabling inter-VLAN routing.

ROAS is an alternative example, not another gateway to configure alongside our redundant multilayer switches.

### The gateway must survive a failure

If a laptop's gateway is .66 and that switch fails, the laptop cannot simply assume .67 is the replacement. It needs a stable first hop.

A First Hop Redundancy Protocol (FHRP) provides a virtual IP and MAC shared by redundant gateways.

| Protocol | Roles | Main distinction |
| --- | --- | --- |
| HSRP | Active / standby | Cisco, active gateway by default |
| VRRP | Master / backup | Industry standard |
| GLBP | AVG / AVF | Cisco gateway load balancing |

With HSRP, both switches have their own physical IP and share the virtual gateway 192.168.10.65.

```text
DSW1(config)# interface vlan 10
DSW1(config-if)# standby version 2
DSW1(config-if)# standby 10 ip 192.168.10.65
DSW1(config-if)# standby 10 priority 110
DSW1(config-if)# standby 10 preempt
```

DSW2 uses the same group, version and virtual IP with its own physical address and lower priority. Default HSRP priority is 100; higher wins. Preemption lets a recovered higher-priority router reclaim the active role; it is disabled by default for HSRP.

HSRP default timers are 3-second hello and 10-second hold. HSRPv1 multicast is 224.0.0.2; HSRPv2 uses 224.0.0.102. `show standby brief` reveals active and standby roles.

STP and HSRP solve different problems. STP selects a loop-free **Layer 2 topology**; HSRP selects the active **Layer 3 gateway**. Make DSW1 root and active gateway for VLAN 10, and DSW2 root and active gateway for VLAN 20, to avoid unnecessary transit over their interconnection.

### Read the routing table properly

The gateway receives the laptop's frame, removes Ethernet information and looks at the destination IP in the packet. Its routing table determines where it goes next.

```text
C    192.168.10.64/26 is directly connected, Vlan10
L    192.168.10.66/32 is directly connected, Vlan10
O    192.168.30.0/24 [110/20] via 10.0.12.2, GigabitEthernet1/0/1
S*   0.0.0.0/0 [1/0] via 10.0.99.2
```

These are illustrative entries from a routed distribution device. C is connected, L is the device's own interface address, O is OSPF, and S* is a candidate default static route. In [110/20], 110 is administrative distance and 20 is the routing metric.

There are three different comparisons, and this is crucial:

1. **Longest prefix match** determines which installed routing-table entry matches the destination most specifically.
2. **Administrative distance (AD)** compares competing route sources for the same prefix before installation.
3. **Metric** compares candidate paths within a routing protocol.

If an OSPF /24 and a static /16 are both installed, a destination matching the /24 uses that /24 despite OSPF's higher AD. The /16 remains available for other destinations.

| Route source | Default Cisco AD |
| --- | ---: |
| Connected / local | 0 |
| Static | 1 |
| External BGP | 20 |
| Internal EIGRP | 90 |
| OSPF | 110 |
| IS-IS | 115 |
| RIP | 120 |
| External EIGRP | 170 |
| Internal BGP | 200 |
| Unusable | 255 |

AD is not a path cost. OSPF calculates cost; RIP counts hops; EIGRP uses bandwidth and delay by default. When equal-cost paths are installed, ECMP (Equal-Cost Multipath) can distribute flows.

### Static routes: tell the router explicitly

```text
R1(config)# ip route 192.168.30.0 255.255.255.0 10.0.12.2
R1(config)# ip route 192.168.30.53 255.255.255.255 10.0.12.2
R1(config)# ip route 0.0.0.0 0.0.0.0 10.0.99.2
```

The first is a network route, the second a host route, and the third a default route. A next-hop route requires that the next-hop IP is reachable. A fully specified static route includes both the exit interface and next hop. On Ethernet, specifying only an exit interface can lead to undesirable ARP behavior.

A floating static route is configured with a higher AD than the primary route, for example:

```text
R1(config)# ip route 192.168.30.0 255.255.255.0 10.0.13.2 120
```

This can back up an OSPF route (AD 110) to the same prefix. A route on R1 alone is not enough. The remote network must also know how to reach the original source for the response.

## 6. Let routers discover paths automatically

As networks become larger, manual static routes become difficult to maintain. Dynamic routing protocols exchange reachability information and react to failures.

An autonomous system (AS) is a network or group of networks under common routing administration. Interior Gateway Protocols (IGPs) work within an AS. BGP is the main inter-AS protocol.

| Protocol | Category | Metric or choice mechanism |
| --- | --- | --- |
| RIP | Distance vector | Hop count, maximum 15 usable hops |
| EIGRP | Advanced distance vector | Bandwidth and delay by default |
| OSPF | Link state | Cost |
| IS-IS | Link state | Cost |
| BGP | Path vector | Path attributes and routing policy |

RIPv2 uses 224.0.0.9 and UDP 520. EIGRP uses IP protocol 88 and 224.0.0.10; its DUAL algorithm distinguishes the best successor and possible feasible successors (loop-free backups). OSPF is the major configuration focus for the exam.

### The three jobs of OSPF

OSPF (Open Shortest Path First) builds a topology map and computes the lowest-cost routes using Dijkstra's algorithm.

It must first:

1. Discover compatible neighbors using Hello packets.
2. Exchange link-state information so adjacent routers share the relevant database.
3. Calculate shortest paths and install routes.

A Link-State Advertisement (LSA) describes part of that information. A Link-State Database (LSDB) is the collection of LSAs for an area. The area 0 backbone connects other areas; single-area OSPF normally uses area 0.

OSPFv2 operates directly over IP protocol 89. All OSPF routers use multicast 224.0.0.5; DR and BDR use 224.0.0.6 on applicable networks.

### Configure OSPF on the transit network

Suppose a router has a /30 transit link 10.0.12.0/30 and is advertising the services VLAN.

```text
R1(config)# router ospf 1
R1(config-router)# router-id 1.1.1.1
R1(config-router)# network 10.0.12.0 0.0.0.3 area 0
R1(config-router)# network 192.168.30.0 0.0.0.255 area 0
R1(config-router)# passive-interface g0/1
```

In this example g0/1 is the host-facing services interface. It should advertise its network but not form neighbors with servers. The transit interface must remain non-passive.

The wildcard is the inverse of the subnet mask: 255.255.255.252 becomes 0.0.0.3. The network command matches local interface addresses; OSPF advertises the actual interface prefix. The process ID (1) is locally significant and need not match on another router.

Equivalent interface-level activation uses `ip ospf 1 area 0` under the interface.

The router ID is a unique 32-bit identifier. If not manually assigned, Cisco IOS normally selects the highest loopback IP, then the highest active physical interface IP when the process starts. It does not need to be the address of the OSPF-facing interface.

An edge router that already has a default route can advertise it with `default-information originate`.

### OSPF cost and neighbors

Cost = reference bandwidth / interface bandwidth, rounded to the integer cost with a minimum of 1. The default 100 Mbps reference makes FastEthernet and GigabitEthernet both cost 1. Set a consistent higher reference bandwidth on all routers to distinguish faster links.

Changing `bandwidth` affects the logical bandwidth value used in calculations; `speed` changes the actual interface speed on supported hardware. `ip ospf cost` explicitly overrides the interface's calculated OSPF cost.

OSPF's neighbor progression is Down → Init → 2-Way → ExStart → Exchange → Loading → Full. The distinction between a neighbor and a full adjacency is important: routers can discover one another without fully synchronizing databases.

| Packet type | Purpose |
| --- | --- |
| Hello | Discover/maintain neighbors |
| DBD | Describe the LSDB |
| LSR | Request missing LSAs |
| LSU | Carry LSAs |
| LSAck | Confirm LSAs |

On broadcast Ethernet networks with many routers, forming full adjacencies between every pair would create needless database exchanges. OSPF elects a Designated Router (DR) and Backup Designated Router (BDR). Highest interface priority wins, then highest router ID; priority 0 is ineligible. A DROther forms full adjacencies with DR/BDR but normally remains 2-Way with other DROthers.

Elections are non-preemptive. A newly connected higher-priority router does not automatically replace the existing DR. On point-to-point OSPF networks, no DR/BDR election occurs.

Ethernet default Hello/Dead intervals are 10/40 seconds. Neighbor failures may be caused by mismatched areas, timers, authentication, subnet masks on broadcast links, duplicate router IDs, passive transit interfaces, incompatible network types or MTU mismatches during database exchange.

```text
show ip ospf neighbor
show ip ospf interface brief
show ip ospf interface g0/0
show ip ospf database
show ip route ospf
show ip protocols
```

Do not confuse `show ip ospf neighbor` (adjacency) with `show ip route ospf` (routes installed). A neighbor can be Full while a required LAN network is missing from advertisements.

## 7. Repeat the same reasoning with IPv6

IPv6 changes the address space and neighbor-discovery mechanism, but not the fundamental requirement: identify a local or remote destination, resolve the next hop, then follow a routing table.

IPv6 uses 128-bit addresses written in hexadecimal. Leading zeros in a hextet can be removed, and :: compresses one contiguous run of zero hextets only once.

`2001:0db8:0000:0001:0000:0000:0000:000a` becomes `2001:db8:0:1::a`.

| Address type | Range | Purpose |
| --- | --- | --- |
| Global unicast | Primarily 2000::/3 | Globally routable |
| Unique local | FC00::/7, locally generated usually FD | Internal addressing |
| Link-local | FE80::/10 | One local link; not routed |
| Multicast | FF00::/8 | One-to-many |
| Anycast | Shared unicast address | Best routed instance |

IPv6 has no broadcast. FF02::1 means all nodes on the local link, and FF02::2 means all routers. :: is the unspecified address; ::1 is loopback.

A /64 is the usual LAN prefix. Splitting a /60 into /64s adds four prefix bits, giving 16 subnets. For example, 2001:db8:0:1200::/60 contains /64 networks from 2001:db8:0:1200::/64 through 2001:db8:0:120f::/64. A /62 contains four /64s.

With modified EUI-64, a MAC address 00:11:22:33:44:55 becomes interface ID 0211:22ff:fe33:4455: split the MAC, insert FFFE, and flip the universal/local bit (XOR the first byte with 02 hex). Modern hosts often use randomized interface IDs instead.

### IPv6 neighbor discovery replaces ARP

Neighbor Discovery Protocol (NDP) uses ICMPv6:

| Message | Purpose |
| --- | --- |
| RS (Router Solicitation) | Ask for router information |
| RA (Router Advertisement) | Provide prefix and default-router information |
| NS (Neighbor Solicitation) | Resolve a neighbor's MAC or check reachability |
| NA (Neighbor Advertisement) | Reply/advertise neighbor information |

SLAAC (Stateless Address Autoconfiguration) allows a client to learn a prefix from an RA and construct an address. The default gateway is normally identified by its link-local address. Duplicate Address Detection uses neighbor solicitation before a tentative address is used.

Instead of broadcasting an ARP request to everyone, IPv6 can send an NS to the target's solicited-node multicast address. Combine FF02::1:FF00:0/104 with the last 24 bits of the target address. For 2001:db8::1234:5678, the result is FF02::1:FF34:5678.

IPv6's base header is fixed at 40 bytes. Hop Limit replaces TTL; Next Header identifies an extension header or upper-layer protocol. IPv6 has no base-header checksum and intermediate routers do not fragment IPv6 packets.

```text
R1(config)# ipv6 unicast-routing
R1(config)# interface g0/0
R1(config-if)# ipv6 address 2001:db8:10::1/64
R1(config-if)# no shutdown
R1(config-if)# exit
R1(config)# ipv6 route 2001:db8:30::/64 g0/1 fe80::2
```

When a link-local next hop is used, specify its exit interface because link-local addresses are only unique on their link. ::/0 is the default route; /128 is a host route. Floating IPv6 routes can also use an increased AD.

Verify `show ipv6 interface brief`, `show ipv6 neighbors` and `show ipv6 route`. IPv6 also needs return routing. You cannot fix a missing reverse route by resolving a neighbor again.

## 8. Reach the application

Our laptop now has an IP address, the network has a gateway, and routers know how to reach each subnet. Yet the browser still requires two things: the application's destination address and a way to communicate with the correct process on that server.

### DNS: names to addresses

The laptop asks its configured DNS resolver to resolve the application's domain. A recursive resolver can consult root servers, top-level domain servers and authoritative servers as needed, then cache the result for its TTL.

| DNS record | Meaning |
| --- | --- |
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Alias to another name |
| MX | Mail exchanger |
| NS | Authoritative name server |
| PTR | Reverse DNS lookup |

DNS uses UDP 53 for many queries and TCP 53 for cases such as zone transfers or larger/truncated responses. The DNS TTL is a cache lifetime and is unrelated to the IP packet TTL.

On Cisco IOS, `ip name-server 192.168.30.53` sets a DNS server for the device itself; `ip domain lookup` enables name resolution. On a PC, use `nslookup` or `dig` to investigate. If an application works by IP but fails by hostname, DNS is an obvious suspect, although virtual hosting and TLS certificates can complicate that test.

### TCP and UDP: communicate with the right application

IP takes packets to the server. Transport takes data to the correct process on that server.

| Feature | TCP | UDP |
| --- | --- | --- |
| Connection setup | Three-way handshake | None at transport layer |
| Reliability | Acknowledgments and retransmissions | Best effort |
| Ordering | Reassembles ordered byte stream | No built-in ordering |
| Flow/congestion control | Yes | Not built in |
| Minimum header | 20 bytes | 8 bytes |
| Example | SSH, conventional HTTPS | DHCP, DNS, many voice flows |

For an ordinary TCP-based HTTPS connection, the laptop chooses an ephemeral source port, e.g. 51514, and contacts destination port 443. TCP opens the session through SYN → SYN-ACK → ACK. It uses sequence and acknowledgment numbers, windows and retransmissions to deliver an ordered byte stream. SYN and FIN consume sequence space; ACKs acknowledge the next expected byte. TLS then protects the application communication. HTTP/3 is an important modern exception: it uses QUIC over UDP.

UDP provides datagrams without implementing those reliability mechanisms. An application can add its own control when required. Real-time voice prefers timely delivery to waiting for old audio to be retransmitted.

| Application | Transport and common port |
| --- | --- |
| FTP control / active data | TCP 21 / 20 |
| SSH | TCP 22 |
| Telnet | TCP 23 |
| DNS | UDP/TCP 53 |
| DHCP | UDP 67/68 |
| TFTP | UDP 69 (initial request) |
| HTTP | TCP 80 |
| HTTPS | TCP 443 (HTTP/3 uses UDP 443) |
| NTP | UDP 123 |
| SNMP queries/traps | UDP 161/162 |
| Syslog | Traditionally UDP 514 |
| RADIUS | UDP 1812/1813 |
| TACACS+ | TCP 49 |

ARP has no TCP or UDP port. ICMP (used by ping) also does not use ports. The IPv4 Protocol field identifies the encapsulated protocol: ICMP = 1, TCP = 6, UDP = 17, OSPF = 89.

The IPv4 header normally begins at 20 bytes. IHL counts 32-bit words; Total Length includes both header and payload. The DF flag prevents fragmentation, MF indicates more fragments, and the fragment offset is measured in units of eight bytes. A router decrements TTL; the packet is discarded if it expires. Traceroute uses this behavior to discover intermediate routers. A router does not decrement TTL simply because a packet enters a Layer 2 switch.

### NAT: cross the Internet boundary

The laptop's 192.168.10.77 address is private. The Internet edge must translate that address to a usable public address when the traffic requires Internet routing.

| NAT type | Behavior |
| --- | --- |
| Static NAT | Fixed one-to-one mapping |
| Dynamic NAT | Allocates one-to-one addresses from a pool |
| PAT (NAT overload) | Multiple clients share a translated address using port/session identifiers |

PAT explains why many devices at home can access the Internet through one public IPv4 address.

For an inside source translation, 192.168.10.77 is the **inside local** address (as used inside) and the edge's translated public IP is the **inside global** address (as represented outside). Outside global is the external host's real global address; outside local is its representation to the inside network, often identical when no outside translation is configured.

Example PAT using the edge's outside interface address:

```text
EDGE(config)# access-list 1 permit 192.168.10.64 0.0.0.63
EDGE(config)# interface g0/0
EDGE(config-if)# ip nat inside
EDGE(config-if)# exit
EDGE(config)# interface g0/1
EDGE(config-if)# ip nat outside
EDGE(config-if)# exit
EDGE(config)# ip nat inside source list 1 interface g0/1 overload
```

The inside ACL identifies traffic eligible for translation; it is not an interface firewall rule. Add other permitted subnets as needed. For a pool-based configuration, use `ip nat pool NAME START END netmask MASK`, then `ip nat inside source list 1 pool NAME`; add `overload` for PAT. Static NAT uses `ip nat inside source static LOCAL GLOBAL`.

Use `show ip nat translations` after generating traffic and `show ip nat statistics` to inspect inside/outside interfaces and mappings. NAT requires correct routing in both directions. NAT by itself is not a complete security policy.

The edge might translate:

```text
Inside:  192.168.10.77:51514 → 198.51.100.20:443
Outside: 203.0.113.5:40001  → 198.51.100.20:443
```

When the server responds to 203.0.113.5:40001, the edge consults its translation table and reverses the mapping. Every router still builds the appropriate local frame for its next hop. The browser does not need to know those intermediate MAC addresses.

## 9. Protect the same communication

The Guest WLAN has Internet access, but guests should not access the company's Internal or Services networks, except where explicitly permitted (e.g. approved DNS). We already created separate VLANs. Have we solved security?

Not yet. VLANs separate broadcast domains. A router with interfaces in both VLANs can forward between them unless policy prevents it.

### ACLs: decide what Layer 3/4 traffic may pass

An Access Control List (ACL) is an ordered list of permit/deny rules. First match wins, and an implicit deny exists at the end.

| Type | Matches | Typical placement |
| --- | --- | --- |
| Standard IPv4 | Source IP only | Near destination |
| Extended IPv4 | Source/destination IP, protocol and relevant ports | Near source |

Placement recommendations are guidelines: select the actual interface, direction and policy required. Standard IPv4 ACL number ranges are 1–99 and 1300–1999; extended are 100–199 and 2000–2699. Named ACLs also support sequence-based editing.

A wildcard bit of 0 means the corresponding bit must match. A bit of 1 means ignore it. `host 192.168.10.77` means wildcard 0.0.0.0; `any` means 0.0.0.0 255.255.255.255. For contiguous prefixes, invert the subnet mask.

Here is an illustrative guest policy. It permits DNS to the approved resolver, blocks access to private corporate address space and allows other traffic. Our guest clients use the SVI as their first-hop gateway.

```text
DSW1(config)# ip access-list extended GUEST-IN
DSW1(config-ext-nacl)# 5 permit udp any eq 68 any eq 67
DSW1(config-ext-nacl)# 10 permit udp 192.168.20.0 0.0.0.255 host 192.168.30.53 eq 53
DSW1(config-ext-nacl)# 20 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.53 eq 53
DSW1(config-ext-nacl)# 30 deny ip 192.168.20.0 0.0.0.255 10.0.0.0 0.255.255.255
DSW1(config-ext-nacl)# 40 deny ip 192.168.20.0 0.0.0.255 172.16.0.0 0.15.255.255
DSW1(config-ext-nacl)# 50 deny ip 192.168.20.0 0.0.0.255 192.168.0.0 0.0.255.255
DSW1(config-ext-nacl)# 60 permit ip 192.168.20.0 0.0.0.255 any
DSW1(config-ext-nacl)# exit
DSW1(config)# interface vlan 20
DSW1(config-if)# ip access-group GUEST-IN in
```

In a real guest network, explicitly account for DHCP's initial broadcast/source 0.0.0.0, renewals, relay processing, any necessary local services and redundant gateways before applying a restrictive ACL. The first rule in this example permits initial DHCP client requests as well as renewals; the guest DHCP server-facing path and relay still need to work. The exact policy depends on the platform and deployment. This IPv4 routing ACL will not prevent same-VLAN client-to-client switching or filter IPv6; those require separate protection.

Inbound means traffic entering the Layer 3 interface, before normal forwarding. Outbound means leaving it. An ACL defined in configuration does nothing to interface traffic until applied, or referenced by another feature. Verify with `show access-lists` (including counters) and `show ip interface vlan 20`. ACLs in these examples are stateless; a firewall can maintain connection state and enforce more advanced policies.

### Three Layer 2 security features that work together

A router ACL cannot prevent all attacks happening inside the same VLAN. Think about three different things a malicious or unauthorized host might falsify.

| Feature | What it protects | What it checks |
| --- | --- | --- |
| Port security | Switch port access / MAC flooding | Source MAC addresses and quantity |
| DHCP snooping | Legitimate address allocation | DHCP messages and server trust |
| Dynamic ARP Inspection (DAI) | Valid IPv4-to-MAC mappings | ARP messages and binding information |

Port security restricts the allowed source MAC addresses on an access port. It can learn them dynamically, accept manually configured secure addresses or learn sticky addresses into the running configuration.

```text
SW1(config-if)# switchport mode access
SW1(config-if)# switchport port-security
SW1(config-if)# switchport port-security maximum 2
SW1(config-if)# switchport port-security mac-address sticky
SW1(config-if)# switchport port-security violation restrict
```

With a phone and a PC on the same port, allow the necessary number of MACs. The default maximum is one and the default violation mode is shutdown. Sticky addresses persist through reboot only if the configuration is saved.

| Violation mode | Drops invalid frames | Err-disables port | Logs/counts |
| --- | --- | --- | --- |
| Protect | Yes | No | No |
| Restrict | Yes | No | Yes |
| Shutdown | Yes | Yes | Yes |

Verify `show port-security interface f0/1` and `show interfaces status`. Fix the cause before recovering an err-disabled port. Manual recovery uses shutdown/no shutdown; selected causes can use errdisable recovery.

DHCP snooping prevents unauthorized servers from sending offers or acknowledgments into the network through untrusted ports. It also checks client messages and builds a binding table with IP address, MAC, VLAN, interface and lease information.

```text
SW1(config)# ip dhcp snooping
SW1(config)# ip dhcp snooping vlan 10,20
SW1(config)# interface g0/1
SW1(config-if)# ip dhcp snooping trust
```

Trust the legitimate DHCP server/relay-facing path on each switch, not every port. Use `ip dhcp snooping limit rate 15` on an appropriate host port to limit DHCP packets per second. Cisco snooping can insert DHCP Option 82, which identifies the client attachment point. In a simple Packet Tracer lab, unexpected Option 82 handling can break leasing; the course uses `no ip dhcp snooping information option` where needed. Production networks may intentionally use it.

If DAI is enabled, the switch examines ARP requests/replies entering untrusted ports and compares sender mappings against the snooping bindings.

```text
SW1(config)# ip arp inspection vlan 10,20
SW1(config)# ip arp inspection validate src-mac dst-mac ip
SW1(config)# interface g0/1
SW1(config-if)# ip arp inspection trust
```

DAI trust is a separate configuration from DHCP snooping trust. Only trust infrastructure links with appropriate protection. Static IP hosts do not automatically appear in the DHCP snooping binding table; an ARP ACL can authorize their mappings. Additional validation checks compare Ethernet and ARP MAC information and reject invalid IPs. Untrusted DAI ports normally have a default rate limit of 15 ARP packets per second.

The dependency is important: DHCP snooping establishes trusted information; DAI uses it to protect a different protocol.

Check `show ip dhcp snooping binding`, `show ip dhcp snooping`, `show ip arp inspection` and `show ip arp inspection interfaces`. If DHCP succeeds but IPv4 communication fails immediately after enabling DAI, inspect the binding table and trust settings.

### Protect administrators and infrastructure too

Security is not simply blocking traffic. The CIA triad describes its objectives: confidentiality, integrity and availability.

A vulnerability is a weakness; a threat is something capable of causing harm; an exploit takes advantage of a weakness; mitigation reduces the risk. Malware, phishing, denial of service and man-in-the-middle attacks threaten different security properties. Strong unique passwords, MFA (multifactor authentication), certificates, access controls, updates, user awareness, physical security and backups provide complementary protection.

AAA separates three questions:

| Function | Question |
| --- | --- |
| Authentication | Who are you? |
| Authorization | What may you do? |
| Accounting | What did you do? |

RADIUS is common for network access authentication, including enterprise Wi-Fi. TACACS+ is commonly used for centralized network-device administration, including separate authorization of commands. Traditional RADIUS uses UDP 1812/1813; TACACS+ uses TCP 49.

Cisco IOS CLI has user EXEC (`>`), privileged EXEC (`#`), global configuration (`(config)#`) and subconfiguration modes. The running config is active; the startup config is loaded on reboot. Save intended changes with `copy running-config startup-config`.

A basic local SSH configuration:

```text
SW1(config)# hostname SW1
SW1(config)# ip domain-name example.internal
SW1(config)# enable secret <strong-secret>
SW1(config)# username admin privilege 15 secret <strong-secret>
SW1(config)# crypto key generate rsa modulus 2048
SW1(config)# ip ssh version 2
SW1(config)# line vty 0 15
SW1(config-line)# login local
SW1(config-line)# transport input ssh
```

The switch must have a reachable management IP, and the correct route/default gateway if the management client is remote. Replace the angle-bracket placeholders with appropriate secrets, without the brackets. Use actual VTY ranges supported by the platform. For local console access, configure `line console 0` with appropriate authentication. `enable secret` protects privileged mode and is preferable to a plaintext enable password; `service password-encryption` offers only weak reversible obfuscation for legacy plaintext password fields.

SSH encrypts CLI sessions; Telnet does not. HTTPS encrypts web management traffic; HTTP does not. The console is a local out-of-band access method. A VTY `access-class` can restrict source addresses allowed to initiate management sessions.

## 10. Manage congestion without confusing it with bandwidth

The laptop's browser loads normally, but someone simultaneously starts a large backup and a colleague joins a voice call. All these applications compete for finite bandwidth.

Quality of Service (QoS) determines how traffic is treated at each hop, especially under congestion.

| Measure | Meaning |
| --- | --- |
| Bandwidth | Link's transmission capacity |
| Delay / latency | Time for traffic to reach a destination |
| Jitter | Variation in delay |
| Loss | Traffic that never reaches the destination |

For voice, delayed packets may be nearly as useless as lost packets. File transfers can generally tolerate delays and retransmissions. QoS cannot create bandwidth; it decides how to distribute scarce transmission opportunities.

The process is classify → mark → queue/schedule → manage rate or congestion.

### Marking tells downstream devices how to treat traffic

| Marking | Location | Size |
| --- | --- | --- |
| PCP/CoS | Layer 2, 802.1Q VLAN tag | 3 bits |
| IP Precedence | Layer 3, legacy IP field | 3 bits |
| DSCP | Layer 3, IPv4 DS field / IPv6 Traffic Class | 6 bits |

PCP can be 0–7. DSCP can be 0–63. A routed hop replaces Layer 2 encapsulation, while DSCP can remain in the IP header unless remarked. Classify using IP addresses, ports, protocols, application recognition (NBAR) or existing markings.

| DSCP | Meaning |
| --- | --- |
| DF = 0 | Default forwarding / best effort |
| EF = 46 | Expedited Forwarding, commonly voice media |
| AFxy | Assured Forwarding, x = class 1–4, y = drop precedence 1–3 |
| CSx | Class Selector, x × 8 |

AF uses the formula 8x + 2y. AF31 = 26, AF32 = 28, AF33 = 30. Within the same AF class, higher drop precedence makes a packet more likely to be dropped during congestion. AF33 does not mean greater protection than AF31.

EF is expedited forwarding; AF offers defined forwarding classes/drop precedences, and CS supports legacy IP Precedence compatibility. An actual policy determines the queues and bandwidth assigned, not the numerical value alone.

Establish a **trust boundary**: markings from an authenticated IP phone may be trusted, but ordinary clients should not freely claim EF priority. Marking is not encryption or traffic permission.

### Queuing, policing and shaping are different

| Mechanism | What happens |
| --- | --- |
| FIFO | First-in, first-out |
| Priority queuing | Strict priority for selected traffic; uncontrolled priority can starve others |
| Weighted/class-based scheduling | Share transmission opportunities among traffic classes |
| LLQ | Low-latency priority queue with protection for other classes |
| Tail drop / WRED | Manage congestion by dropping packets; WRED can act before a queue fills |
| Policing | Enforce a rate; drop or remark excess traffic |
| Shaping | Buffer/delay excess traffic to smooth the sending rate |

Policing drops/remarks; shaping delays. Shaping is usually outbound because a device can control when it sends a frame but cannot delay a frame that has already arrived on an input link. Both can rely on token-bucket rate measurement.

Cisco Modular QoS CLI (MQC) follows class-map (identify), policy-map (action), service-policy (apply). `show policy-map interface` verifies classification counters and policy behavior.

When troubleshooting an application, a large ping delay or intermittent voice quality can be due to congestion, not necessarily incorrect addressing or routing. QoS acts on traffic that already has a viable path.

## 11. Operate the network: find out what happened

The application is working. Tomorrow it might not be. An administrator cannot troubleshoot a whole company by manually logging into every device and guessing.

### Know the local topology: CDP and LLDP

Cisco Discovery Protocol (CDP) and Link Layer Discovery Protocol (LLDP, IEEE 802.1AB) advertise information to directly connected neighbors. They work at Layer 2, without needing IP reachability.

| CDP | LLDP |
| --- | --- |
| Cisco proprietary | Open standard, multi-vendor |
| Default advertisement/hold: 60/180 s | Typically 30/120 s |
| `show cdp neighbors detail` | `show lldp neighbors detail` |
| `cdp run` / `cdp enable` | `lldp run` / `lldp transmit`, `lldp receive` |

These protocols help identify which interface connects to which device and can advertise device capabilities and management addresses. Disable discovery on untrusted links where it would expose unnecessary topology information.

### Make events comparable: NTP

If switches disagree about the current time, it becomes much harder to correlate an interface failure with an authentication error and a monitoring alert.

Network Time Protocol (NTP, UDP 123) synchronizes clocks. Stratum 0 is a reference clock, stratum 1 synchronizes directly to it, and higher strata are further removed. Stratum 16 is unsynchronized.

```text
R1(config)# ntp server 192.168.30.123
R1# show ntp associations
R1# show ntp status
```

A router can serve time to other devices. In an isolated lab, `ntp master 3` makes it an authoritative source at stratum 3 using its own clock; in production prefer a reliable upstream time source. NTP authentication verifies authorized NTP sources when appropriately configured.

### Monitor state and receive events

SNMP (Simple Network Management Protocol) allows a Network Management System (NMS) to query agents on devices. The MIB (Management Information Base) describes manageable objects, and an OID (Object Identifier) identifies an individual object.

| SNMP operation | Purpose |
| --- | --- |
| GET / GETNEXT / GETBULK | Read information from agent |
| SET | Change an allowed object |
| Trap | Agent sends an unsolicited notification |
| Inform | Notification requiring acknowledgment |

Queries normally use UDP 161; notifications use UDP 162. SNMPv1/v2c use community strings without modern message security. SNMPv3 supports authenticated and encrypted management (authPriv); prefer secure configurations. The other SNMPv3 security levels are noAuthNoPriv and authNoPriv.

Syslog reports events as messages instead of exposing queried variables. In Cisco-style messages, a facility identifies the subsystem, a severity indicates importance, and a mnemonic identifies the event, e.g. %LINK-3-UPDOWN.

| Severity | Name |
| ---: | --- |
| 0 | Emergency |
| 1 | Alert |
| 2 | Critical |
| 3 | Error |
| 4 | Warning |
| 5 | Notification |
| 6 | Informational |
| 7 | Debugging |

Lower number = more severe. Logging at level 4 includes 0–4, not 4–7. Use `show logging`, `logging host 192.168.30.50` and `logging trap warnings` for example, with timestamp configuration and NTP.

SNMP helps answer "what is the device's current state and how has it changed?" Syslog helps answer "what events did it report?" NTP lets us correlate them.

In your Proxmox homelab, Prometheus/Grafana and Uptime Kuma provide related monitoring concepts, although their protocols and architecture are different from SNMP itself.

### Back up configuration and software

TFTP is a simple UDP-based file transfer protocol with no built-in authentication or encryption; its initial request uses port 69. FTP uses a TCP control connection on 21 and a separate data connection: active FTP commonly initiates it from server port 20; passive FTP uses a negotiated server port. Classic FTP is not encrypted.

Cisco IOS uses filesystems such as flash: and nvram:. Example lab operations:

```text
show file systems
dir flash:
copy running-config tftp:
copy running-config startup-config
```

TFTP can copy configurations and images in an isolated lab. Modern production environments should prefer secure transfer and storage. For a software upgrade, verify platform compatibility, available storage, image integrity, boot selection and a recovery plan rather than assuming a single command works on every platform.

## 12. Scale beyond one building

Everything we have discussed works on a small network. The harder problem is scaling it while avoiding large failure domains and making management repeatable.

### Campus, data center and home topology

| Architecture | Structure | Why |
| --- | --- | --- |
| Two-tier | Access + collapsed distribution/core | Simpler campus design |
| Three-tier | Access, distribution, core | Larger scalable campus |
| Spine-leaf | Every leaf connects to every spine | Predictable data-center paths, ECMP |
| SOHO | Combined router, switch, AP, NAT and firewall | Small network simplicity |

The access layer connects end devices, supplies PoE and applies edge security and markings. Distribution aggregates access switches, handles policy and inter-VLAN routing, and provides redundancy. The core provides fast, resilient transport.

A full mesh connects every node to every other node, requiring n(n−1)/2 links. Partial mesh provides redundancy with fewer links. Spine-leaf uses a structured partial mesh: servers attach to leaves and every leaf connects to every spine, usually without direct leaf-to-leaf or spine-to-spine links. Traffic between devices on different leaves has a predictable path via a spine. East-west traffic is internal service-to-service traffic; north-south traffic enters or leaves the data center.

### WAN: connect networks over distance

A WAN (Wide Area Network) connects sites through infrastructure often operated by a service provider.

| Service | Meaning |
| --- | --- |
| Leased line | Dedicated point-to-point connection |
| Ethernet WAN | Provider delivers Ethernet service |
| MPLS VPN | Provider-based private forwarding using labels |
| Broadband Internet | Shared public transport, with VPN as needed |

DSL uses telephone wiring; cable Internet uses coaxial access infrastructure; fiber uses optical access. A modem or optical network terminal adapts the provider's physical access. Redundant links to the same provider protect against some link failures, but not a complete provider outage; multihoming uses multiple providers.

MPLS (Multiprotocol Label Switching) distinguishes CE (customer edge), PE (provider edge) and P (provider core) routers. A Layer 2 MPLS VPN presents Layer 2 connectivity between customers, so CE routers may peer directly; in a Layer 3 MPLS VPN, CEs exchange routes with PEs. Private routing does not automatically mean encrypted traffic.

A site-to-site VPN protects communication between networks through gateways. A remote-access VPN connects individual clients to a protected network. IPsec provides IP-layer protection; TLS is also used for remote-access solutions.

GRE creates a logical tunnel that carries other traffic, including multicast needed for routing protocols, but does not encrypt it. GRE over IPsec combines tunneling with security. DMVPN can establish dynamic spoke-to-spoke tunnels.

A basic GRE tunnel requires an interface IP, a reachable underlay source/destination, and a matching remote tunnel. For instance `interface tunnel 0`, `ip address 10.0.0.1 255.255.255.252`, `tunnel source g0/0`, `tunnel destination 198.51.100.1`, then static or dynamic routing over the tunnel. The route to the remote tunnel's public endpoint must not itself depend on that tunnel.

### Virtualization: run multiple logical networks and systems

Your Proxmox host is an example of a type 1 virtualized environment using KVM. VMs run their own guest OS and virtual network interfaces, commonly attached to Linux bridges or virtual switches. A type 2 hypervisor runs as an application on a host OS. Containers, such as Docker applications inside your Debian VM, share the host kernel while isolating processes and dependencies.

| Model | What is isolated |
| --- | --- |
| VM | Virtual hardware and guest OS |
| Container | Application environment and processes |
| VLAN | Layer 2 broadcast domain |
| VRF | Layer 3 routing table |

A Virtual Routing and Forwarding instance (VRF) enables separate IP routing domains on one router. Two customers may both use 192.168.1.0/24 because their routes exist in independent tables. Route leaking is required when intentionally connecting VRFs.

On classic Cisco IOS, assign the VRF before the interface IP because changing VRF removes the existing address:

```text
R1(config)# ip vrf CUSTOMER_A
R1(config-vrf)# exit
R1(config)# interface g0/0
R1(config-if)# ip vrf forwarding CUSTOMER_A
R1(config-if)# ip address 192.168.1.1 255.255.255.0
```

Verify `show ip route vrf CUSTOMER_A` and `ping vrf CUSTOMER_A 192.168.1.10`. A global routing table is separate from the VRF table.

### Cloud: where the service runs and who manages it

Cloud is not simply another name for virtualization. Its characteristics include on-demand self-service, broad network access, pooled resources, rapid elasticity and measured service.

| Service | Customer primarily manages |
| --- | --- |
| IaaS | OS, applications and data on provider infrastructure |
| PaaS | Applications and data on a provider-managed runtime |
| SaaS | Usage/configuration and customer data in a hosted application |

A public cloud serves customers on provider infrastructure; a private cloud serves a single organization; hybrid integrates different cloud environments. An on-premises deployment runs on infrastructure managed locally by the organization. Cloud can shift upfront capital expenses toward operational spending.

The web application's location changes how we design connectivity and security, but the basic packet journey remains recognizable.

## 13. Automate the network rather than configure 500 devices individually

Imagine the company now opens 20 offices. Configuring VLANs, security policies and telemetry one device at a time becomes slow and inconsistent. Automation builds on the same networking concepts; it does not replace them.

### Understand the three device planes

| Plane | Responsibility |
| --- | --- |
| Data plane | Forward frames and packets using tables |
| Control plane | Build forwarding information, e.g. OSPF or STP |
| Management plane | Configure, observe and administer devices |

ASICs allow hardware forwarding. CAM provides exact-match lookup (e.g. MAC entries), while TCAM permits ternary 0, 1 or don't-care matching useful for ACLs and prefix lookup.

Software-Defined Networking (SDN) separates forwarding from network control and provides logically centralized programmable management/control. Traditional networks have control functions distributed between individual devices. Controller-based networking can still retain distributed protocol functions on devices.

```text
Applications / automation
          ↕ Northbound API (often REST)
       Controller
          ↕ Southbound interface (e.g. NETCONF or OpenFlow)
    Network infrastructure
```

Northbound = applications communicating with the controller. Southbound = controller communicating with infrastructure. Data-plane forwarding does not necessarily pass through the controller.

### Underlay, overlay and fabric

The **underlay** provides IP connectivity between infrastructure devices. The **overlay** uses that connectivity to build logical networks through tunnels. The **fabric** combines connectivity and policy as an integrated architecture.

Cisco SD-Access is an SDN approach for campus networks; ACI is for data centers; SD-WAN is for wide area connectivity.

| SD-Access technology | Role |
| --- | --- |
| IS-IS routing | Routed underlay connectivity |
| LISP | Control plane mapping endpoint identity to location |
| VXLAN | Data plane encapsulation over the underlay |
| TrustSec / SGT | Group-based security policy |
| ISE | Identity and policy services |
| Catalyst Center (formerly DNA Center) | Design, provisioning, automation and assurance |

Fabric edge nodes connect endpoints, control-plane nodes maintain LISP mappings, border nodes connect external networks, and intermediate nodes transport underlay traffic.

A VXLAN tunnel carries an Ethernet frame inside UDP/IP (UDP 4789). Its 24-bit VNI identifies logical segments. LISP helps determine where a destination is attached; VXLAN carries the data there. A routed underlay can avoid extending traditional Layer 2 STP domains throughout an entire campus.

### Use the skills you already know from API support

A REST API provides a programmatic way to read and modify resources. REST usually uses HTTP/HTTPS; its constraints include client-server separation, stateless requests, cacheable responses, a uniform interface and a layered system.

| CRUD operation | Typical HTTP method |
| --- | --- |
| Create | POST |
| Read | GET |
| Update | PUT (replacement) / PATCH (partial change) |
| Delete | DELETE |

A request contains a method, URI, headers and possibly a body. The response has a status code, headers and possibly data. 2xx indicates success (200 OK, 201 Created, 204 No Content), 3xx redirection, 4xx client-side conditions (400 bad request, 401 authentication required, 403 forbidden, 404 not found, 429 rate limited), and 5xx server errors.

Basic authentication Base64-encodes credentials but does not encrypt them; HTTPS protects transport. Bearer tokens authorize requests using a token, API keys follow provider-defined formats, and OAuth 2.0 provides delegated authorization through scoped access tokens. Do not hard-code secrets.

In the lecture's Catalyst Center API example, authenticate with POST to /dna/system/api/v1/auth/token, then GET /dna/intent/api/v1/network-device with the returned X-Auth-Token header. This is simply the networking equivalent of the APIs you have previously investigated in Postman.

### Recognize structured data

JSON is common for REST APIs; XML is commonly associated with NETCONF; YAML is frequently used for Ansible and infrastructure configuration.

```json
{
  "hostname": "SW1",
  "enabled": true,
  "vlans": [10, 20]
}
```

JSON objects use braces, string keys and colon-separated values; arrays use square brackets. The six types are string, number, boolean, null, object and array. Standard JSON has no comments or trailing commas. XML uses matching tags, and YAML represents mappings and lists through indentation. Data format is not synonymous with transport protocol.

### Define the intended state once

| Tool | Model | Key format / role |
| --- | --- | --- |
| Ansible | Agentless, usually push over SSH | YAML playbooks; manage configuration |
| Puppet | Usually agent-based pull | Manifests |
| Chef | Usually agent-based pull | Recipes and cookbooks |
| Terraform | Agentless, provider APIs | HCL; infrastructure provisioning |

Ansible inventory identifies devices, playbooks contain ordered tasks, modules carry out operations, and Jinja2 templates can render configuration from variables. Ansible often uses declarative modules inside procedural tasks; idempotent operations avoid unnecessary changes when already in the desired state.

Terraform provisions resources through providers, tracks them in state and uses `init` → `plan` → `apply`. A plan previews changes; apply executes them. Protect the state file and review destructive actions. It can replace or modify resources depending on provider behavior. Mutable infrastructure is updated in place; immutable infrastructure is replaced with new versions.

The distinction is practical: Terraform might provision virtual networks and VMs, while Ansible configures devices and services afterward. There is overlap, but the primary purposes differ.

### Where AI fits

Artificial intelligence performs tasks associated with human intelligence; machine learning (ML) learns patterns from data.

| ML type | Principle |
| --- | --- |
| Supervised | Learn from labeled data |
| Unsupervised | Identify patterns in unlabeled data |
| Reinforcement | Learn through rewards/feedback |
| Deep learning | Multi-layer neural networks |

Predictive AI forecasts conditions such as congestion or anomalous behavior. Generative AI produces content such as proposed configuration, summaries and explanations. The two are not interchangeable.

Catalyst Center uses AI Network Analytics to establish baselines, its Machine Reasoning Engine to support root-cause analysis, Endpoint Analytics to classify devices, and AI-enhanced Radio Resource Management to optimize Wi-Fi conditions.

Automation increases consistency and speed, but also the potential impact of a bad change. Validate the planned change, test it where possible, monitor the result and maintain a rollback option. Generated configurations still need verification.

## 14. Bring it all together: troubleshoot the connection

Look back at the original scenario. A laptop joins Internal Wi-Fi and opens an external web application.

When it works, notice the order of dependency:

First, the laptop establishes a physical/radio connection and authenticates. Its AP carries the traffic to the correct VLAN. DHCP assigns 192.168.10.77/26, gateway .65 and DNS .53 on the services subnet. The client recognizes that the DNS server is remote, uses ARP to resolve the virtual gateway, and sends a frame to that MAC address.

Switches learn and forward inside VLAN 10. Trunks carry the VLAN where needed, EtherChannel provides aggregate capacity, and STP ensures Layer 2 paths are loop-free. HSRP supplies a stable next hop; DHCP snooping and DAI protect the addressing and ARP information. The gateway routes the DNS request to the services VLAN.

The resolver returns the server's IP. The laptop initiates TCP/TLS for HTTPS. Layer 3 devices choose installed routes using longest prefix match. OSPF and other routing mechanisms establish how networks are reached; ACLs permit or deny traffic; the Internet edge performs PAT. The server replies and the reverse path must work. QoS manages contention along the way.

The whole communication can be monitored using discovery protocols, SNMP, Syslog and synchronized clocks. A controller can help manage the devices and automate the configuration of thousands of similar connections.

Now imagine the browser fails. Instead of asking "which of the 63 lessons applies?", identify the earliest prerequisite that has failed.

| Observation | Investigate next |
| --- | --- |
| Interface down or SSID absent | Cable/radio, AP state, port, WLAN enabled |
| Wi-Fi visible but cannot join | Association, security mode, PSK/802.1X |
| Associated but no valid IP | DHCP pool, relay, snooping, VLAN connectivity |
| Correct IP but gateway unreachable | Subnet mask, ARP, switch MAC table, STP, DAI, HSRP |
| Gateway reachable but remote network fails | Routes, next hops, OSPF, return route, ACL |
| Private networks work but Internet fails | Default route, NAT, outside routing, firewall |
| IP works but name resolution fails | DNS configuration, resolver, reachability |
| DNS resolves and ping works but application fails | Transport port, application, TLS, firewall policy |
| Application works but voice/traffic suffers | Interface errors, utilization, delay/jitter/loss, QoS |
| Unexpected failures after redundancy change | Port-channel members, STP roles, HSRP roles, routing convergence |

Ping is useful evidence but not conclusive. ICMP may be blocked while an application works; a successful gateway ping does not establish that the server, DNS or TCP port is reachable.

There is one final distinction worth carrying into revision: configuration and verification are different skills. Typing a command establishes an intended setting. Reading operational output tells you whether the network is behaving as intended.

| Question you need to answer | Verification |
| --- | --- |
| Is the physical/logical interface up? | `show ip interface brief`, `show interfaces` |
| Is the VLAN carried correctly? | `show vlan brief`, `show interfaces trunk` |
| Is there a working Layer 2 path? | `show mac address-table`, `show spanning-tree`, `show etherchannel summary` |
| Do hosts know their gateway? | `show ip arp`, `show standby brief`, client IP settings |
| Can the router reach the destination? | `show ip route`, `show ipv6 route`, `ping`, `traceroute` |
| Is dynamic routing functioning? | `show ip ospf neighbor`, `show ip route ospf` |
| Is traffic being permitted and translated? | `show access-lists`, `show ip nat translations` |
| Are protections working rather than blocking legitimate traffic? | `show port-security`, `show ip dhcp snooping binding`, `show ip arp inspection` |
| Does the service actually work? | DNS lookup, application request, client verification |

This is the central relationship behind the course: the network is a chain of cooperating mechanisms. Switching delivers frames within a local network. Routing delivers packets between networks. Transport and application protocols provide the actual services. Security restricts access. QoS manages competition. Redundancy preserves availability. Automation and monitoring help humans manage everything at scale.

The CCNA is not just knowing what each protocol stands for. It is being able to predict what happens when those mechanisms interact — and to identify the missing one when something stops working.

---

*Source and scope: synthesized from the JITL Days 1–63 study-note set and the supplied Cisco 200-301 v1.1 exam outline. Examples are illustrative Cisco IOS configurations; they are not a single deployable configuration. Platform-specific syntax, defaults and features may vary. Configuration examples have not been executed in Packet Tracer. Refer to the individual daily notes for full commands, protocol details and lab-specific requirements.*
