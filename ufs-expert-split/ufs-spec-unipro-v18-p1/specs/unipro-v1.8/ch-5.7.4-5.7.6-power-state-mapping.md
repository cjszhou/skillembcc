---
spec: UniPro
spec_version: "v1.8"
section: "5.7.4-5.7.6"
title: "5.7.4 Power State Mapping ... 5.7.6 Trigger Mapping"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.7 PHY Adapter to MPHY Interaction"]
pdf_pages: "97-99"
printed_pages: "75-77"
has_tables: true
figures: []
---

# 5.7.4 Power State Mapping

The mapping between UniPro Power State and M-PHY power states is defined in Table 14.


**Table 14 — UniPro Power State to M-PHY State Mapping**
| UniPro Power Mode | UniPro Power State | M-PHY state |
|---|---|---|
| Fast_Mode | FAST_STATE | HS-BURST |
| FastAuto_Mode |  |  |
| Slow_Mode | SLOW_STATE | PWM-BURST |
| SlowAuto_Mode |  |  |
| FastAuto_Mode | SLEEP_STATE | STALL |
| SlowAuto_Mode |  | SLEEP |
| Hibernate_Mode | HIBERNATE_STATE | HIBERN8 |
| Off_Mode | OFF_STATE | UNPOWERED |

A UniPro Link may use any number of Lanes in SLOW_STATE and FAST_STATE. After the end of the burst, the PA Layer TX guarantees a minimum re-configuration time for the M-PHY before beginning a new burst. The minimum time values are obtained in the Link Startup Sequence (see Section 5.7.8.5), and cover both the local M-TX and the peer M-RX. The following three cases shall be detected: 1. HS burst ending with no configuration applied. The PA Layer shall wait for PA_StallNoConfigTime, starting from reception of a M-LANE-SaveState.indication primitive, before beginning a new burst (M-LANE-PREPARE.request). 2. PWM burst ending with no configuration applied. The PA Layer shall wait for PA_SleepNoConfigTime, starting from reception of a M-LANE-SaveState.indication primitive, before beginning a new burst (M-LANE-PREPARE.request). 3. HS burst or PWM burst ending with a new configuration applied to one, or both, Link directions. The PA Layer shall wait for PA_SaveConfigTime, starting from the moment when all MODULEs are in SAVE state, before beginning a new burst (M-LANE-PREPARE.request) or before issuing M-LANE-AdaptStart.request. PA_SaveConfigTime also applies in those cases where a new configuration for one or both Link directions does not differ from the old configuration. In all three cases above, the PA TX may end a burst on an extended EoB sequence <MK2, MK2> and add an extra guard time defined by PA_MK2ExtensionGuardBand between the next M-LANE-PREPARE.confirm and the M-LANE-SYMBOL.request for the <MK0>, Head-of-Burst. The PA Layer shall have a timer, HIBERNATE_TIMER, to ensure the minimum hibernate time, THIBERN8, (see [MIPI02]) is observed. The PA Layer shall set HIBERNATE_TIMER to PA_Hibern8Time when a M-TX enters HIBERN8. The PA Layer shall wait for HIBERNATE_TIMER to expire before performing an operation that would cause a M-TX to exit HIBERN8. A value of zero in PA_Hibern8Time shall disable HIBERNATE_TIMER. When waking-up a Lane from HIBERNATE_STATE, the PA Layer shall keep the M-TX in SLEEP_STATE for the period set in PA_TActivate. The value of PA_TActivate takes into account the peer M-RX’s TACTIVATE, as defined in [MIPI02], and possibly other system-specific timing issues.

#### 5.7.5 Error Mapping

The 3b4b_Error, 5b6b_Error, and RD_Error [MIPI02] errors reported by M-RX shall be indicated to the DL Layer with a PA_ERROR.ind primitive having PAErrorCode set to BAD_PHY_SYMBOL. The Res_Error error reported by M-RX shall be indicated to the DL Layer with a PA_ERROR.ind primitive having PAErrorCode set to UNMAPPED_PHY_ESC_SYMBOL. If the PA Layer receives an illegal PHY symbol or a sequence of two aligned PHY symbols not forming a valid PA_PDU, the PA Layer shall pass a PA_ERROR.ind primitive with PAErrorCode set to UNEXPECTED_PHY_ESC_SYMBOL to the DL Layer. A Lane receiving a dummy burst shall never report a PA_ERROR.ind. A PA_Error.ind shall be reported only after the PA Layer has acquired the Lane synchronization and until the last MK2 was received. Valid PHY symbol pairs after deskewing are listed below: <MK0, MK1>, <MK0, PA_PDU[7:0]>, <MK1, PA_PDU[7:0]>, <PA_PDU[15:0]>, <MK2, FLR>, <MK2, MK2>, <FLR, FLR> If scrambling is active: <MK3, FLR>, <MK3, PA_PDU[7:0]>, <PA_PDU[15:8], FLR> If skip pattern insertion has been requested from the peer: <MK4, MK4> Each received PA escaped PA_PDU with EscParam_PA other than PACP_BEGIN, TRG_UPR0, TRG_UPR1, or TRG_UPR2 shall be indicated to the DL Layer with a PA_ERROR.ind primitive having the PAErrorCode set to BAD_PA_PARAM.

#### 5.7.6 Trigger Mapping

UniPro trigger TRG_UPR0 has a 2-bit parameter representing the physical Lane number that the trigger was transmitted on. The mapping to ESC_PA and further to M-PHY symbols is shown in Table 15. The trigger is transmitted on all available Lanes with a unique parameter on each Lane.


**Table 15 — TRG_UPR0 Mapping**
| Physical Lane | EscParam | M-PHY Symbol Pair |
|---|---|---|
| 0 | 0x40 | <MK1, 0x40> |
| 1 | 0x41 | <MK1, 0x41> |
| 2 | 0x42 | <MK1, 0x42> |
| 3 | 0x43 | <MK1, 0x43> |

UniPro trigger TRG_UPR1 has a 4-bit parameter containing information regarding connected Lanes in a bitmap format. The bit n of the parameter shall be set to ‘1’ if a TRG_UPR0 has been received on Physical Lane n. TRG_UPR1 is mapped to an escaped PA_PDU with EscParam parameter set to 0x80 + C, where C is the 4-bit parameter of TRG_UPR1. Minimum and maximum values for C are 1 and 15, respectively. Table 16 shows examples for TRG_UPR1 mappings. The trigger is transmitted on all available Lanes with the same value of C.


**Table 16 — TRG_UPR1 Mapping Examples (Informative)**
| Lane information | Value of C | EscParam | M-PHY Symbol Pair |
|---|---|---|---|
| Lane 0 | 0b0001 | 0x81 | <MK1, 0x81> |
| Lane 0 and 1 | 0b0011 | 0x83 | <MK1, 0x83> |
| Lane 0, 1, 2, and 3 | 0b1111 | 0x8F | <MK1, 0x8F> |
| Lane 3 and 1 | 0b1010 | 0x8A | <MK1, 0x8A> |

UniPro trigger TRG_UPR2 is mapped to an escaped PA_PDU with EscParam set to 0xC0. This translates to <MK1, 0xC0>. The trigger is transmitted on all available Lanes. UniPro trigger TRG_EPR is mapped to PACP_EPR_ind (see Section 5.7.7.5). The trigger is transmitted as any PACP frame, i.e. following the normal Lane distribution rules.
