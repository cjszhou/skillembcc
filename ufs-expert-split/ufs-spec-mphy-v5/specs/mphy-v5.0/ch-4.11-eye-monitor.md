---
spec: M-PHY
spec_version: "v5.0"
section: "4.11"
title: "4.11 Eye Monitor"
parent_sections: ["4 Architecture and Operation"]
pdf_pages: "74-74"
printed_pages: "54-54"
has_tables: false
figures: []
---

# 4.11 Eye Monitor

See Errata 01, Item 1 The Eye Monitor function enables the system to get information about the receiver margin after the equalizer. This function is optional, and is intendeds to improve testability and debuggability for high speed transaction. The Eye Monitor function should be activated during HS-Burst operation, and shall be done after ADAPT. The Eye Monitor function path is non-destructive to the normal data path, and doesn’t affect the main data even when the measurement is active. Eye Margin is confirmed by whether there’s an error between main data and Eye Monitor data sampled with voltage and/or timing offsets relative to the main data sampling point. During Eye Monitor measurement operation, the main data sampling point shall be taken properly, and assumed to be error free. When the receiver supports the Eye Monitor function, the EYEMON Capability Attributes in Table 45 are set in advance, and the test offset configurations (i.e., EYEMON Configuration Attributes) in Table 46 are set accordingly. The Eye Monitor function starts by activating RX_EYEMON_Enable at RCT. M-RX shall not use the EYEMON configuration attribute while RX_EYEMON_Enable is disabled. All offset and count settings are sent before RX_EYEMON_Enable is asserted. The Eye Monitor measurement is performed while the error count remains below 63 and the test count remains below the configuration set by the system. Once the error count reaches the maximum, or if the test count reaches RX_EYEMON_Target_Test_Count as set by the system, then the receiver stops the measurement and clears RX_EYEMON_Start. The system should watch RX_EYEMON_Start by polling and reading the results after the measurement. Once the measurement is completed, RX_EYEMON_Enable is cleared by RCT and the Eye Monitor function is disabled. For more detail regarding the setting sequence, see Annex G. The RX_EYEMON Configuration Attributes are shown in Table 46. See Errata 01, Item 2
