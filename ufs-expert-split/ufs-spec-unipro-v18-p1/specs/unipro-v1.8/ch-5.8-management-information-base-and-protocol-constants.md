---
spec: UniPro
spec_version: "v1.8"
section: "5.8"
title: "5.8 Management Information Base and Protocol Constants"
parent_sections: ["5 PHY Adapter Layer (L1.5)"]
pdf_pages: "147-148"
printed_pages: "125-126"
has_tables: true
figures: []
---

# 5.8 Management Information Base and Protocol Constants

| Parameter | Values |  | Unit | Description |
|---|---|---|---|---|
| TL2L_SKEW_HS_TX | 0 | 10 | UIHS | Lane-to-Lane Skew for an M-TX in HS_MODE and HS-G1 to HS-G3 (see [MIPI02]). |
| TL2L_SKEW_HSG4_TX | 0 | 20 | UIHS | Lane-to-Lane Skew for an M-TX in HS_MODE and HS-G4 |
| TL2L_SKEW_PWM_TX | 0 | 10 |  | TPWM_TX Lane-to-Lane Skew for an M-TX in PWM-MODE (see [MIPI02]). |
| TL2L_SKEW_HS_RX | 0 | 30 | UIHS | Lane-to-Lane Skew for an M-RX in HS_MODE and HS-G1 to HS-G3 (see [MIPI02]). |
| TL2L_SKEW_HSG4_RX | 0 | 60 | UIHS | Lane-to-Lane Skew for an M-RX in HS_MODE and HS-G4. |
| TL2L_SKEW_PWM_RX | 0 | 30 |  | TPWM_TX Lane-to-Lane Skew for an M-RX in PWM-MODE (see [MIPI02]). |

Table 24, Table 25, and Table 26 show PHY Adapter Layer Attributes that may be accessed via PA_LM_GET and PA_LM_SET primitives. For the current version of UniPro, settable PHY Adapter Layer Attributes shall be set prior to normal operation, e.g. during system initialization. All PHY Adapter Layer Attributes should be readable. A PA_LM_GET.req to PA_ActiveTxDataLanes, PA_ActiveRxDataLanes, PA_PWRMode, PA_TxGear, PA_RxGear, PA_HSSeries, PA_Scrambling, PA_TxHsAdaptType, PA_TxTermination, and PA_RxTermination Attributes shall return the value of the currently active parameter of the Link. Therefore, the value returned from a PA_LM_GET.req of these Attributes is not necessarily the value that was previously set.
