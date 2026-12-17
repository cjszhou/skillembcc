---
spec: M-PHY
spec_version: "v5.0"
section: "4.11.1-4.11.2"
title: "4.11.1 RX_EYEMON_Start Control ... 4.11.2 Clear Results"
parent_sections: ["4 Architecture and Operation", "4.11 Eye Monitor"]
pdf_pages: "74-75"
printed_pages: "54-55"
has_tables: false
figures: []
---

# 4.11.1 RX_EYEMON_Start Control

RX_EYEMON_Start is activated at the same time that RX_EYEMON_Enable is activated, at RCT. RX_EYEMON_Start is disabled in the following two cases:
- 
If RX_EYEMON_Tested_Count reaches or exceeds RX_EYEMON_Target_Test_Count. In this case, the PHY receiver should disable the RX_EYEMON_Start signal.
- 
If RX_EYEMON_Target_Test_Count = 0 (unlimited comparing case). In this case, RX_EYEMON_Start is kept high while RX_EYEMON_Enable = 1. When RX_EYEMON_Enable is set to 0 at RCT, RX_EYEMON_Start is cleared.

#### 4.11.2 Clear Results

Eye Monitor results are cleared before starting Eye Monitor measurement, either at the main FSM LINE-RESET or by a system reset. The Eye Monitor result data shall not be cleared by an unexpected state transition alone.
