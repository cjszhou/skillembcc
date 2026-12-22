---
spec: JESD220G
spec_version: "UFS 4.1"
section: "6.5"
title: "6.5 Reference Clock (cont’d)"
parent_sections: ["6 UFS Electrical: Clock, Reset, Signals And Supplies"]
pdf_pages: "47-48"
printed_pages: "27-28"
has_tables: false
figures: ["6.3", "6.4"]
---

# 6.5 Reference Clock (cont’d)

Device Receiver Device_PA_MinRxTrailingClocks bRefClkGatingWaitTime
REF_CLK Toggling
20 UIHS Device PACP_PWR_req FLRs MK2 Trailing FLRs TOB DIF-N RX DP/DN
REF_CLK
Device TX DP/DN

![Figure 6.3 — bRefClkGatingWaitTime](images/fig-6-3.png)

**Figure 6.3 — bRefClkGatingWaitTime**

UFS Host may start a timer when DME_POWERMODE.ind is received for HS-MODE to LS-MODE transition or DME_HIBERNATE_ENTER.ind is received for HS-MODE to HIBERN8 transition. In addition to bRefClkGatingWaitTime, Device PA_MinRxTrailingClocks and Host PA_MinRxTrailingClocks should be considered to determine when the reference clock may be stopped. In case of a transition from HS-MODE to HIBERN8 to reach the UFS-DeepSleep power mode, this constraint for turning off the reference clock shall be applied as well. Unipro layer defines re-initialization process using PA_INIT mechanism. See [MIPI-Unipro] for details. During this process both the sub-links may briefly enter LS-MODE before returning to HS-MODE. The reference clock shall not be gated during the entire PA_INIT procedure. The reference clock shall be turned ON and stably running before initiation of the state transition to STALL from a SLEEP or HIBERN8 state. Reference Clock shall not be gated in HS modes. Figure 6.4 shows clock rise time and fall time measurements.

![Figure 6.4 — Clock Input Levels, Rise Time, and Fall Time](images/fig-6-4.png)

**Figure 6.4 — Clock Input Levels, Rise Time, and Fall Time**

