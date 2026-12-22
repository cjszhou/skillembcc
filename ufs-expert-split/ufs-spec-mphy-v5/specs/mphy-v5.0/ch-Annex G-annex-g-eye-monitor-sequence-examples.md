---
spec: M-PHY
spec_version: "v5.0"
section: "Annex G"
title: "Annex G Eye Monitor Sequence Examples"
parent_sections: []
pdf_pages: "235-236"
printed_pages: "215-216"
has_tables: true
figures: ["71", "72"]
---

# Annex G Eye Monitor Sequence Examples

Figure 71 illustrates the expected operating sequence for the Eye Monitor function. Note: The Eye Monitor function is specified in Section 5.2.2.5, and the EYEMON Attributes referenced in this section are defined in Table 45, Table 46, and Table 47.

|  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|
| Other State | STALL |  | BURST |  |  | STALL |
| RCT RCT |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  | Certain values for test |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  | Certain value for test |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
|  |  | Cleared to zero |  | Count Active | Hold Count |  |
|  |  |  |  |  |  |  |
|  |  | Cleared to zero |  | Count Active | Hold Count |  |
|  |  | Read Attribute |  |  |  |  |

RXDP/RXDN
RX_EYEMON_Enable
RX_EYEMON_Start
RX_EYEMON_Error_Count
RX_EYEMON_Tested_Count

![Figure 71 — Eye Monitor Operation](images/fig-71.png)

**Figure 71 — Eye Monitor Operation**

- 
First, attribute RX_EYEMON_Enable is set by RCT, and the Eye Monitor data path is activated. The M-RX shall not use any EYEMON configuration attribute while RX_EYEMON_Enable is disabled.
- 
RX_EYEMON_Start is activated at the same time as RCT, i.e., when RX_EYEMON_Enable is activated.
- 
Before RX_EYEMON_Enable is activated, the attributes RX_EYEMON_Timing_Steps, RX_EYEMON_Voltage_Steps, and RX_EYEMON_Target_Test_Counts shall be sent. They will be updated at the RCT.
- 
The Eye Monitor measurement is executed in the HS-Burst after evaluation is ready during RX_EYEMON_Start=1.
- 
When the Eye Monitor test is finished, RX_EYEMON_Start is cleared. The system should read the results when RX_EYEMON_Start=0.
- 
Lastly, RX_EYEMON_Enable is disabled by the RCT after finishing all operations. Note that HS-GEAR and RATE shall not be changed while RX_EYEMON_Enable=1. RX_EYEMON_Enable and other configurations are defined as INLINE-CR, which is asserted and de- asserted by RCT. While the Eye Monitor function is activated, the BURST state should be continued until the end of a single Eye Monitor measurement. Note that Hibern8 or STALL entry might interrupt the Eye Monitor measurement. The behavior in such a case is implementation-specific, but the measurement result data should be held until the next new measurement starts.
Figure 72 illustrates continuous Eye Monitor operations, i.e., repeatedly issuing RCT while dynamically changing the measurement offset settings. In this case, before each RCT is issued, the configurations for the next measurement are set; then, the configurations are updated at the RCT.

| STALL | HS-Burst |  |  | STALL HS-Burst |  |  |
|---|---|---|---|---|---|---|
| RCT RCT |  |  |  |  |  |  |
| H (Enable) |  |  |  |  |  |  |
| Certain value for test |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
| Certain values for test Certain values for test |  |  |  |  |  |  |
|  |  |  |  |  |  |  |
| Clear to zero |  | Count Active | Stop |  | Clear to zero | Count Active |
|  |  |  |  |  |  |  |
| Clear to zero |  | Count Active | Stop |  | Clear to zero | Count Active |

RXDP/RXDN
RX_EYEMON_Enable RX_EYEMON_ Target_Test_Count
RX_EYEMON_ Timing/Voltage_Steps RX_EYEMON_Start

![Figure 72 — Eye Monitor Continuous Operation](images/fig-72.png)

**Figure 72 — Eye Monitor Continuous Operation**

