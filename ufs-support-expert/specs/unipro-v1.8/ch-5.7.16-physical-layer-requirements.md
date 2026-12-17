---
spec: UniPro
spec_version: "v1.8"
section: "5.7.16"
title: "5.7.16 Physical Layer Requirements"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.7 PHY Adapter to MPHY Interaction"]
pdf_pages: "147-147"
printed_pages: "125-125"
has_tables: true
figures: []
---

# 5.7.16 Physical Layer Requirements

UniPro requires an M-PHY-based Physical Layer to fulfill the following requirements:
- All MODULEs are M-PHY Type-I MODULEs
- PWM-G1 is mandatory
- A Link has a minimum of one Lane per direction, and a maximum of four Lanes per direction
- All capabilities of all M-RXs are equal
- All capabilities of all M-TXs are equal
- All M-TXs within an M-PORT shall share the same reference clock
- The maximum duration of TLINE-RESET generated inside M-TX does not exceed 20ms
- The PA Layer shall permanently use TActivateControl = “ProtocolControlled”
- The capability PA_SaveConfigTime indicates the time that the peer requires in order to be able to
receive the next Burst. This includes M-PHY configuration and implementation specific timings induced by peer M-RX re-configuration. An M-PHY-based Physical Layer shall implement the Lane-to-Lane skew values defined in Table 22.


**Table 22 — Lane-to-Lane Skew Values for an M-PHY-Based Physical Layer**
| Parameter | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| TL2L_SKEW_HS_TX | 0 | 10 | UIHS | Lane-to-Lane Skew for an M-TX in HS_MODE and HS-G1 to HS-G3 (see [MIPI02]). |
| TL2L_SKEW_HSG4_TX | 0 | 20 | UIHS | Lane-to-Lane Skew for an M-TX in HS_MODE and HS-G4 |
| TL2L_SKEW_PWM_TX | 0 | 10 |  | TPWM_TX Lane-to-Lane Skew for an M-TX in PWM-MODE (see [MIPI02]). |
| TL2L_SKEW_HS_RX | 0 | 30 | UIHS | Lane-to-Lane Skew for an M-RX in HS_MODE and HS-G1 to HS-G3 (see [MIPI02]). |
| TL2L_SKEW_HSG4_RX | 0 | 60 | UIHS | Lane-to-Lane Skew for an M-RX in HS_MODE and HS-G4. |
| TL2L_SKEW_PWM_RX | 0 | 30 |  | TPWM_TX Lane-to-Lane Skew for an M-RX in PWM-MODE (see [MIPI02]). |

