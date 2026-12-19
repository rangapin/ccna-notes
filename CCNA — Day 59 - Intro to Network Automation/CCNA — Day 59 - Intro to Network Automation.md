# Network Automation and AI

## 1. Network device planes

| Plane | Purpose | Examples |
| --- | --- | --- |
| Data (forwarding) | Forward user traffic | MAC lookup, routing packet forwarding, ACL enforcement |
| Control | Determine forwarding behavior | STP, OSPF, ARP, building routing tables |
| Management | Configure and monitor devices | SSH, SNMP, web GUI |

The control plane builds forwarding information; the data plane uses it. ASICs (Application-Specific Integrated Circuits) allow many forwarding operations to happen at hardware speed.

| Memory | Lookup |
| --- | --- |
| CAM (Content-Addressable Memory) | Exact match, e.g. MAC table |
| TCAM (Ternary CAM) | 0, 1 or don't-care matching, e.g. prefix/ACL lookup |

## 2. Traditional networks vs SDN

Traditional network devices have distributed control planes. Each router or switch runs its own protocols and is normally configured individually.

**Software-Defined Networking (SDN)** separates network control from forwarding and provides logically centralized, programmable control.

| Layer | Role |
| --- | --- |
| Application | Requests network services/policy |
| Control | Controller translates intent into network behavior |
| Infrastructure | Physical/virtual devices forward traffic |

| Interface | Connects | Examples |
| --- | --- | --- |
| Northbound | Applications ↔ controller | REST APIs |
| Southbound | Controller ↔ network devices | OpenFlow, NETCONF, OpFlex, onePK (legacy Cisco API) |

Northbound is how an application communicates with the controller; southbound is how the controller communicates with infrastructure. Not all SDN designs remove every control function from devices.

Automation enables repeatable changes at scale, consistent policy and faster troubleshooting. Incorrect automation can also spread a mistake rapidly; validation remains important.

## 3. Artificial intelligence and machine learning

**Artificial intelligence (AI)** enables computers to perform tasks associated with human intelligence.

**Machine learning (ML)** is a subset of AI that learns patterns from data rather than relying solely on explicitly programmed rules.

| ML approach | How it learns | Network example |
| --- | --- | --- |
| Supervised | Labeled training data | Classify known types of traffic |
| Unsupervised | Unlabeled data | Identify unusual behavior or clusters |
| Reinforcement | Feedback/rewards from actions | Optimize a decision through repeated trials |
| Deep learning | Multi-layer neural networks | Complex pattern recognition |

| AI type | Purpose |
| --- | --- |
| Predictive | Forecast outcomes using historical data, e.g. congestion or hardware failure |
| Generative | Produce new content, e.g. a configuration draft or troubleshooting explanation |

Neither type guarantees correctness. Generated commands should be reviewed before deployment.

## 4. AI in Cisco Catalyst Center

Catalyst Center (formerly DNA Center) automates and monitors Cisco networks.

| Feature | Purpose |
| --- | --- |
| AI Network Analytics | Establish normal behavior, detect anomalies and recommend actions |
| Machine Reasoning Engine (MRE) | Root-cause analysis and remediation recommendations |
| AI Endpoint Analytics | Identify and classify connected devices |
| AI-enhanced Radio Resource Management (RRM) | Optimize wireless channels, interference, load and coverage |

Analytics answers what looks abnormal; reasoning helps determine why it happened.
