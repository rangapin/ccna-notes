# Day 62 — Software-Defined Networking

## SDN Architecture

| Layer | Role |
| --- | --- |
| Application | Uses network information and requests policy through a northbound interface |
| Control | Controller translates policy and coordinates devices |
| Infrastructure | Physical and virtual devices forward traffic and enforce policy |

Common Cisco examples are **SD-Access** for campus networks, **ACI** for data centres and **SD-WAN** for WAN connectivity.

## Cisco SD-Access Fabric

The **underlay** provides IP connectivity between fabric nodes, commonly through a routed network using **IS-IS**. The **overlay** provides endpoint connectivity and segmentation over that transport. Together they form the **fabric**.

| Fabric node | Function |
| --- | --- |
| Edge | Connects endpoints and enforces fabric policy |
| Border | Connects the fabric to external networks |
| Control plane | Tracks endpoint identity and location |

| Fabric function | Technology |
| --- | --- |
| Control plane | **LISP** maps endpoint identifiers to routing locators |
| Data plane | **VXLAN** encapsulates traffic between fabric nodes |
| Policy | **Cisco TrustSec** uses Security Group Tags for group-based policy |

The underlay routes traffic between fabric nodes. LISP helps determine the destination edge. VXLAN carries the encapsulated traffic to that edge. Separate policy groups can share the same physical network.

## Controller and Intent

**Cisco Catalyst Center**, formerly **Cisco DNA Center**, provides central provisioning, policy and assurance. It exposes northbound REST APIs and can use NETCONF, RESTCONF and traditional management protocols on the device side.

**Intent-based networking** starts with the desired outcome, such as which endpoint groups can communicate. The controller translates the intent into configuration, deploys it and uses telemetry to check whether the network behaves as intended.
