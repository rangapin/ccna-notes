# Day 52 — LAN Architectures

## Common Topologies

| Topology | Layout | Trade-off |
| --- | --- | --- |
| Star | Devices connect to a central switch | Simple to expand, with dependence on that switch |
| Full mesh | Every node connects to every other node | Many alternate paths, with more links to manage |
| Partial mesh | Selected nodes have redundant links | Balances resilience and cost |
| Ring | Nodes form a closed path | Alternate direction possible with suitable protocols |
| Bus | Nodes share one medium | A legacy design with shared capacity |

## Campus Layers

| Layer | Role |
| --- | --- |
| Access | Connects endpoints. Provides VLANs, PoE and edge controls. |
| Distribution | Aggregates access switches. Often provides routing, gateway redundancy and policy between access blocks. |
| Core | Connects distribution blocks over a fast, resilient Layer 3 backbone. |

A **two-tier** or **collapsed-core** design combines core and distribution functions. A **three-tier** design separates them to scale across larger campuses. Redundant uplinks and devices limit the effect of individual failures.

## Spine-Leaf and SOHO

In a **spine-leaf** fabric, every leaf connects to every spine. Servers or other endpoints attach to leaves. Traffic between different leaves normally follows **leaf → spine → leaf**, with equal-cost paths across the spines. This makes path length predictable for **east–west** traffic between servers. **North–south** traffic enters or leaves the data centre.

A **small office/home office (SOHO)** device often combines routing, switching, wireless, NAT, DHCP and a firewall. The WAN port connects towards the provider; the LAN ports and Wi-Fi serve local clients.
