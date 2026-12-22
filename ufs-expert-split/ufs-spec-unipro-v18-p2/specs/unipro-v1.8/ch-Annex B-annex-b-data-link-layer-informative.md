---
spec: UniPro
spec_version: "v1.8"
section: "Annex B"
title: "Annex B Data Link Layer (informative)"
parent_sections: []
pdf_pages: "337-337"
printed_pages: "315-315"
has_tables: true
figures: ["119"]
---

# Annex B Data Link Layer (informative)

B.1

### B.1 Reliability Scenarios

B.1.1

#### B.1.1 Timeout Mechanism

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

