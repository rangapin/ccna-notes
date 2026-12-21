# Quality of Service (QoS) — Part 2

QoS identifies traffic, marks it, then applies policies to determine how it is queued, scheduled or rate-limited.

## 1. Classification and marking

| Term | Meaning |
| --- | --- |
| Classification | Identify traffic based on IPs, ports, protocol or application |
| Marking | Write a priority/traffic-class value into a header |
| NBAR (Network Based Application Recognition) | Cisco application-aware classification |

Marking alone does not prioritize a packet: devices need a policy that acts on the marking.

| Layer | Marking | Bits | Location |
| --- | --- | ---: | --- |
| 2 | PCP / CoS | 3 | 802.1Q VLAN tag |
| 3 | IP Precedence (legacy) | 3 | IP ToS byte |
| 3 | DSCP | 6 | IP differentiated services field |

PCP = Priority Code Point; CoS = Class of Service. Untagged Ethernet frames have no 802.1Q PCP field. DSCP (Differentiated Services Code Point) remains in the IP header across routed links unless remarked; the final two bits of the DS field are ECN.

### PCP / CoS values

| Value | Common traffic |
| ---: | --- |
| 0 | Best effort |
| 1 | Background |
| 2 | Excellent effort |
| 3 | Critical applications / voice signaling |
| 4 | Video |
| 5 | Voice |
| 6 | Internetwork control |
| 7 | Network control |

Best effort means no guaranteed bandwidth, latency or delivery.

## 2. DSCP markings

| Marking | Meaning | DSCP |
| --- | --- | ---: |
| DF | Default Forwarding (best effort) | 0 |
| EF | Expedited Forwarding (low delay/jitter/loss) | 46 |
| AF | Assured Forwarding | See table |
| CS | Class Selector (legacy IP precedence compatibility) | See table |

EF = binary 101110. Commonly used for voice media.

### Assured Forwarding (AF)

AFxy: x is forwarding class (1–4), y is drop precedence (1–3).

**DSCP = 8x + 2y**

| Class | Low drop (1) | Medium drop (2) | High drop (3) |
| --- | ---: | ---: | ---: |
| AF1x | AF11 = 10 | AF12 = 12 | AF13 = 14 |
| AF2x | AF21 = 18 | AF22 = 20 | AF23 = 22 |
| AF3x | AF31 = 26 | AF32 = 28 | AF33 = 30 |
| AF4x | AF41 = 34 | AF42 = 36 | AF43 = 38 |

AF31 and AF33 belong to the same forwarding class, but AF33 is more eligible for dropping during congestion. Higher class numbers are commonly given greater priority in the course; actual inter-class scheduling depends on policy.

### Class Selector

CSx = 8x.

| Marking | CS0 | CS1 | CS2 | CS3 | CS4 | CS5 | CS6 | CS7 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| DSCP | 0 | 8 | 16 | 24 | 32 | 40 | 48 | 56 |

Common RFC 4594 associations taught in the course:

| Traffic | Marking |
| --- | --- |
| Voice media | EF |
| Interactive video | AF4x |
| Streaming video | AF3x |
| High-priority data | AF2x |
| Best effort | DF |

## 3. Trust boundary

The point where the network begins accepting incoming QoS markings.

- Trusted device: existing markings may be preserved.
- Untrusted device: classify/remark according to network policy.

Typically trust the IP phone's voice markings, but not arbitrary markings from its attached PC. The network can still assign priority to legitimate video calls from PCs.

## 4. Queuing and scheduling

| Mechanism | Operation |
| --- | --- |
| Round-robin | Service queues cyclically |
| Weighted round-robin | Allocate more service to higher-weight queues |
| CBWFQ (Class-Based Weighted Fair Queuing) | Class-based queues with guaranteed minimum bandwidth |
| LLQ (Low Latency Queuing) | CBWFQ plus one or more strict-priority queues |

LLQ reduces delay/jitter for voice. Limit priority traffic so lower queues are not starved.

## 5. Shaping vs policing

Both enforce a configured traffic rate.

| | Shaping | Policing |
| --- | --- | --- |
| Excess traffic | Buffered and sent later | Dropped or remarked |
| Delay | Increases | No waiting buffer |
| Typical application | Outbound | Inbound or outbound |

Example: when an ISP polices a 300 Mbps service, shape the customer router's outbound traffic to 300 Mbps to reduce drops.

## 6. Lab configuration (MQC)

Cisco QoS configuration is not the main CCNA exam objective, but the lab uses the Modular QoS CLI (MQC): class-map → policy-map → service-policy.

```
R1(config)# class-map match-any HTTPS
R1(config-cmap)# match protocol https
R1(config-cmap)# exit
R1(config)# class-map match-any HTTP
R1(config-cmap)# match protocol http
R1(config-cmap)# exit
R1(config)# class-map match-any ICMP
R1(config-cmap)# match protocol icmp
R1(config-cmap)# exit
R1(config)# policy-map OUTBOUND
R1(config-pmap)# class HTTPS
R1(config-pmap-c)# set dscp af31
R1(config-pmap-c)# priority percent 10
R1(config-pmap-c)# exit
R1(config-pmap)# class HTTP
R1(config-pmap-c)# set dscp af32
R1(config-pmap-c)# bandwidth percent 10
R1(config-pmap-c)# exit
R1(config-pmap)# class ICMP
R1(config-pmap-c)# set dscp cs2
R1(config-pmap-c)# bandwidth percent 5
R1(config-pmap-c)# exit
R1(config-pmap)# exit
R1(config)# interface g0/0/0
R1(config-if)# service-policy output OUTBOUND
```

This reproduces the lab policy (not a general recommendation to prioritize HTTPS). Application matching depends on platform/NBAR support; ACL-based matching is another option.

`show policy-map interface g0/0/0` checks matches, actions and queuing statistics. In Packet Tracer, inspect the IPv4 DSCP field on outgoing ICMP/HTTP/HTTPS packets.
