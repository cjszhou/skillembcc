---
spec: UniPro
spec_version: "v1.8"
section: "6.7"
title: "6.7 Data Link Layer Initialization"
parent_sections: ["6 Data Link Layer (L2)"]
pdf_pages: "201-202"
printed_pages: "179-180"
has_tables: true
figures: ["72"]
---

# 6.7 Data Link Layer Initialization

The Data Link Layer initialization consists of the initial credit exchange, and is the process of preparing the Link to execute its normal operation. The initial credit exchange is started when the DME generates the DL_LM_LINKSTARTUP.req or the DL_LM_HIBERNATE_EXIT.req primitive. Both primitives shall be called only when the DL has been previously enabled by the DME via DL_LM_ENABLE_LAYER.req and enabling has been confirmed via DL_LM_ENABLE_LAYER.cnf_L. After reception of the DL_LM_LINKSTARTUP.req or the DL_LM_HIBERNATE_EXIT.req primitive, the DL shall first transmit the AFC Frame for Traffic Class 1 (AFC1) and then transmit the AFC Frame for Traffic Class 0 (AFC0). Both AFC Frames shall have the CReq bit set. The Frame Sequence Number and the credit value carried by these two AFC Frames are the reset values of the last acknowledged Frame Sequence Number (31 as defined in Section 6.6.8) and number of accumulated credits A (the size of the receiving logical buffer in credit units as defined in Section 6.6.7) for the two Traffic Classes, respectively. As long as the first AFCx Frame was not received, the FCx_PROTECTION_TIMER runs (see Section 6.6.7). The FCx_PROTECTION_TIMER behavior (see Section 6.6.7), rules for AFC Frame transmission (see Section 6.6.9) and NAC Frame transmission (see Section 6.6.10) ensure reliable exchange of credits during initialization. If the DL Layer receives the first AFCx Frame with a flow control credit value of zero, DL_PeerTCxPresent shall be set to FALSE. If the DL Layer receives flow control credits greater than, or equal to, ten in the first received AFCx Frame, DL_PeerTCxPresent shall be set to TRUE. All other values of flow control credits received during the initial AFC exchange are not supported and results in a undefined behavior. When one AFCx Frame is received for each Traffic Class, the initial credit exchange and thus DL Layer initialization are considered complete and L2 shall be reported to the DME as operational by sending the DL_LM_LINKSTARTUP.cnf_L primitive. The number of credits received in the first AFC Frame for TCx shall be stored in DL_PeerTCxRxInitCreditVal. This value minus one shall define the upper bound of the valid value of DL_TCxTXFCThreshold as shown in Table 45. A UniPro implementation supporting only one Traffic Class shall implement TC0. Figure 72 illustrates the initial credit exchange procedure for TC0 and TC1 for the case of a receiver logical buffer size of sixteen credits and a value of nine in both DL_TC0TXFCThreshold and DL_TC1TXFCThreshold.

|  |  |  |  |  | Remote end not ready to receive data Remote end not ready to receive data |  | Sending an AFC1 with the CReq bit set to ‘1’ starts the FC1_PROTECTION_TIMER |  |
|---|---|---|---|---|---|---|---|---|
| TC0 TC1 | AFC |  | Sending an AFC1 with the CReq bit set to ‘1’ starts the FC1_PROTECTION_TIMER Sending an AFC0 with the CReq bit set to ‘1’ starts the FC0_PROTECTION_TIMER |  |  |  |  |  |
|  | CReq TC1 #31 |  |  |  |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  | AFC |  |  |  |  |  |  |  |
|  | CReq TC0 #31 |  |  |  |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
| After receiving an AFC1 with the CReq bit set to ‘1’, a normal AFC1 is sent After receiving an AFC0 with the CReq bit set to ‘1’, a normal AFC0 is sent |  | PA_INIT.req PA_INIT.cnf_L Sending an AFC1 with the CReq bit set to ‘1’ starts the FC1_PROTECTION_TIMER Sending an AFC0 with the CReq bit set to ‘1’ starts the FC0_PROTECTION_TIMER |  |  |  |  |  |  |
|  | NAC |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  | AFC |  |  |  |  |  |  |  |
|  | CReq TC1 #31 |  |  |  |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  | AFC |  |  |  |  | AFC |  |  |
|  | CReq TC0 #31 |  |  |  |  | CReq TC1 #31 |  |  |
|  |  |  |  |  |  |  |  | AFC |
|  |  |  |  |  |  |  |  | CReq TC1 #31 |
|  | CRC |  |  |  |  | CRC |  |  |
|  |  |  |  |  |  | AFC |  |  |
|  |  |  |  |  |  | CReq TC0 #31 |  | CRC |
|  |  |  |  |  |  |  |  | AFC |
|  |  |  |  |  |  |  |  | CReq TC0 #31 |
|  |  |  |  |  |  | CRC |  |  |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | CRC |
|  |  |  |  |  | Receiving credits ≥ DL_TC1TXFCThreshold stops the timer. Receiving credits ≥ DL_TC0TXFCThreshold stops the timer. L2 initialization complete. |  | Sending an AFC0 with the CReq bit set to ‘1’ starts the FC0_PROTECTION_TIMER |  |
|  | AFC |  |  |  |  |  |  |  |
|  | TC1 #31 |  |  |  |  |  |  |  |
|  |  |  |  | AFC |  |  |  |  |
|  |  |  |  | TC1 #31 |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  | AFC |  |  |  |  |  |  |  |
|  | TC0 #31 |  |  | CRC |  |  |  |  |
|  |  |  |  | AFC |  |  |  |  |
|  |  |  |  | TC0 #31 |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  | SOF |  |  |  |  |  |  |  |
|  | TC0 #0 |  |  | CRC |  |  |  |  |
|  |  |  |  | SOF |  |  |  |  |
|  |  |  |  | TC0 #0 |  |  |  |  |
|  | EOF |  |  |  |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  |  |  |  | EOF |  |  |  |  |
|  |  |  |  | CRC |  |  |  |  |
|  |  |  |  |  |  |  |  |  |


![Figure 72 — Initial Credit Exchange Example](images/fig-72.png)

**Figure 72 — Initial Credit Exchange Example**

