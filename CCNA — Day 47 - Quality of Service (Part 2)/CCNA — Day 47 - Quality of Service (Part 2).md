# CCNA — Day 47: Quality of Service (Part 2)

## Classification and Marking

**Classification** answers “What kind of traffic is this?”

**Marking** answers “How will the next device recognise it?”

A device can classify traffic using an ACL, an existing marking or **NBAR (Network Based Application Recognition)**, which can inspect traffic up to Layer 7.

Marking sets a field in the frame or packet.

| Marking | Location | Size | Example for voice |
| --- | --- | ---: | --- |
| PCP / CoS | Layer 2: 802.1Q tag | 3 bits | PCP 5 |
| DSCP | Layer 3: IP header | 6 bits | EF (46) |

The same voice traffic can carry **both markings** because they occupy different fields.

## PCP / CoS

The **PCP (Priority Code Point)** field is a 3-bit field in the **802.1Q tag**.

It is also called **CoS (Class of Service)** and is defined by **IEEE 802.1p**.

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

IP phones mark call-signaling traffic as **PCP 3** and actual voice traffic as **PCP 5**.

**Best-effort** delivery provides no guarantee that traffic will be delivered or meet a particular QoS target.

## IP Precedence and DSCP

The IPv4 **ToS (Type of Service) byte** is used for Layer 3 QoS markings.

The older design used a 3-bit **IPP (IP Precedence)** field, giving 8 values.

The modern design uses:

```text
ToS byte

|------ DSCP: 6 bits ------|-- ECN: 2 bits --|
```

**DSCP** stands for **Differentiated Services Code Point**.

Six bits provide **64 possible values**, from 0 to 63.

### Follow Day 46’s voice packet

| Where | What happens to the marking |
| --- | --- |
| Phone → switch | The VLAN 20 tag carries PCP **5**. The IP packet can also carry DSCP **EF (46)**. |
| Router | The router removes the incoming Ethernet header, including its tag. DSCP stays in the IP header unless policy changes it. |
| Congested WAN link | A configured policy can match EF and serve the voice queue first. |

**PCP and DSCP can coexist.** Marking identifies traffic. Scheduling determines when it leaves.

## Choose a DSCP marking

| Group | Meaning | Purpose |
| --- | --- | --- |
| **DF** | Default Forwarding | Best effort, DSCP **0** |
| **EF** | Expedited Forwarding | Low loss, delay and jitter for traffic such as voice, DSCP **46** |
| **AF** | Assured Forwarding | Separate traffic class from drop precedence |
| **CS** | Class Selector | Preserve compatibility with IP Precedence |

## Assured Forwarding

Read **AFxy** as two separate decisions.

**x = traffic class** (1–4).

**y = drop precedence** (1–3). Within one class, higher y means greater risk of being dropped during congestion.

### Compare the digits

| Compare | Same | Different |
| --- | --- | --- |
| AF31 vs AF33 | Class 3 | AF33 is more likely to be dropped |
| AF33 vs AF43 | Drop precedence 3 | Class 3 vs class 4 |

**AF33 vs AF43:** the second digit is equal, but the queues can have different policies. You need the scheduling policy to know which goes first.

### Convert AF to decimal

**DSCP = 8x + 2y**

For **AF33**, calculate (8 × 3) + (2 × 3) = **30**.

| | Drop 1 | Drop 2 | Drop 3 |
| --- | ---: | ---: | ---: |
| **AF4x** | AF41 = 34 | AF42 = 36 | AF43 = 38 |
| **AF3x** | AF31 = 26 | AF32 = 28 | AF33 = 30 |
| **AF2x** | AF21 = 18 | AF22 = 20 | AF23 = 22 |
| **AF1x** | AF11 = 10 | AF12 = 12 | AF13 = 14 |

> **Memory aid:** **Increase the class by one, add 8. Increase drop precedence by one, add 2.** Start at AF11 = 10. AF33 = 10 + 16 + 4 = **30**.

## Class Selector

**CS (Class Selector)** provides backward compatibility with IP Precedence.

The additional DSCP bits are set to 0, preserving the original three IPP bits.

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

## Common DSCP Recommendations

**RFC 4594** provides recommendations for standard QoS markings, including:

| Traffic | Marking |
| --- | --- |
| Voice | **EF** |
| Interactive video | **AF4x** |
| Streaming video | **AF3x** |
| High-priority data | **AF2x** |
| Best effort | **DF** |

> **Memory aid:** **Voice gets EF. Video gets 4 or 3** — interactive AF4x, streaming AF3x. High-priority data gets AF2x. Best effort gets DF.

## Trust Boundaries

A **trust boundary** defines where the network begins trusting received QoS markings.

- trusted markings are forwarded without being changed
- untrusted markings are rewritten according to policy

When an IP phone is connected to a switchport, the trust boundary can be moved to the phone.

The phone's voice markings can be trusted while improperly marked traffic from the attached PC can be rewritten.

## Queuing and Scheduling

**Classification** decides which output queue receives a packet.

**Scheduling** decides which queue transmits next.

```text
                  ┌─ Voice queue ───┐
Classification ───┼─ Video queue ───┼─ Scheduler → Output link
                  └─ Data queue ────┘
```

**Weighted round-robin** services queues cyclically but gives more transmission opportunities to higher-priority queues.

**CBWFQ (Class-Based Weighted Fair Queuing)** uses weighted round-robin while guaranteeing each queue a configured minimum percentage of interface bandwidth during congestion.

## Low Latency Queuing

**LLQ (Low Latency Queuing)** gives selected traffic a strict-priority queue. A waiting voice packet can go next, but it can’t interrupt a frame already being transmitted. Limit the priority traffic during congestion so other queues still get service.

## Shaping vs Policing

Both **shaping** and **policing** control traffic rate.

| Method | Traffic above configured rate |
| --- | --- |
| **Shaping** | Buffers excess traffic in a queue and sends it later |
| **Policing** | Drops excess traffic, or can remark it depending on policy |

**Example:** a 10 Mbps burst hits a 5 Mbps limit. Once the burst allowance is exhausted, a shaper queues excess traffic if space remains. A policer drops or remarks it immediately. Shaping trades extra delay for fewer drops.
