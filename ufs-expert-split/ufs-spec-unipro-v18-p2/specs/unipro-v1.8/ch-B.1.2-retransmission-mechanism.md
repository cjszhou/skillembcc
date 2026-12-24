---
spec: UniPro
spec_version: "v1.8"
section: "B.1.2"
title: "B.1.2 Retransmission Mechanism"
parent_sections: ["Annex B Data Link Layer (informative)", "B.1 Reliability Scenarios"]
pdf_pages: "340-349"
printed_pages: "318-327"
has_tables: true
figures: ["122", "123", "124", "125", "126", "127", "128", "129"]
---

# B.1.2 Retransmission Mechanism

Figure 122 illustrates retransmission due to the received NAC Frame by local RX, where TC0 and TC1 Frames are depicted respectively in white and gray color.
- The local TX sends TC0 Frame#0 and Frame#1. TC0_REPLAY_TIMER is reset and started after
sending the last symbol of Frame#1. The Forward Link carries no traffic from the local TX after sending TC0 Frame#1.
- The peer RX receives Frame#0 in good condition, and Frame#1 with an error (detected during
CRC checking). It discards the last Frame, i.e. Frame#1, and schedules an AFC Frame to acknowledge TC0 Frame#0, and a NAC Frame with the RReq bit set to ‘0’ (see 6.5.4.2 for NAC Frame details), which acknowledges correct reception of TC0 Frame#0.
- After reception of the AFC0 Frame by the local RX, the local RX resets and starts the
TC0_REPLAY_TIMER
- After reception of the NAC Frame by the local RX, the local RX resets and freezes the
TC0_REPLAY_TIMER, transmits AFC Frames for TC1 and TC0 and retransmits TC0 Frame#1. After retransmitting TC0 Frame#1 it resets and starts TC0_REPLAY_TIMER.
- Peer RX receives TC0 Frame#1 in good condition, this time, and sends an acknowledgment for
the Frame with AFC0#1 Frame.
- The local RX detects AFC0#1 Frame and stops the TC0_REPLAY_TIMER as there are no
pending acknowledgments.

|  |
|---|
| SOF |
| TC0 #0 |
| EOF |
| CRC |
| SOF |
| TC0 #1 |
| EOF |
| CRC |
|  |
|  |
| AFC |
| TC1 #31 |
| CRC |
| AFC |
| TC0 #31 |
| CRC |
| SOF |
| TC0 #1 |
| EOF |
| CRC |
|  |
| SOF |
| TC0 #0 |
| EOF |
| CRC |
| SOF |
| TC0 #1 |
| EOF |
| CRC |
| AFC |
| TC1 #31 |
| CRC |
| AFC |
| TC0 #31 |
| CRC |
| SOF |
| TC0 #1 |
| EOF |
| CRC |
| NAC |
| CRC |
| AFC |
| TC0 #1 |
| CRC |
| AFC |
| TC0 #0 |
| CRC |
| NAC |
| CRC |
| AFC |
| TC0 #1 |
| CRC |


![Figure 122 — Retransmission Triggered by NAC Frame](images/fig-122.png)

**Figure 122 — Retransmission Triggered by NAC Frame**

Figure 123 shows a scenario with two Traffic Classes, and depicts the case when a NAC Frame is received by the local RX due to bad Frame reception by the peer RX while the local TX is sending a Data Frame on the forward Link.
- The local TX sends TC0 Frame#0, Frame#1, Frame#2 and Frame#3. TC0_REPLAY_TIMER is
reset and started after finalization of each Frame
- The peer RX receives Frame#0 in good condition, and Frame#1 with an error (detected during
CRC checking). It schedules the transmission of the AFC#1 Frame and a NAC Frame with the RReq bit set to ‘0’ and discards all TC0 Data Frames until it receives TC0 Frame#1 error free.
- The reception of NAC Frame by the local RX stops the TC0 Frame #3 transmission (without
concluding the current Frame).
- Local TX transmits AFC Frames for TC1 and TC0 and starts retransmission of all
unacknowledged Data Frames in the priority order. In this illustration only TC0 traffic is depicted, hence it starts sending TC0 Frames from the oldest unacknowledged Frame (TC0 Frame#1) to the latest Frame (TC0 Frame#3) available in buffer.
- Peer RX receives the AFC1 Frame in good condition and activates the NAC Frame generation.
See Section 6.6.10 for more details.
- Peer RX receives TC0 Frame#2 and TC0 Frame#3 in good condition and sends an
acknowledgment with AFC0#3 Frame.
- The local RX detects the AFC0#3 Frame and stops the TC0_REPLAY_TIMER as there are no
pending acknowledgments.

|  |  |  |  |
|---|---|---|---|
| SOF |  |  |  |
| TC0 #0 |  |  |  |
|  |  |  | SOF |
|  |  |  | TC0 #0 |
| EOF |  |  |  |
| CRC |  |  |  |
| SOF |  |  | EOF |
| TC0 #1 |  |  | CRC |
|  |  |  | SOF |
|  |  |  | TC0 #1 |
| EOF |  |  |  |
| CRC |  |  |  |
|  |  |  | EOF |
|  |  |  | CRC |
|  |  |  |  |
| SOF |  |  |  |
| TC0 #2 |  |  |  |
|  |  |  | SOF |
|  |  |  | TC0 #2 |
| EOF |  |  |  |
| CRC |  |  |  |
|  | The current Frame transmission is stopped. AFC for TC1 and TC0 is transmitted. Any unacknowledged Frames are retransmitted. |  | EOF |
|  |  |  | CRC |
|  |  |  |  |
| SOF |  |  |  |
|  |  |  |  |
|  |  |  | SOF |
| AFC |  |  |  |
| TC1 #31 |  |  |  |
|  |  |  | AFC |
|  |  |  | TC1 #31 |
| CRC |  |  |  |
| AFC |  |  |  |
| TC0 #31 |  |  | CRC |
|  |  |  | AFC |
|  |  |  | TC0 #31 |
| CRC |  |  |  |
| SOF |  |  |  |
| TC0 #1 |  |  | CRC |
|  |  |  | SOF |
|  |  |  | TC0 #1 |
| EOF |  |  |  |
| CRC |  |  |  |
| SOF |  |  | EOF |
| TC0 #2 |  |  | CRC |
|  |  |  | SOF |
|  |  |  | TC0 #2 |
| EOF |  |  |  |
| CRC |  |  |  |
| SOF |  |  | EOF |
| TC0 #3 |  |  | CRC |
|  |  |  | SOF |
|  |  |  | TC0 #3 |
| EOF |  |  |  |
| CRC |  |  |  |
| in the TC0 TX buffer so the TC0_REPLAY_TIMER is stopped. |  | No unacknowledged Frames | EOF |
|  |  |  | CRC |
|  |  |  |  |
|  |  |  |  |


|  |  |  |
|---|---|---|
| AFC |  |  |
| TC0 #0 |  |  |
|  |  | AFC |
|  |  | TC0 #0 |
| CRC |  |  |
|  |  |  |
|  |  | CRC |
| NAC |  |  |
|  |  |  |
|  |  | NAC |
|  |  |  |
| CRC |  |  |
|  |  |  |
|  |  | CRC |
|  | TC0_REPLAY_TIMER is stopped on the receipt of the NAC Frame. |  |
| AFC |  |  |
| TC0 #3 |  |  |
|  |  | AFC |
|  |  | TC0 #3 |
| CRC |  |  |
|  |  |  |
|  |  | CRC |
|  |  |  |


![Figure 123 — Retransmission Triggered by NAC Frame while Stopping Current Frame](images/fig-123.png)

**Figure 123 — Retransmission Triggered by NAC Frame while Stopping Current Frame**

Figure 124 depicts the case where retransmission is triggered by expiration of TC0_REPLAY_TIMER.
- After sending TC0 Frame#16 the TC0_REPLAY_TIMER is reset and started waiting for an AFC0
Frame from peer TX by the local RX.
- The peer RX could not detect an EOF_EVEN or EOF_ODD symbol and CRC symbol, so it did
not send an AFC0 Frame.
- The local TX TC0_REPLAY_TIMER expires.
- The local TX triggers PHY initialization (not shown in the figure).
- After reception of PA_INIT.cnf_L with PAReverseLinkInitialized set to TRUE (not shown in the
figure), the local TX transmits NAC Frame with the RReq bit set to ‘0’.
- The local TX starts transmission first with the AFC Frames for TC1 and TC0 and then retransmits
TC0 Frame#16 as there are no unacknowledged TC1 Data Frames.
- The peer TX transmits AFC Frames for TC1 and TC0. It has no unacknowledged Data Frames for
TC1 and TC0 to send.
- The peer RX receives Frame#16.

|  |  |  |
|---|---|---|
|  | SOF |  |
|  | TC0 #16 |  |
|  |  | SOF |
|  |  | TC0 #16 |
|  | EOF |  |
|  | CRC |  |
|  |  | XXX |
|  |  | CRC |
| AFC transmission for prior TC1 transmission AFC transmission for prior TC0 transmission Retransmission of all Frames that have not been acknowledged | PA_INIT.req PA_INIT.cnf_L |  |
|  | NAC |  |
|  |  |  |
|  |  | NAC |
|  |  |  |
|  | CRC |  |
|  | AFC |  |
|  | TC1 #31 | CRC |
|  |  | AFC |
|  |  | TC1 #31 |
|  | CRC |  |
|  | AFC |  |
|  | TC0 #31 | CRC |
|  |  | AFC |
|  |  | TC0 #31 |
|  | CRC |  |
|  | SOF |  |
|  | TC0 #16 | CRC |
|  |  | SOF |
|  |  | TC0 #16 |
|  | EOF |  |
|  | CRC |  |
|  |  | EOF |
|  |  | CRC |
|  |  |  |


|  |
|---|
| AFC |
| TC0 #15 |
| CRC |
|  |
|  |
| AFC |
| TC1 #31 |
| CRC |
| AFC |
| TC0 #15 |
| CRC |
|  |
|  |
| AFC |
| TC0 #15 |
| CRC |
| AFC |
| TC1 #31 |
| CRC |
| AFC |
| TC0 #15 |
| CRC |


![Figure 124 — Retransmission Triggered by TC0_REPLAY_TIMER Expiration](images/fig-124.png)

**Figure 124 — Retransmission Triggered by TC0_REPLAY_TIMER Expiration**

Figure 125 depicts the scenario where the retransmission is caused by a wrong Frame Sequence Number.
- The local TX transmits TC0 Data Frames starting from Frame #16. An acknowledgment is
received for all Frames up to Frame#15 (sending of these Frames are not shown in the figure) that stops TC0_REPLAY_TIMER before Frame#16 is transmitted.
- The peer RX detects Frame#16 and Frame#18 but could not detect Frame#17. It recognizes the
wrong Frame Sequence Number when it received Frame#18 (while Frame#17 was expected).
- The peer RX discards all TC0 Data Frames from Frame#18 until it receives TC0 Frame#17 and
peer TX sends an AFC0#16 Frame and a NAC Frame with the RReq bit set to ‘0’.
- The local RX receives the AFC0#16 and the NAC Frame, transmits AFC Frames for TC1 and TC0
then starts retransmission of TC0 Frame#17 and the Frames that follow it (not shown in the figure).

|  |  |  |  |  |  |
|---|---|---|---|---|---|
| TC0_REPLAY_TIMER |  |  |  | AFC |  |
|  |  |  |  | TC0 #15 |  |
|  |  |  |  |  | AFC |
|  |  |  |  |  | TC0 #15 |
|  |  |  |  | CRC |  |
|  |  |  |  |  |  |
|  |  |  |  |  | CRC |
|  | SOF |  | SOF and/or EOF not detected Frame with unexpected Frame number is received. This Frame and all following Frames are discarded until aFrame with the expected Frame number is received. For indication toLocal a NAC Frame transmission is triggered. |  |  |
|  | TC0 #16 |  |  |  |  |
|  |  | SOF |  |  |  |
|  |  | TC0 #16 |  |  |  |
|  | EOF |  |  |  |  |
|  | CRC |  |  |  |  |
|  | SOF | EOF |  |  |  |
|  | TC0 #17 | CRC |  |  |  |
|  |  | XXX |  |  |  |
|  |  | TC0 #XX |  |  |  |
|  | EOF |  |  |  |  |
|  | CRC |  |  |  |  |
|  | SOF | XXX |  |  |  |
|  | TC0 #18 | CRC |  |  |  |
|  |  | SOF |  |  |  |
|  |  | TC0 #18 |  |  |  |
|  | EOF |  |  |  |  |
|  | CRC |  |  |  |  |
|  | SOF | EOF |  |  |  |
|  | TC0 #19 | CRC |  |  |  |
|  |  | SOF |  | AFC |  |
|  |  | TC0 #19 |  | TC0 #16 |  |
|  |  |  |  |  | AFC |
|  | EOF |  |  |  | TC0 #16 |
|  | CRC |  |  |  |  |
|  |  | EOF |  | CRC |  |
|  |  | CRC |  | NAC |  |
|  |  |  |  |  | CRC |
|  |  |  |  |  | NAC |
|  |  |  |  |  |  |
|  |  |  |  | CRC |  |
|  |  |  |  |  |  |
|  |  |  |  |  | CRC |
|  |  |  |  |  |  |
|  | AFC |  |  |  |  |
|  | TC1 #31 |  |  |  |  |
|  |  | AFC |  |  |  |
|  |  | TC1 #31 |  |  |  |
|  | CRC |  |  |  |  |
|  | AFC |  |  |  |  |
|  | TC0 #31 | CRC |  |  |  |
|  |  | AFC |  |  |  |
|  |  | TC0 #31 |  |  |  |
|  | CRC |  |  |  |  |
|  | SOF |  |  |  |  |
|  | TC0 #17 | CRC |  |  |  |
|  |  | SOF |  |  |  |
|  |  | TC0 #17 |  |  |  |
|  | EOF |  |  |  |  |
|  | CRC |  |  |  |  |
|  |  | EOF |  |  |  |
|  |  | CRC |  |  |  |
|  |  |  |  |  |  |


![Figure 125 — Retransmission Due to Wrong Frame Sequence Number](images/fig-125.png)

**Figure 125 — Retransmission Due to Wrong Frame Sequence Number**

Figure 126 depicts the scenario where NAC Frame transmission is triggered due to errors in AFC reception.
- The local TX starts sending TC0 Frame#1. TC0 Frame#1 is preempted by TC1 Frame#0 while the
former was in transmission.
- After transmitting TC1 Frame#0 completely, TC1_REPLAY_TIMER is reset and started and the
local TX continues with sending TC0 Frame#1 from its preempted position and then TC0 Frame#2.
- Meanwhile, the peer RX receives TC1 Frame#0 and peer TX sends acknowledgment for it with
the AFC1#0 Frame.
- The local RX detects this AFC1#0 Frame in error. Then the local TX sends a NAC Frame (RReq
bit set to ‘0’). The NAC Frame preempts TC0 Frame#2. After the NAC Frame is sent, the transmission of TC0 Frame#2 is continued from its preempted position.
- The peer RX detects the NAC Frame and peer TX transmits only the AFC1#0 and AFC0#1
Frames. There is no Data Frame retransmission from remote TX because there are no outstanding Frames at the peer TX.
- With the reception of the AFC1#0 Frame, the TC1_REPLAY_TIMER is stopped as there are no
unacknowledged Frames in the buffer. The reception of the AFC0#3 Frame (acknowledgment for TC0 Frame#3) stops the TC0_REPLAY_TIMER. The illustration also shows resetting and running of TC0_REPLAY_TIMER after sending each TC0 Frame.


![Figure 126 — No Retransmission Due to Error in AFC Reception](images/fig-126.png)

**Figure 126 — No Retransmission Due to Error in AFC Reception**

B.2

### B.2 Preemption Scenarios

B.2.1

#### B.2.1 Forward Link

Figure 127 explains the forward Link use-case. The TC0 is requested to transmit a bulk of data. Just after the TC0 Frame started on the Link a small Message, i.e. high priority request like IRQ, is requested to send over TC1. Figure 128 shows the further behavior of the Link without preemption. The transmission of the IRQ Message is delayed until the TC0 Frame is finalized. Figure 129 and Figure 130 show the behavior of the Link with preemption. Figure 129 shows that the IRQ Message preempts TC0 Frame transmission as it has a higher priority. After the IRQ Message is finalized the

| Upper Layer | DL |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |


| DL | Upper Layer |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |


![Figure 127 — Forward Link Use-Case](images/fig-127.png)

**Figure 127 — Forward Link Use-Case**


| Upper Layer | DL |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |


| DL | Upper Layer |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |


![Figure 128 — Forward Link Use-Case Without Preemption](images/fig-128.png)

**Figure 128 — Forward Link Use-Case Without Preemption**


| Upper Layer | DL |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |


| DL | Upper Layer |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |


![Figure 129 — Forward Link Use-Case with Preemption – Start of Preemption](images/fig-129.png)

**Figure 129 — Forward Link Use-Case with Preemption – Start of Preemption**

