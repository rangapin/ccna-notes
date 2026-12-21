# SDN and Cisco SD-Access

## 1. Controller-based networking

Software-Defined Networking (SDN) separates forwarding from network control and uses a programmable controller.

Applications communicate with the controller through **northbound APIs**. The controller communicates with network devices through **southbound interfaces**.

| Cisco architecture | Environment |
| --- | --- |
| SD-Access | Campus LAN/WLAN |
| ACI (Application Centric Infrastructure) | Data center |
| SD-WAN | Wide area network |

## 2. Underlay, overlay and fabric

| Term | Meaning |
| --- | --- |
| Underlay | Physical network and IP connectivity between infrastructure devices |
| Overlay | Logical network built using tunnels across the underlay |
| Fabric | The combined network architecture providing connectivity and policy |

The underlay transports encapsulated packets. The overlay supplies logical segmentation independently of the physical topology.

Example: two hosts in the same logical network may attach to different switches connected by a routed underlay.

## 3. Cisco SD-Access

SD-Access uses routed infrastructure, tunneling and centralized policy to simplify campus networks.

| Component | Purpose |
| --- | --- |
| IS-IS | Routing within the Layer 3 underlay |
| LISP (Locator/ID Separation Protocol) | Overlay control plane |
| VXLAN (Virtual Extensible LAN) | Overlay data plane |
| Cisco TrustSec (CTS) | Group-based access policy |
| Catalyst Center | Management, automation and assurance |
| ISE (Identity Services Engine) | Identity and policy services |

The underlay uses routed links rather than relying on a large Layer 2 spanning-tree domain. LAN automation can build the IS-IS underlay, using point-to-point IP links.

### LISP and VXLAN

LISP separates an endpoint's identity (EID) from its routing location (RLOC). A fabric edge can learn where a destination endpoint is attached without flooding traffic throughout the campus.

VXLAN encapsulates original Ethernet frames in UDP/IP packets (UDP 4789). Its 24-bit VXLAN Network Identifier (VNI) allows many logical segments, compared with the 12-bit VLAN ID.

LISP identifies **where** to forward; VXLAN provides the tunnel that **carries** the traffic.

## 4. Fabric node roles

| Node | Role |
| --- | --- |
| Fabric edge | Connects endpoints; encapsulates/decapsulates overlay traffic |
| Control plane node | Maintains endpoint-to-location mappings using LISP |
| Border node | Connects fabric to external networks |
| Intermediate node | Provides underlay IP transport |

<!-- Diagram suggestion: two edge nodes, control node and border node over a small routed underlay. -->

In an example path, the source edge resolves the destination endpoint's location, encapsulates the frame in VXLAN and sends it across the routed underlay to the destination edge.

## 5. Policy and management

**Security Group Tags (SGTs)** identify groups of users/devices. TrustSec applies access policies between groups independently of their physical connection or IP address.

Cisco ISE provides identity and policy information. Catalyst Center (formerly DNA Center) provides centralized design, provisioning, automation and assurance.

| Traditional management | Controller-based management |
| --- | --- |
| Configure individual devices | Express policy/intent centrally |
| Monitor individual devices | Collect telemetry and analyze network-wide behavior |
| Repeated manual changes | Automated, consistent provisioning |

SD-Access still uses distributed device functions such as IP routing in the underlay; the controller does not forward every packet.
