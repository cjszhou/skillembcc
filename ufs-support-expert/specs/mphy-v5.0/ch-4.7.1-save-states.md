---
spec: M-PHY
spec_version: "v5.0"
section: "4.7.1"
title: "4.7.1 SAVE States"
parent_sections: ["4 Architecture and Operation", "4.7 FSM State Descriptions"]
pdf_pages: "47-53"
printed_pages: "27-33"
has_tables: true
figures: ["10", "11", "12"]
---

# 4.7.1 SAVE States

This section specifies the five power-saving states, STALL, SLEEP, HIBERN8, DISABLED, and UNPOWERED.

##### 4.7.1.1 STALL

STALL is the power saving state in HS-MODE. STALL is mandatory for a MODULE that supports HS-MODE. In this state, the M-RX shall not be terminated, while the M-TX shall drive DIF-N. This ACTIVATED state is intended for power savings without a severe penalty on HS-BURST start-up time, in order to enable fast and efficient BURST cycles. This state is exited to HS-BURST by a LINE transition to DIF-P. Entering STALL can occur from HIBERN8, LINE-RESET, or SLEEP. See Section 4.7.1.3, Section 4.7.4.2, Section 4.7.4.1, and Section 4.7.1.2, respectively. A MODULE shall disclose, via a capability attribute, the minimum time it requires in STALL prior to starting a new BURST. See Section 7.4. The output resistance of the M-TX shall be RSE_TX until the end of the M-RX termination disable time. Afterwards, the M-TX output resistance can be switched from RSE_TX to RSE_PO_TX. Leaving STALL state, the M-TX output resistance shall be RSE_TX before the transition to DIF-P. See Section 5.1.1.3.

##### 4.7.1.2 SLEEP

SLEEP is the power saving state of LS-MODE. SLEEP is mandatory for a MODULE. The M-RX shall not be terminated, and the M-TX shall drive DIF-N. This state allows the lowest power consumption of all ACTIVATED states. This state is exited to LS-BURST by a LINE transition to DIF-P. Entering SLEEP can occur from HIBERN8, LINE-RESET, or STALL. See Section 4.7.1.3, Section 4.7.4.2, Section 4.7.4.1, and Section 4.7.1.1, respectively. A MODULE shall disclose to the protocol, via a capability attribute, the minimum time it requires in SLEEP prior to starting a new BURST. See Section 7.4. The output resistance of the M-TX shall be RSE_TX until the end of the M-RX termination disable time. Afterwards, the M-TX output resistance can be switched from RSE_TX to RSE_PO_TX by evaluation of the optional TX_Min_SLEEP_NoConfig_Time or TX_Min_STALL_NoConfig_Time configuration attributes. Leaving SLEEP state, the M-TX output resistance shall be RSE_TX before the transition to DIF-P. See Section 5.1.1.3.

##### 4.7.1.3 HIBERN8

HIBERN8 state enables ultra-low power consumption, while maintaining the configuration settings. A MODULE shall support HIBERN8. The M-TX shall be high-impedance in HIBERN8, while the M-RX shall hold the LINE at DIF-Z. Under these conditions, the M-RX is considered to be in squelch. When entering HIBERN8 from LS-MODE or HS-MODE, the Protocol Layer shall not request a MODULE exit HIBERN8 before a minimum period in HIBERN8 of THIBERN8, which is defined as the larger of local TX_Hibern8Time_Capability and remote RX_Hibern8Time_Capability. If the local M-TX supports the Advanced Granularity Capability, then THIBERN8 shall be calculated as described in Table 5. If the remote M- RX supports for the Advanced Granularity Capability and the RX_Advanced_Hibern8Time_Capability is smaller than the RX_Hibern8Time Capability, it shall be used for the calculation of THIBERN8 as shown in Table 5. Upon state transition from SLEEP/STALL to HIBERN8, the LINE state(s) before observing DIF-Z shall not be interpreted as a HIBERN8 exit condition. For each LANE entering HIBERN8 from ACTIVATED, the protocol shall ensure M-RX enters HIBERN8 before M-TX. The local M-TX shall drive DIF-N for a period of TACTIVATE on exit of HIBERN8 with de-emphasis disabled. The output resistance of the M-TX shall be RSE_TX during this period. TACTIVATE shall conform to RX_Min_ActivateTime_Capability of the remote M-RX, if the Advanced Granularity Capability is not supported. If the remote M-RX supports for the Advanced Granularity Capability and the RX_Advanced_Min_ActivateTime_Capability is smaller than the RX_Min_ActivateTime_Capability, it shall be used for the calculation of TACTIVATE as shown in Table 5. For embedded HIBERN8 exit control, the M-RX needs to detect a non-squelch state for a LINE transition to DIF-N. A Type-I MODULE shall use embedded HIBERN8 exit control. For a Type-II MODULE, HIBERN8 exit control can be embedded or, alternatively, by use of auxiliary control signals. Note that squelch detection is only utilized in HIBERN8, so this function can be disabled for all other states. A LANE MODULE becomes ACTIVATED on exit of HIBERN8, and shall return to the power saving state of the configured operating mode and be ready for a BURST within TACTIVATE.

|  | THIBERN8 | TACTIVATE DIF-N |  |
|---|---|---|---|
|  |  |  |  |
|  |  |  | Ready for BURST |
|  | DIF-Z HIBERN8 |  |  |
| DISABLED |  | SLEEP | SLEEP or LS-BURST |
|  |  | STALL | STALL or HS-BURST |
| SLEEP |  |  |  |
|  |  |  |  |
| STALL |  |  |  |
|  |  |  |  |
|  |  |  |  |

Entry to HIBERN8 from SLEEP or STALL only with RCT for Type-II, or Type-I

![Figure 10 — Entry and Exit of HIBERN8](images/fig-10.png)

**Figure 10 — Entry and Exit of HIBERN8**

Entering HIBERN8 can occur from STALL, SLEEP, and DISABLED states. Entry of HIBERN8 from STALL or SLEEP state is controlled via configuration (see Table 40). The mechanism is specified in Section 4.7.4.2. Therefore, HIBERN8 is always entered from a DIF-N LINE state. Entering HIBERN8 from DISABLED does not typically happen simultaneously for the M-TX and the M-RX in a LANE because it depends on independent timings of RESET signals on each side of the LANE. Signals and states before, during, and after HIBERN8 state are illustrated in Figure 10. When entering HIBERN8 is requested by an RCT immediately following a transition from a BURST state to a SAVE state, additional timings apply. After issuing TOB, the M-TX shall drive the LINE with DIF-N for THIBERN8_ENTER_TX. The M-RX shall begin driving the LINE to DIF-Z within THIBERN8_ENTER_RX after detection of TOB.


**Table 5 — THIBERN8 and TACTIVATE Capabilities and Parameters**
| Attribute or Parameter | Value | Units |
|---|---|---|
| RX_Advanced_Granularity_Capability | 4, 8, 16, 32 | µs |
| RX_Advanced_Hibern8Time_Capability | 1 to 128 | n/a |
| RX_Advanced_Min_ActivateTime_Capa bility | 1 to 14 | n/a |
| RX_Min_ActivateTime_Capability | 1 to 4 | 100 µs |
| TX_Advanced_Granularity | 1 to 15 | n/a |
| TX_Advanced_Granularity_Capability | 4, 8, 16, 32 | µs |
| TX_Advanced_Hibern8Time_Capability | 1 to 128 | n/a |
| TX_Min_ActivateTime | IF (Tx_ResetMode = HS_MODE) 1 to 4 ELSE 1 to 15 | 100 µs |
| TACTIVATE | IF (RX_Advanced_Granularity_Capability[0] = 1) TACTIVATE_RX = MIN(RX_Min_ActivateTime_Capability * 100, RX_Advanced_Min_ActivateTime_Capability * 2(2'b10 + RX_Advanced_Granularity_Capability[2:1])) ELSE TACTIVATE_RX = RX_Min_ActivateTime_Capability * 100 END TACTIVATE >= TACTIVATE_RX Set TX_Min_ActivateTime or TX_Advanced_Granularity such that TACTIVATE condition holds true: IF (TX_Advanced_Granularity_Step[0] = 1) TACTIVATE = TX_Advanced_Granularity * 2(2'b10 + TX_Advanced_Granularity_Step[2:1]) ELSE TACTIVATE = TX_Min_ActivateTime * 100 END | µs |
| THIBERN8 | IF (RX_Advanced_Granularity_Capability[0] = 1) THIBERN8_RX = MIN(RX_Hibern8Time_Capability * 100, RX_Advanced_Hibern8Time_Capability * 2(2'b10 + RX_Advanced_Granularity_Capability[2:1])) ELSE THIBERN8_RX = RX_Hibern8Time_Capability * 100 END IF (TX_Advanced_Granularity_Capability[0] = 1) THIBERN8_TX = MIN(TX_Hibern8Time_Capability * 100, TX_Advanced_Hibern8Time_Capability * 2(2'b10 + TX_Advanced_Granularity_Capability[2:1])) ELSE THIBERN8_TX = TX_Hibern8Time_Capability * 100 END THIBERN8 >= MAX(THIBERN8_RX, THIBERN8_TX) | µs |


##### 4.7.1.4 DISABLED

DISABLED is a POWERED state, while MODULE operation is disabled by a RESET signal. When DISABLED, an M-TX shall be high impedance, and an M-RX shall keep the LINE at DIF-Z. All configuration settings shall be reset to default values. LANE operation cannot be (re-)established via LINE signaling. For a Type I state machine, entry into and exit from DISABLED state occurs with RESET, which is typically a Power-on Reset (POR). For a Type II MODULE, entry and exit of DISABLED state are controlled by asserting or de-asserting the local RESET with a POR signal or through the Protocol Interface.

##### 4.7.1.5 UNPOWERED

UNPOWERED is the state of a MODULE when the power supply is withdrawn. Both M-TX and M-RX shall be high-impedance while UNPOWERED. During UNPOWERED state the LINE level is undefined, except that the LINE voltages shall not exceed the safe operation voltage window, VPIN. All configuration settings are lost. During powering-up, a MODULE shall exit into DISABLED state on the assertion of a RESET signal. This is typically a Power-on Reset signal.

###### 4.7.1.5.1 Power-Up Cycle

When the power supply comes up on a MODULE, the RESET signal shall drive the MODULE into DISABLED. This RESET is typically derived from the system POR. During power-up, until shortly after the assertion of RESET, an M-TX may temporarily expose a lower impedance. However, a Type-I M-TX shall not cause a differential level exceeding the squelch threshold until it drives a DIF-N to signal exit of HIBERN8. The LINE state becomes defined when the M-RX is POWERED and enters DISABLED state. In DISABLED state the M-TX is high-impedance, while the M-RX pulls the LINE state to DIF-Z. A MODULE remains DISABLED while the RESET signal is asserted. Default operating mode shall be chosen during DISABLED state. When the RESET signal is de-asserted following power-up, the MODULE shall enter HIBERN8. After Power On Reset, the M-TX enters HIBERN8. When the protocol changes the TX_HIBERN8_Control value to “EXIT” and issues a M-CTRL-CFGREADY.request to validate the newly set value of TX_HIBERN8_Control, the M-TX exits HIBERN8. For a Type II MODULE, using a local RESET through the Protocol InterFace, the local RESET shall not be de-asserted before the complementary LANE MODULE at the other side of the LINE has been DISABLED. The procedure for a Type I MODULE to exit from HIBERN8 following power-up is illustrated in Figure 11 and Figure 12. Before starting a data BURST, the M-TX initiating exit from HIBERN8 drives a DIF-N, and continues to drive DIF-N, until an M-RX of the same M-PORT detects DIF-N. Exit of HIBERN8 on the remote side remains a decision of the remote Protocol Layer, but is triggered by detection of HIBERN8 exit on the remote side M-RX. The remote M-RX in the initiating LANE shall not exit HIBERN8 until local RESET is de-asserted, and the M-RX has transitioned from DISABLED to HIBERN8. Note that the minimum THIBERN8 time does not apply for an M-RX following power-up. Detecting DIF-N on the local M-RX indicates that both ends of the LINK are operational, and have exited HIBERN8. Boundary conditions for multi-LANE behavior are provided in Section 4.9.

![Figure 11 — Lane Power Up](images/fig-11.png)

**Figure 11 — Lane Power Up**


![Figure 12 — Link Power Up](images/fig-12.png)

**Figure 12 — Link Power Up**

