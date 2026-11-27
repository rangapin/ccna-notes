# CCNA — Day 47: Quality of Service (Part 2)

## Classification and Marking

**Classification** organizes packets into traffic classes so QoS can apply different treatment to different kinds of traffic.

Traffic can be classified in several ways, including:

- ACL matches
- **NBAR (Network Based Application Recognition)**, which can inspect traffic up to Layer 7
- Layer 2 **PCP / CoS** markings
- Layer 3 **DSCP** markings

**Marking** means setting a QoS field so downstream devices can identify the traffic class.

By default, PCs send traffic with **DSCP 0** (DF), and switches and routers don't add markings unless configured to.

**Per-hop behavior (PHB):** QoS is applied **per device, per hop**. If R1 marks and prioritizes traffic, that only affects R1's outgoing link. R2 treats the packets equally unless R2 is also configured for QoS. QoS has to be configured everywhere it's needed across the network.

---

## PCP / CoS

The **PCP (Priority Code Point)** field is a 3-bit field in the **802.1Q tag**. It is also called **CoS (Class of Service)** and is defined by **IEEE 802.1p**.

Because PCP is part of the 802.1Q tag, it can only be used where frames are tagged, such as trunk links and access links carrying a voice VLAN.

| PCP / CoS | Typical use |
| ---: | --- |
| **0** | Best effort / default |
| 1 | Background |
| 2 | Excellent effort |
| **3** | Critical applications / voice signaling |
| **4** | Video |
| **5** | Voice |
| 6 | Internetwork control |
| 7 | Network control |

<br>
IP phones mark call-signaling traffic as **PCP 3** and actual voice traffic as **PCP 5**.

**Best-effort** delivery provides no guarantee that traffic will be delivered or meet a particular QoS target.

---

## IP Precedence and DSCP

The IPv4 **ToS (Type of Service) byte** is used for Layer 3 QoS markings.

The older design used a 3-bit **IPP (IP Precedence)** field, giving 8 values. The modern design uses:

```text
ToS byte

|------ DSCP: 6 bits ------|-- ECN: 2 bits --|
```

<br>
**DSCP** stands for **Differentiated Services Code Point**. Six bits provide **64 possible values**, from 0 to 63.

Important standard DSCP groups are:

- **DF** — Default Forwarding
- **EF** — Expedited Forwarding
- **AF** — Assured Forwarding
- **CS** — Class Selector

---

## DF and EF

**DF (Default Forwarding)** is used for best-effort traffic:

```text
DF = DSCP 0
```

**EF (Expedited Forwarding)** is intended for traffic requiring low loss, low latency, and low jitter, typically voice:

```text
EF = DSCP 46
```

---

## Assured Forwarding

**AF (Assured Forwarding)** defines four traffic classes. Within each class are three drop-precedence levels.

```text
AFxy

x = traffic class
    higher class -> higher priority

y = drop precedence
    higher value -> more likely to be dropped during congestion
```

Convert an AF marking to its decimal DSCP value with:

```text
DSCP = 8x + 2y
```

| | Drop 1 | Drop 2 | Drop 3 |
| --- | ---: | ---: | ---: |
| **AF4x** | AF41 = 34 | AF42 = 36 | AF43 = 38 |
| **AF3x** | AF31 = 26 | AF32 = 28 | AF33 = 30 |
| **AF2x** | AF21 = 18 | AF22 = 20 | AF23 = 22 |
| **AF1x** | AF11 = 10 | AF12 = 12 | AF13 = 14 |

---

## Class Selector

**CS (Class Selector)** provides backward compatibility with IP Precedence. The additional DSCP bits are set to 0, preserving the original three IPP bits.

| CS value | DSCP decimal |
| --- | ---: |
| CS0 | 0 |
| CS1 | 8 |
| CS2 | 16 |
| CS3 | 24 |
| CS4 | 32 |
| CS5 | 40 |
| CS6 | 48 |
| CS7 | 56 |

---

## Common DSCP Recommendations

**RFC 4594** provides recommendations for standard QoS markings, including:

| Traffic | Marking |
| --- | --- |
| Voice | **EF** |
| Interactive video | **AF4x** |
| Streaming video | **AF3x** |
| High-priority data | **AF2x** |
| Best effort | **DF** |

---

## Trust Boundaries

A **trust boundary** defines where the network begins trusting received QoS markings.

- trusted markings are forwarded without being changed
- untrusted markings are rewritten according to policy

When an IP phone is connected to a switchport, the trust boundary can be moved to the phone. The phone's voice markings can be trusted while improperly marked traffic from the attached PC can be rewritten.

---

## Queuing and Scheduling

QoS commonly uses multiple output queues. Classification determines which queue a packet enters, and a **scheduler** decides which queue should transmit next.

```text
Ingress traffic
      |
classification
      |
   queues
      |
 scheduling
      |
transmission
```

**Weighted round-robin** services queues cyclically but gives more transmission opportunities to higher-priority queues.

**CBWFQ (Class-Based Weighted Fair Queuing)** uses weighted round-robin while guaranteeing each queue a configured minimum percentage of interface bandwidth during congestion.

---

## Low Latency Queuing

**LLQ (Low Latency Queuing)** designates one or more queues as **strict-priority queues**.

If the strict-priority queue contains traffic, it is serviced before other queues. This helps minimize delay and jitter for traffic such as voice and video.

A strict-priority queue can starve other traffic if it is allowed to consume all bandwidth, so policing can limit how much traffic enters or uses the priority queue.

---

## Shaping vs Policing

Both **shaping** and **policing** control traffic rate.

| Method | Traffic above configured rate |
| --- | --- |
| **Shaping** | Buffers excess traffic in a queue and sends it later |
| **Policing** | Drops excess traffic, or can remark it depending on policy |

<br>
A configurable amount of short-term **burst traffic** can be allowed. This accommodates applications that send data in bursts rather than at a constant rate.

---

## QoS Configuration (Not an Exam Topic)

Three steps: **class maps** identify traffic, **policy maps** set the actions, and a **service policy** applies the policy map to an interface.

```text
R1(config)# class-map [match-all | match-any] CLASS-MAP-NAME     ! default match-all
R1(config-cmap)# match protocol PROTOCOL
R1(config)# policy-map POLICY-MAP-NAME
R1(config-pmap)# class CLASS-MAP-NAME
R1(config-pmap-c)# set ip dscp DSCP-VALUE
R1(config-pmap-c)# priority percent PERCENT        ! LLQ priority queue
R1(config-pmap-c)# bandwidth percent PERCENT       ! minimum bandwidth, not priority
R1(config-if)# service-policy {input | output} POLICY-MAP-NAME
```

Traffic that matches no class isn't marked and gets no special treatment.
