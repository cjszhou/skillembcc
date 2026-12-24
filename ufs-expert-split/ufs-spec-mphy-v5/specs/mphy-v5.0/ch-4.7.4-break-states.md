---
spec: M-PHY
spec_version: "v5.0"
section: "4.7.4"
title: "4.7.4 BREAK States"
parent_sections: ["4 Architecture and Operation", "4.7 FSM State Descriptions"]
pdf_pages: "67-69"
printed_pages: "47-49"
has_tables: true
figures: ["17"]
---

# 4.7.4 BREAK States

BREAK states have special functions, which are entered by exceptional LINE sequences that do not occur during normal operating modes.

##### 4.7.4.1 LINE-RESET

This is the lowest level reset mechanism in order to reset the M-RX via the LINE during operation in case of malfunction. The duration of LINE-RESET depends on ResetMode (see Section 7.3.7). If ResetMode is LS_MODE, then parameter TLINE-RESET-LS applies. If ResetMode is HS_MODE, then parameter TLINE-RESET-HS applies. LINE-RESET can be initiated by the Protocol Layer on the M-TX side of a LINK using the M-CTRL-LINERESET.request primitive (see Section 7.3.9). A MODULE shall support LINE-RESET in all ACTIVATED states. Before issuing M-CTRL-LINERESET.request with TActivateControl set to “ProtocolControlled”, the Protocol Layer issues M-LANE-BurstEnd.request and waits for TACTIVATE after the M-TX has generated M-LANE-SaveState.indication. This condition ensures the M-TX drives DIF-N for at least TACTIVATE so that an M-RX, which might be in HIBERN8, is ACTIVATED before the LINE-RESET condition is driven. For LINE-RESET, the M-TX shall drive DIF-P for TLINE-RESET. After the Protocol Layer issues M-CTRL-LINERESET.request with TActivateControl set to “PhyControlled”, the M-TX drives DIF-N for TACTIVATE before driving the LINE-RESET condition. TACTIVATE is calculated as described in Table 5. An M-RX shall be reset when DIF-P is observed on the LINE for TLINE-RESET-DETECT-LS or TLINE-RESET-DETECT- HS. The timing of the LINE-RESET detection window depends on ResetMode. If ResetMode is LS_MODE, then parameter TLINE-RESET-DETECT-LS applies. If ResetMode is HS_MODE, then parameter TLINE-RESET-DETECT- HS applies. The LINE-RESET timer shall not rely on correct protocol operation. LINE-RESET exits to SLEEP o STALL on a transition to DIF-N. LINE-RESET shall reset all configuration settings to their respective default values as specified in Section 7.4.

![Figure 17 — LINE-RESET Timing](images/fig-17.png)

**Figure 17 — LINE-RESET Timing**



**Table 12 — LINE-RESET and HIBERN8 Timer Values**
| Parameter | Min. | Max. | Unit | Descriptions and Notes |
|---|---|---|---|---|
| TLINE-RESET-LS | 3.1 | – | ms | A maximum value of 20 ms may be set at the option of the protocol. (Informative) |
| TLINE-RESET-HS | 0.31 | – | ms | A maximum value of 20 ms may be set at the option of the protocol. (Informative) |
| TLINE-RESET-DETECT-LS | 1 | 3 | ms | – |
| TLINE-RESET-DETECT-HS | 0.1 | 0.3 | ms | – |
| THIBERN8_ENTER_TX | 50 | 1000 | ns | – |
| THIBERN8_ENTER_RX | – | 25 | ns | – |


##### 4.7.4.2 Re-Configuration Trigger (RCT)

A re-configuration trigger (RCT) is intended to provide a synchronous event upon which INLINE configuration attributes can be updated, ensuring MODULE attributes on both sides of a LANE remain consistent and interoperable. Both MODULEs shall detect an RCT. The Protocol Layer shall provide sufficient time to the LANE following an RCT to complete re-configuration before requesting a new BURST as defined in Section 7.4. All of the following conditions shall be fulfilled before a Re-Configuration Trigger is executed by a MODULE:
- 
A CFG-READY indication via the Protocol Interface (M-CTRL-CFGREADY.request)
- 
Entering or being in a SAVE state
