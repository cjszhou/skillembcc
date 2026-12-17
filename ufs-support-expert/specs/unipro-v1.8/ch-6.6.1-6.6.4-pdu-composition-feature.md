---
spec: UniPro
spec_version: "v1.8"
section: "6.6.1-6.6.4"
title: "6.6.1 PDU Composition Feature ... 6.6.4 Arbitration Scheme"
parent_sections: ["6 Data Link Layer (L2)", "6.6 Protocol Features"]
pdf_pages: "183-187"
printed_pages: "161-165"
has_tables: true
figures: ["62", "63", "64", "65"]
---

# 6.6.1 PDU Composition Feature

The upper layer PDU is encapsulated always in one DL Layer Frame. Each upper layer PDU shall be encapsulated in a separate DL Layer Frame. The upper layer shall provide a PDU of size that fits within the maximum Frame length allowed for TX in the DL Layer. The DL Layer sender adds a SOF control symbol as header for each upper layer PDU and an EOF_EVEN or EOF_ODD control symbol and the CRC symbol as trailer. The composition is shown in Figure 62 for an

![Figure 62 — Composition of PDU with Even Length DL_SDU](images/fig-62.png)

**Figure 62 — Composition of PDU with Even Length DL_SDU**


##### 6.6.1.1 Preemption

In order to reduce delays in the transmission of high priority Frames and to improve QoS in conjunction with upper layers, the DL Layer can insert high priority Frames within a low-priority Data Frame if the latter one is already in transmission. This functionality is known as preemption of a Frame. Support of preemption functionality is optional for the transmitter, whereas the receiver shall always be able to receive preempted and non-preempted Frames. DL_TxPreemptionCap defines if the transmit side of the Data Link Layer has preemption capability. If TRUE, the transmit side shall support preemption. If FALSE, the transmit side shall not support any case of preemption: Data Frames shall not be preempted by AFC Frames or NAC Frames; Data Frames of lower priorities shall not be preempted by Data Frames of higher priorities. The transmission of a preempted Frame shall be continued with a COF symbol, followed by a data symbol or an EOF_EVEN or EOF_ODD symbol for that Traffic Class. In addition, another pre-emption can occur back-to-back to the previous preempting Frame. Examples are shown as follows: … [TC0 SOF+DATA][AFC DATA+CRC][TC0 COF][TC1 SOF+DATA+EOF+CRC] [TC0 COF+EOF+CRC] … … [TC0 SOF+DATA][AFC DATA+CRC][TC1 SOF+DATA+EOF+CRC][TC0 COF+EOF+CRC] … … [TC0 SOF][TC1 SOF+DATA+EOF+CRC][TC1 SOF+DATA+EOF+CRC] [TC0 COF+DATA+EOF+CRC] … Figure 63 shows the case, where preemption is carried out in the middle of the low priority Data Frame for

![Figure 63 — Composition with Preemption (Traffic Class Y > X)](images/fig-63.png)

**Figure 63 — Composition with Preemption (Traffic Class Y > X)**

When implemented, the preemption allows a faster delivery of the high-priority Frames and prevents the Frames from being blocked by a low priority Frame. In contrast to that a system without preemption causes a higher latency to the high-priority Frame. Section B.2 highlights the effects of preemption in more detail.
The priority list for preemption is given in Section 6.6.4. The following rules shall be considered during preemption:
- The preemption shall not occur:
- between EOF_EVEN or EOF_ODD and CRC symbols
- within AFC and NAC Frames (including CRC symbols)
- The preemption may happen at any symbol boundary except where the above rule is valid

#### 6.6.2 PDU Decomposition Feature

The DL receiver removes the header (SOF symbol) and the trailer (EOF_EVEN or EOF_ODD symbol and CRC symbol) that have been added by the peer DL Layer from the incoming Frame and passes the DL_SDU to the upper layer if the CRC check is passed for the received Frame, the Frame Sequence Number is in the expected order and the received Frame is not a Frame that was already previously passed to the upper layer (retransmitted Frame). The decomposition without preemption is shown in Figure 64.

![Figure 64 — Decomposition with Even Length DL_SDU](images/fig-64.png)

**Figure 64 — Decomposition with Even Length DL_SDU**

In case of preemption also COF control symbols are removed before passing the Frame to the Network Layer. The correct and complete payload (without COF symbol) of a Frame is passed to the upper layer if the above

| SOF DL_SDU – Traffic Class X (Part 1) | SOF | DL_SDU – Traffic Class Y |  | EOF CRC | COF | DL_SDU – Traffic Class X (Part 2) | EOF CRC |
|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |
|  |  |  | Upper Layer PDU – Traffic Class X |  |  |  |  |
|  |  | Upper Layer PDU – Traffic Class Y |  |  |  |  |  |


![Figure 65 — Decomposition with Preemption](images/fig-65.png)

**Figure 65 — Decomposition with Preemption**


#### 6.6.3 Buffering Mechanism

A retransmission capability shall be provided in the transmitter per Traffic Class to retain Frames after transmission until they are acknowledged for that Traffic Class. This retention allows the Frames to be retransmitted if not successfully transmitted earlier. The following rules apply for all TC buffers:
- The upper layer PDU shall be available to DL Layer completely prior to Frame start.
- The DL Layer shall accept upper layer PDU only if it is capable of retransmitting it.
For any Traffic Class, the DL Layer implementation shall be able to retransmit any Frame it sent until the Frame is acknowledged. In addition, the DL Layer implementation shall be able to receive a Frame of the maximum payload size (DL_MTU) for any Traffic Class and shall not deliver to the upper layers data from a Frame with any of the errors defined in Section 6.4.3.1.

#### 6.6.4 Arbitration Scheme

Table 43 lists the DL Layer priority in descending order of priority for all Frame types.


**Table 43 — Supported Priorities**
| Priority | DL Layer Frame Name | Frame Type | Description |
|---|---|---|---|
| Highest Priority | NAC | Control | Negative Acknowledgment Control (NAC) Frame |
| – | AFC1 (promoted) | Control | Acknowledgment and Flow Control (AFC) Frame for Traffic Class 1 triggered by expiry of AFC1_REQUEST_TIMER, or by expiry of FC1_PROTECTION_TIMER, or due to reception of an AFC1 with CReq bit set to ‘1’, or when AFC1_REQUEST_TIMER is running, and a PA_DL_PAUSE.ind is received |
| – | AFC0 (promoted) | Control | Acknowledgment and Flow Control (AFC) Frame for Traffic Class 0 triggered by expiry of AFC0_REQUEST_TIMER, or by expiry of FC0_PROTECTION_TIMER, or due to reception of an AFC0 with CReq bit set to ‘1’, or when AFC0_REQUEST_TIMER is running, and a PA_DL_PAUSE.ind is received |
| – | AFC1 | Control | Acknowledgment and Flow Control (AFC) Frame for Traffic Class 1 triggered by conditions other than the conditions that trigger AFC1 (promoted) |
| – | TC1 | Data | Traffic Class 1 Data Frames |
| – | AFC0 | Control | Acknowledgment and Flow Control (AFC) Frame for Traffic Class 0 triggered by conditions other than the conditions that trigger AFC0 (promoted) |
| Lowest Priority | TC0 | Data | Traffic Class 0 Data Frames that can be used for traffic for which the latency is less critical |

