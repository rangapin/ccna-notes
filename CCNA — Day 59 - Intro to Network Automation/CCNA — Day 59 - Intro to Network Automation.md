# Day 59 — Intro to Network Automation

## Why Automate

Automation applies repeatable changes, collects device state and checks configurations against a standard. Templates and source control help teams review changes and reproduce deployments.

## Network Device Planes

| Plane | Function | Examples |
| --- | --- | --- |
| Data plane | Forwards or drops user traffic | Switching, IP forwarding, NAT and ACL enforcement |
| Control plane | Builds information used for forwarding | Routing protocols, STP and neighbour resolution |
| Management plane | Configures and monitors the device | SSH, SNMP, Syslog and NTP |

A device CPU typically handles control and management work. **ASICs** perform high-speed forwarding. CPU-built tables can be programmed into forwarding hardware. **TCAM** can support fast wildcard or prefix matching for features such as ACLs and route lookups.

## Software-Defined Networking

**SDN** makes network behaviour programmable through a logically central controller. The underlying devices still forward traffic. A controller can be distributed or redundant physically while presenting one control point.

| Interface | Connects | Examples |
| --- | --- | --- |
| Northbound | Applications and scripts to the controller | REST APIs with JSON or XML data |
| Southbound | Controller to network devices | NETCONF, RESTCONF or OpenFlow, depending on the design |

## AI and Machine Learning

| Approach | How it works |
| --- | --- |
| Supervised learning | Learns from labelled examples |
| Unsupervised learning | Finds patterns in unlabelled data |
| Reinforcement learning | Learns from rewards or penalties after actions |
| Deep learning | Uses multi-layer neural networks and can be used with different training approaches |

**Predictive AI** estimates an outcome or identifies anomalies. **Generative AI** creates new content, such as a draft configuration or explanation.

Cisco Catalyst Center examples include network baselines and anomaly detection, endpoint classification, wireless radio optimisation and assisted root-cause analysis. Review generated changes before applying them.
