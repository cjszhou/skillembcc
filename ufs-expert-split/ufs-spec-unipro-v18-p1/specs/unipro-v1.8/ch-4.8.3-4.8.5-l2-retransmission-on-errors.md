---
spec: UniPro
spec_version: "v1.8"
section: "4.8.3-4.8.5"
title: "4.8.3 L2 Retransmission on Errors ... 4.8.5 L2 Traffic Classes and Priorities"
parent_sections: ["4 Architecture Overview (informative)", "4.8 Data Link Layer (L2)"]
pdf_pages: "47-48"
printed_pages: "25-26"
has_tables: true
figures: []
---

# 4.8.3 L2 Retransmission on Errors

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | AFC |  |  | TC |  | CReq | Reserved |  |
| 0 | Frame Seq. Number |  |  |  |  | Reserved |  |  | Credit Value |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

Occasional bit errors, e.g. due to thermal noise, or burst errors, e.g. due to EMI, occurring on the PHY are detected at the receiver. Data Frames contain Frame Sequence Numbers that are incremented in each successive Frame. Correctly received Data Frames are acknowledged by sending Acknowledgment Control Frames or AFC (Acknowledgment and Flow Control) Frames. AFC Frames inform the transmitter that all Data Frames up to a particular Frame Sequence Number have been properly received. This allows multiple Data Frames to be acknowledged by a single AFC Frame to improve bandwidth utilization. This feature is referred to as Group Acknowledgement. A transmitter is also notified by the receiver of CRC errors or certain other errors via Negative Acknowledgment Control (NAC) Frames. If the transmitter sends Data Frames, but receives neither an AFC nor a NAC Frame within a certain time interval, the transmitter will automatically retransmit, or “replay”, the unacknowledged Data Frames from a transmit-side buffer. Such timeouts can occur because AFC and NAC Frames can be lost or corrupted themselves, but are not covered by an acknowledgement or retransmission request scheme themselves.

#### 4.8.4 L2 Flow Control

One key L2 feature is the provision of link-level flow control. L2 flow control ensures that the transmitter knows how much buffer space is available at L2 of the receiving end of the Link – thus preventing L2 buffer overflow and thus avoiding data loss. A credit-based flow control mechanism is used whereby the receiver sends credit information (in the form of AFC Frames) to update credit information maintained at the transmitter.

#### 4.8.5 L2 Traffic Classes and Priorities

Another feature of the Data Link Layer is the multiplexing of Frames belonging to different Traffic Classes. UniPro currently supports two Traffic Classes called TC0 and TC1. Data Frames sent as TC1 have higher priority than Data Frames sent as TC0. Control Frames such as NAC have an even higher priority.

##### 4.8.5.1 Frame Preemption

The L2 transmitter can choose to interrupt or “preempt” an ongoing Data Frame transmission in order to send a higher priority Data Frame or Control Frame as soon as possible.

##### 4.8.5.2 Single-TC Devices

Each Traffic Class requires a certain amount of L2 buffering at both the transmit side (for retransmission) and the receive side (for CRC checking), UniPro thus also supports Devices that support only TC0. The presence of such a single-TC Device is automatically detected by its peer Device during Data Link Layer initialization (see Section 6.7). In this Specification, the upper layers of the UniPro stack are described as if TC0 and TC1 are both present because this is the most general and likely the most common case. Support for the missing TC in higher protocol layers can be optimized away in an implementation. A Single-TC Device only supports TC0. An Application running on top of a UniPro stack is responsible for using the appropriate TC. Note that support for a traffic class is on a per-Device basis, and not on a per-direction basis. Therefore, a Device that supports TC1 supports both sending and receiving TC1 data.
