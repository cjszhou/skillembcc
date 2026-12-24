---
spec: UniPro
spec_version: "v1.8"
section: "B.1.1"
title: "B.1.1 Timeout Mechanism"
parent_sections: ["Annex B Data Link Layer (informative)", "B.1 Reliability Scenarios"]
pdf_pages: "337-340"
printed_pages: "315-318"
has_tables: true
figures: ["119", "120", "121"]
---

# B.1.1 Timeout Mechanism

The TCx_REPLAY_TIMER operation is illustrated in Figure 119 for Traffic Class 0 without grouped acknowledgment. (DL_TC0OutAckThreshold set to zero).
- Here, local TX uses Traffic Class 0 for transmitting a Frame with Frame Sequence Number 0
(Frame#0) to peer RX and TC0_REPLAY_TIMER is started after sending the last symbol of Frame#0 (CRC symbol).
- Peer RX receives the Frame#0 and triggers peer TX to send AFC0#0 for Frame#0.
- Local RX receives the AFC0#0 Frame.
- TC0_REPLAY_TIMER is in running mode until the AFC0#0 is received (without an error). The
successful reception of AFC0#0 Frame resets the TC0_REPLAY_TIMER. Then the timer is in not running state (stop state) as there are no pending acknowledgments.


|  |
|---|
| SOF |
| TC0 #0 |
| EOF |
| CRC |
|  |
| SOF |
| TC0 #0 |
| EOF |
| CRC |
| AFC |
| TC0 #0 |
| CRC |


![Figure 119 — TC0 Replay Timer Operation for Simple ACK (No Grouping ACK)](images/fig-119.png)

**Figure 119 — TC0 Replay Timer Operation for Simple ACK (No Grouping ACK)**

The TC0_REPLAY_TIMER behavior for grouped acknowledgment is shown in Figure 120. Traffic Class 0 is used for illustration purposes though the same behavior is applicable to other Traffic Classes.
- TC0_REPLAY_TIMER is reset and started after sending the last symbol of Frame#0.
- While Frame #1 is being transmitted, TC0_REPLAY_TIMER is allowed to run.
- TC0_REPLAY_TIMER is reset and allowed to run after sending the last symbol of Frame#1.
- While Frame #2 is being transmitted, TC0_REPLAY_TIMER is allowed to run.
- TC0_REPLAY_TIMER is reset and allowed to run after sending the last symbol of Frame#2.
- Successful reception of AFC0#1 Frame (grouped acknowledgment for Frame#0 and Frame#1)
TC0_REPLAY_TIMER is reset and allowed to run since acknowledgment for Frame#2 is not yet received.
- Reception of AFC0#2 Frame by local RX resets and stops TC0_REPLAY_TIMER as there are no
unacknowledged Frames.


![Figure 120 — TC0 Replay Timer Operation for Grouped ACK](images/fig-120.png)

**Figure 120 — TC0 Replay Timer Operation for Grouped ACK**

Figure 121 shows TCx_REPLAY_TIMER behavior in case of preemption (TC0 is preempted by TC1).
- TC0_REPLAY_TIMER is reset and started after sending the last symbol of TC0 Frame#0.
- While TC0 Frame #1 is being transmitted, TC0_REPLAY_TIMER is allowed to run.
- The local TX preempts TC0 Frame #1 with a higher priority Frame, TC1 Frame #0.
- Since TC0 Frame #1 has not been acknowledged, TC0_REPLAY_TIMER continues to run.
- TC1_REPLAY_TIMER is reset and allowed to run after sending the last symbol of TC1 Frame#0.
- Since TC1 has no more Frames to send, TC0 resumes transmitting TC0 Frame#1 from its
preempted position.
- TC0_REPLAY_TIMER is reset and allowed to run after sending the last symbol of TC0 Frame#1.
- After successful reception of AFC1#0 Frame by the local RX, TC1_REPLAY_TIMER is stopped
as there are no unacknowledged Frames for TC1.
- After successful reception of AFC0#1 Frame by the local RX, TC0_REPLAY_TIMER is stopped

|  |  |  |  |
|---|---|---|---|
| SOF |  |  |  |
| TC0 #0 |  |  |  |
|  | SOF |  |  |
|  | TC0 #0 |  |  |
| EOF |  |  |  |
| CRC |  |  |  |
| SOF | EOF |  |  |
| TC0 #1 | CRC |  |  |
|  | SOF |  |  |
|  | TC0 #1 |  |  |
| SOF |  |  |  |
| TC1 #0 |  |  |  |
|  | SOF |  |  |
|  | TC1 #0 |  |  |
| EOF |  |  |  |
| CRC |  |  |  |
| COF | EOF |  |  |
| TC0 #1 | CRC |  |  |
|  | COF |  |  |
|  | TC0 #1 | AFC |  |
|  |  | TC1 #0 |  |
| EOF |  |  | AFC |
| CRC |  |  | TC1 #0 |
|  | EOF |  |  |
|  | CRC | CRC |  |
|  |  |  |  |
|  |  |  | CRC |
|  |  |  |  |
|  |  | AFC |  |
|  |  |  |  |
|  |  | TC0 #1 | AFC |
|  |  |  | TC0 #1 |
|  |  | CRC |  |
|  |  |  |  |
|  |  |  | CRC |
|  |  |  |  |

stopped.
stopped.

![Figure 121 — TCx Replay Timer Behavior During Preemption](images/fig-121.png)

**Figure 121 — TCx Replay Timer Behavior During Preemption**

B.1.2

#### B.1.2 Retransmission Mechanism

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
