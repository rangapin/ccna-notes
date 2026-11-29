# Day 47 — Quality of Service (Part 2)

## Classification and Marking

**Classification** places traffic into groups using criteria such as addresses, ports, existing markings or application recognition (NBAR). **Marking** writes a value that later devices can use when applying QoS policy.

| Marking | Field | Common values |
| --- | --- | --- |
| CoS / PCP | 3 bits in an 802.1Q tag | 0 best effort, 3 voice signalling, 4 video, 5 voice |
| IP Precedence | Upper 3 bits of the older IPv4 ToS byte | Values 0–7 |
| DSCP | Upper 6 bits of the IP differentiated-services byte | Values 0–63 |
| ECN | Remaining 2 bits | Congestion signalling |

A **trust boundary** is where the network begins accepting device-provided markings. At an access edge, trust a managed phone when appropriate and classify or remark traffic from untrusted endpoints.

### DSCP Values

| Name | Value or rule | Example |
| --- | --- | --- |
| Default Forwarding (DF) | 0 | Best effort |
| Expedited Forwarding (EF) | 46 | Voice bearer traffic |
| Assured Forwarding (AFxy) | `8x + 2y`, class 1–4 and drop precedence 1–3 | AF31 = 26; AF33 = 30 |
| Class Selector (CSx) | `8x`, class 0–7 | CS3 = 24; CS7 = 56 |

Within one AF class, higher drop precedence makes traffic more likely to be dropped during congestion. Typical policies use AF4x for interactive video, AF3x for streaming video and AF2x for higher-priority data.

## Scheduling and Rate Control

| Mechanism | Behaviour |
| --- | --- |
| Class-Based Weighted Fair Queuing (CBWFQ) | Gives configured classes a minimum bandwidth share during congestion |
| Low Latency Queuing (LLQ) | Adds bounded strict-priority service for delay-sensitive traffic |
| Shaping | Buffers excess traffic and sends it later |
| Policing | Drops or remarks traffic above the configured allowance |

For a 300-Mbps service on a 1-Gbps physical link, the customer can shape outbound traffic to the service rate. The provider can police incoming traffic against that rate.

## IOS Example — Prioritise Marked Voice

```text
R1(config)# class-map match-any VOICE
R1(config-cmap)# match dscp ef
R1(config-cmap)# exit
R1(config)# policy-map WAN_QOS
R1(config-pmap)# class VOICE
R1(config-pmap-c)# priority percent 20
R1(config-pmap-c)# exit
R1(config-pmap)# exit
R1(config)# interface g0/0
R1(config-if)# service-policy output WAN_QOS
```

Use `bandwidth percent` in a different class for a bandwidth guarantee without strict priority. Unmatched traffic goes to `class-default`. Verify policy direction, classification counters and drops with `show policy-map interface g0/0`.
