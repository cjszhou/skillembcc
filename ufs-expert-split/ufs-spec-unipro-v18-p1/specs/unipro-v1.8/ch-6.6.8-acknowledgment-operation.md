---
spec: UniPro
spec_version: "v1.8"
section: "6.6.8"
title: "6.6.8 Acknowledgment Operation"
parent_sections: ["6 Data Link Layer (L2)", "6.6 Protocol Features"]
pdf_pages: "194-198"
printed_pages: "172-176"
has_tables: true
figures: ["69"]
---

# 6.6.8 Acknowledgment Operation

Each DL Layer Data Frame sent by the local transmitter shall be acknowledged either individually or in a group (an acknowledgment to more than one Frame, i.e., grouped acknowledgment) by the peer receiver. The peer receiver shall acknowledge Frames only when it receives Frames in good condition (see Section 6.6.10). The DL Layer shall drop a Frame in its entirety and not process the Frame in any way if the CRC checksum is incorrect or has an unexpected Frame Sequence Number and shall transmit a Negative Acknowledgment Control (NAC) Frame. If a Data Frame is received error-free (correct CRC symbol and with expected Frame Sequence Number), the receiver shall schedule an acknowledgment with the Frame Sequence Number of this Frame. As the DL Layer communicates flow control and acknowledgment in the same Frame (AFC Frame, see Section 6.5.4) the generation of AFC Frame for the pending acknowledgments may not be immediate and follow the AFC Frame generation rules (see Section 6.6.9). The AFC Frame contains current credit information of the receiver logical buffer and an acknowledgment with Frame Sequence Number of the last correctly received Frame for that Traffic Class. When a Frame Sequence Number is received in an AFC Frame, all Frames sent up to and including the Frame referenced by the Frame Sequence Number shall be considered acknowledged. During retransmission all flow control information shall be accepted (see Section 6.6.8.2). If a Frame is corrupted, i.e. CRC error, it is unreliable to depend on it to make any decision (to identify if it is a TC0 or TC1, Data Frame or a Control Frame). There is a dedicated AFC Frame for each Traffic Class (AFC0 for TC0 and AFC1 for TC1).
The following sections provide information on Frame Sequence Number and acknowledgment timeout operation.

##### 6.6.8.1 Frame Sequence Number Identification

A 5-bit Frame Sequence Number shall be used with each Data Frame. The Frame Sequence Number is a part of EOF_EVEN/EOF_ODD symbol. Each Traffic Class (TC) shall use its own Frame Sequence Numbers independently of other TCs, i.e., the Frame Sequence Numbers shall not be shared among TCs. The range of Frame Sequence Numbers is from 0 to 31 for each TC. The Frame Sequence Number shall be transmitted within an AFC Frame (see Section 6.5.4.1) of the corresponding TC to acknowledge correctly received Frames. A wrap around mechanism shall be used so that once the Frame Sequence Number of a Data Frame that belongs to a given TC reaches thirty-one it shall roll over and repeat the Frame Sequence Number from 0 for the next Data Frame for that TC. Frame Sequence Numbers shall have the following characteristics:
- A separate Frame Sequence Number is available for each Traffic Class.
- The valid range is from 0 to 31.
- The Frame Sequence Number is incremented with transmission of a Frame of that Traffic Class.
The Frame Sequence Number wrap around mechanism shall be ensured.
- When reset, the first transmitted Data Frame in every traffic class shall start with Frame Sequence
Number 0.
- When reset, the last good Frame Sequence Number received shall be set to 31. The next expected
receive Frame Sequence Number shall be 0.
- When a Data Frame of a Traffic Class with an expected Frame Sequence Number is correctly
received, the Frame Sequence Number shall be incremented. The Frame Sequence Number wrap around mechanism shall be ensured. The incrementing Frame Sequence Number with its wrapping mechanism supports a maximum of 16 outstanding Frames for grouped acknowledgment at any time for each Traffic Class. The limit of sixteen outstanding Frames is due to the fact that the DL Layer shall guarantee in order delivery and shall detect replayed Frames.

##### 6.6.8.2 Retransmission and Frame Acknowledgment Timeout Mechanism

A dedicated replay timer (TCx_REPLAY_TIMER) shall be provided for each Traffic Class (TC0 and TC1) to identify unacknowledged transmitted Frames. This replay timer shall not be reset if AFCx Frames are received for previously acknowledged Frames and there is at least one unacknowledged Frame in the logical buffer. The timer guards against the possibility of an AFC or a NAC Frame encountered errors and were discarded. During Data Frame retransmission, the payload and Frame Sequence Numbers shall be identical to the original transmission per Traffic Class. The retransmission shall be processed according to the arbitration scheme. When Frames are being retransmitted, they shall be all transmitted sequentially, even when an acknowledgment for a Frame under a retransmission or still to be retransmitted is received. If an AFCx (where x is 0 for TC0, 1 for TC1) Frame is received, then the Frame Sequence Number in the AFCx Frame is compared to the last sent Data Frames or up to the previously retransmitted Frame (considering wrap around mechanism and allowed maximum number of outstanding Frames) in order to accept it. If the Frame Sequence Number in the AFCx Frame is either not in the outstanding Frames, or greater than the last (re)transmitted Data Frame of the corresponding TC, then flow control information shall be accepted but the acknowledgment information in the AFCx Frame shall be considered as outdated and discarded. The following example illustrates this case for TC0:
- Local RX receives AFC0#3 Frame
- Local TX sends Frames TC0Frame#4, TC0Frame#5, TC0Frame#6 and TC0Frame#7
- Local TX triggers retransmission due to timeout (last acknowledged Frame was TC0Frame#3)
- Local TX triggers PA_INIT.req
- After confirmation by PA_INIT.cnf_L Service Primitive, the local TX starts transmission of a
NAC Frame with the RReq bit set according to parameter PAReverseLinkInitialized, and then sends an AFC Frame (current information on flow control and acknowledgment status) for TC1.
- As there are no outstanding TC1 Data Frames, the local TX do not send any TC1 Data Frames
- Local TX sends AFC (current information on flow control and acknowledgment status) for TC0
- Local TX starts replaying Frame from TC0Frame#4 to TC0Frame#7
- During TC0Frame #4 replay, local RX receives AFC0#7 Frame
- The local RX accepts flow control information but discards acknowledgment information from
AFC0#7 Frame and continue with the replay (TC0Frame#4, TC0Frame#5, TC0Frame#6, and TC0Frame#7) If the TCx_REPLAY_TIMER expires for a given TCx Data Frame without receiving an acknowledgment, i.e., the Frame is assumed not successfully transmitted, then the DL Layer shall trigger PA_INIT.req Service Primitive, and enable NAC transmission. After receiving PA_INIT.cnf_L with the parameter PAReverseLinkInitialized set to FALSE, the DL Layer shall transmit a NAC Frame with the RReq bit set to ‘1’. After receiving PA_INIT.cnf_L with the parameter PAReverseLinkInitialized set to TRUE, the DL Layer shall transmit a NAC Frame with the RReq bit cleared to ‘0’, then an AFC Frame (current information on flow control and acknowledgment status) for TC1, then all unacknowledged Data Frames, if any, of TC1, then an AFC Frame (with current flow control and acknowledgment status) for TC0, and then all unacknowledged Data Frames, if any, of TC0. If a NAC Frame is detected during the transmission of any Data Frame then the transmitter shall stop current Data Frame transmission if the EOF_EVEN or EOF_ODD symbol was not sent yet. If the EOF_EVEN or EOF_ODD symbol is sent this Frame shall not be stopped. If a NAC Frame is detected during the transmission of any Control Frame then the transmitter shall not stop the Control Frame under transmission. The receiver of a NAC Frame shall perform the following sequence: The receiver shall trigger PA_INIT.req of the PHY Adapter Layer if the RReq bit in the NAC Frame is set to ‘1’. If PA_INIT.req is triggered, then the TX shall wait for PA_INIT.cnf_L before continuing with the sequence. The DL Layer shall trigger PA_LANE_ALIGN.req Service Primitive of the PHY Adapter Layer if the RReq bit in the NAC Frame is set to ‘0’. Only after the reception of the primitive PA_LANE_ALIGN.cnf_L will the sequence continue. After PA_INIT or PA_LANE_ALIGN, AFC Frames and all unacknowledged Data Frames, if any, for all TCs shall be transmitted according to the priority scheme. Retransmitted lower priority Frames can be preempted by higher-priority non-replayed Frames. The retransmission of a Frame shall be detected in the receiver by comparing the received Frame Sequence Number with the expected Frame Sequence Number. If the received Frame Sequence Number is not an expected one, then it shall be compared with last sixteen Frame Sequence Numbers prior to the expected Frame Sequence Number. If any one of that is matching to the correctly received Frame Sequence Number, then the received Frame shall be identified as a retransmitted Frame and shall be discarded. In any case, whether the Frame is identified as a retransmitted Frame or not, an acknowledgment shall be scheduled either individually or in a group for each correctly received Data Frame. The replay timer (TCx_REPLAY_TIMER, where x = 0 or 1) guards against losing AFC or NAC Frame detection. The Frame acknowledge timer (AFCx_REQUEST_TIMER) shall guarantee that the peer transmitter schedules an AFC Frame before the transmitter TCx_REPLAY_TIMER expires. The DL_TCxReplayTimeOutVal and the DL_AFCxReqTimeOutVal for a TC shall be programmed such that this is the case. An illustration of the Frame acknowledge timer and replay timer for TC0 is given in Figure 69. Initially both timers are in a reset state, they are stopped. The local TX sends TC0 Frame#0 to peer RX and starts TC0_REPLAY_TIMER. The peer RX starts AFC0_REQUEST_TIMER after reception of TC0 Frame#0. After some time, the peer TX sends AFC0#0 acknowledging TC0 Frame#0, resets and stops AFC0_REQUEST_TIMER. The timer operations for TC1 are similar to TC0.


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


![Figure 69 — Definition of Frame Acknowledgment Timer and Replay Timer for TC0](images/fig-69.png)

**Figure 69 — Definition of Frame Acknowledgment Timer and Replay Timer for TC0**

TCx_REPLAY_TIMER shall be reset when at least one of the following conditions is valid:
- with the transmission of the last symbol of a TCx Data Frame (CRC symbol)
- with the reception of a correct AFCx Frame which acknowledges at least one unacknowledged
Data Frame
- with the reception of a correct NAC Frame
- with the expiration of TCx_REPLAY_TIMER
TCx_REPLAY_TIMER shall run when all of the following conditions are valid:
- there exists at least one unacknowledged transmitted TCx Data Frame
- the DL Layer is not waiting for PA_INIT.cnf_L as a result of a request for PHY (re-)initialization
(PA_INIT.req) The TCx_REPLAY_TIMER should be stopped when any of the above TCx_REPLAY_TIMER run rules is not satisfied. AFCx_REQUEST_TIMER shall be reset when at least one of the following conditions is valid:
- with the reception of a correct TCx Data Frame
- with the reception of a correct NAC Frame
- with the transmission of an AFCx Frame
- with the expiration of AFCx_REQUEST_TIMER
This AFCx_REQUEST_TIMER shall run when the following condition is valid:
- there are unacknowledged received TCx Data Frames and the DL Layer is not waiting for
PA_INIT.cnf_L as a result of a request for PHY (re-)initialization (PA_INIT.req) The AFCx_REQUEST_TIMER should be stopped when the above AFCx_REQUEST_TIMER run rules are not satisfied. NOTE: With the expiration of the AFCx_REQUEST_TIMER the priority of the AFCx Frame is raised. See Section 6.6.4.
