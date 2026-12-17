---
spec: UniPro
spec_version: "v1.8"
section: "6.6.5-6.6.6"
title: "6.6.5 Change of Certain Link Properties ... 6.6.6 TCx Data Frame Transmission"
parent_sections: ["6 Data Link Layer (L2)", "6.6 Protocol Features"]
pdf_pages: "187-188"
printed_pages: "165-166"
has_tables: true
figures: ["66"]
---

# 6.6.5 Change of Certain Link Properties

When there is a change of certain properties of the Link, i.e. power mode, number of active Lanes, etc. coordination between the PHY Adapter Layer (L1.5) and the Data Link Layer (L2) is necessary to ensure proper operation before, during and after the property is changed. Such coordination is orchestrated by the PHY Adapter Layer, when the need occurs, through the PA_DL_PAUSE.ind primitive. When PA_DL_PAUSE.ind is received, all Data Link Layer timers shall be stopped. The Data Link Layer may complete transmission of the current Frame. The Data Link Layer shall transmit pending, promoted AFC or NAC Frames before issuing PA_DL_PAUSE.rsp_L. The Frozen state shall be reached no later than after the transmission of any ongoing Frames. When the Frozen state is reached, the PA_DL_PAUSE.rsp_L shall be generated. After generating the PA_DL_PAUSE.rsp_L, the Data Link Layer shall not send any new Symbols to the PHY Adapter Layer. If Frames are not being transmitted, and there are no pending, promoted

|  |  |  |
|---|---|---|
| SOF |  |  |
| TC0 #0 |  |  |
|  | SOF |  |
|  | TC1 #0 |  |
|  |  |  |
|  |  | AFC |
|  |  | TC1 |
|  |  | CRC |
|  |  |  |
|  |  | AFC |
|  |  | TC0 |
|  |  | CRC |
|  |  |  |
|  | COF |  |
|  | TC1 #0 |  |
|  | EOF |  |
|  | CRC |  |
| COF |  |  |
| TC0 #0 |  |  |
| EOF |  |  |
| CRC |  |  |
|  |  |  |

Period where the may be generated
Period where the may be generated

![Figure 66 — Generation of PA_DL_PAUSE.rsp_L Example](images/fig-66.png)

**Figure 66 — Generation of PA_DL_PAUSE.rsp_L Example**

Figure 66 exemplifies the behavior previously described in the case where the PA_DL_PAUSE.ind is received when a TC1 Frame preempting a TC0 Frame is transmitted, and promoted AFCs are pending transmission. New TCx Frames are not transmitted, and the TC1 Frame is preempted by two promoted AFC Frames. Once the promoted AFC Frames have been transmitted, the TC1 Frame followed by the TC0 Frame are transmitted to completion. The completion times of TC0 and TC1 are shown in the figure. PA_DL_PAUSE.rsp_L can be transmitted any time between the start of the PA_DL_PAUSE.ind primitive and reception of the AFC Frame with CReq bit set to ‘1’, or after the transmission of the promoted AFC Frame, but not between the EOF and CRC of a Frame. Depending on implementation, the actual transmission of the promoted AFC Frames might be delayed after the reception of an AFC Frame with the CReq bit set to ‘1’. The transmission of the currently preempted TC0 Frame is completed and finally this marks the latest point in time where the PA_DL_PAUSE.rsp_L primitive is generated, if it was not already generated.
If the Frozen state is entered during the transmission of a Frame, when exiting the Frozen state and resuming normal operation that Frame shall be continued from the point of interruption. The PHY Adapter Layer indicates the operation has completed with a PA_DL_RESUME.ind primitive sent to the Data Link Layer. Upon reception of the primitive PA_DL_RESUME.ind, the Data Link Layer shall leave the Frozen state, shall resume normal operation and shall send any pending Frames according to the arbitration scheme. The DL Layer shall re-enable Frame transmission, reset and restart all timers. The DL Layer shall not generate a COF symbol, when resuming operation upon reception of the primitive PA_DL_RESUME.ind.

#### 6.6.6 TCx Data Frame Transmission

The following rules shall be applied for the transmission of a Data Frame for any Traffic Class:
- Frames shall be transmitted according to the arbitration scheme (see Section 6.6.4). Frames of
higher priority may preempt (see Section 6.6.1.1) a Data Frame of lower priority.
- A Data Frame shall only be started if the following conditions are satisfied:
- Enough credits are available to send the complete DL_SDU to the peer
- Number of unacknowledged Frames is less than sixteen
- The transmission of a preempted (see Section 6.6.1.1) Data Frame shall be continued with a COF
symbol.
