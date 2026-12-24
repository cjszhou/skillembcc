---
spec: UniPro
spec_version: "v1.8"
section: "6.5.4"
title: "6.5.4 Control Frames"
parent_sections: ["6 Data Link Layer (L2)", "6.5 Structure and Encoding of Protocol Data Units"]
pdf_pages: "182-183"
printed_pages: "160-161"
has_tables: true
figures: ["60", "61"]
---

# 6.5.4 Control Frames

For all Data Link Layer Control Frames, the following rules shall apply:
- The Data Link Layer Control Frames are protected by a CCITT CRC-16 [ITUT03] checksum.
- The Data Link Layer Control Frame information shall be used only when the CRC checksum is
correct.
- The Data Link Layer Control Frames shall not be preempted.

##### 6.5.4.1 Data Link Layer Acknowledgment and Flow Control Frame

The Data Link Layer Acknowledgment and Flow Control (AFC) Frame is used for acknowledging correctly received Data Frames and for exchanging flow control information of the corresponding Traffic Class. The AFC Frame shall always start with an AFC control symbol, which is followed by two data symbols. The AFC Frame includes the Traffic Class identification, Credit Transmit Request (CReq) bit, Frame Sequence Number and the flow control credit value. The acknowledgment (Frame Sequence Number) and flow control (Credit Value) information are assigned to the Traffic Class identified by the TC field. The AFC Frame fields shall be structured as shown in Figure

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | AFC |  |  | TC |  | CReq | Reserved |  |
| 0 | Frame Seq. Number |  |  |  |  | Reserved |  |  | Credit Value |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 60 — AFC Frame](images/fig-60.png)

**Figure 60 — AFC Frame**

The AFC Frame is used to exchange credit information and acknowledgments with the peer. The CReq bit in the AFCx symbol is used for requesting flow control information for the corresponding Traffic Class from the peer. The rules for requesting AFC Frame transmission are defined in Section 6.6.9. The Frame Sequence Number is defined with 5-bits that allows acknowledgments either individually or in a group (an acknowledgment to more than one Data Frame, but limited to sixteen, i.e. grouped acknowledgment) by the receiver per Traffic Class. See Section 6.6.8.1. The credit unit size in bytes is defined by DL_CreditUnitSize and the Credit Value field in AFC Frame is defined by DL_CreditValSizeBits. See Table 46. Therefore, an AFC Frame can convey credit information for a receiver buffer size up to maximum of 4 KB due to the required roll over functionality of the credit accumulator. The flow control credit does represent the total number of credits available since boot time and does not represent a relative number. During the Data Link Layer initialization phase the free space in buffer is communicated via the AFC Frames. More details are listed in Section 6.7. The reserved bits shall be set to ‘1’ when transmitting and shall be ignored at the receiver.

##### 6.5.4.2 Data Link Layer Negative Acknowledgment Control Frame

The Data Link Layer Negative Acknowledgment Control (NAC) Frame shall be sent when the receiver detects an error (see Section 6.6.10) in any Frame or if a Data Frame is received with a wrong Frame Sequence Number or if the reverse Link needs to be reinitialized. The NAC Frame length shall be two symbols. The NAC Frame fields shall be structured as shown in Figure 61. The NAC Frame contains a RReq

![Figure 61 — NAC Frame](images/fig-61.png)

**Figure 61 — NAC Frame**

The reserved bits shall be set to ‘1’ when transmitting and shall be ignored at the receiver.
