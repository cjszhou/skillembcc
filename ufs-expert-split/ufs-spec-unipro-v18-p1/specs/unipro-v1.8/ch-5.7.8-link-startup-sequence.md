---
spec: UniPro
spec_version: "v1.8"
section: "5.7.8"
title: "5.7.8 Link Startup Sequence"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.7 PHY Adapter to MPHY Interaction"]
pdf_pages: "110-115"
printed_pages: "88-93"
has_tables: true
figures: ["41", "42", "43"]
---

# 5.7.8 Link Startup Sequence

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_SET_cnf |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | ConfigResultCode |  |  |  |  |  |  |  | Reserved |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_TEST_DATA |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | TestPattern[0] |  |  |  |  |  |  |  | TestPattern[1] |  |  |  |  |  |  |  |
| 0 | TestPattern[2] |  |  |  |  |  |  |  | TestPattern[3] |  |  |  |  |  |  |  |
| 0 | ... |  |  |  |  |  |  |  | ... |  |  |  |  |  |  |  |
| 0 | TestPattern[n-2] |  |  |  |  |  |  |  | TestPattern[n-1] |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |

The overall view of the Link Startup Sequence is covered in Section 5.6.3. This part describes the M-PHY-specific details of the sequence including the Data Lane discovery, realignment, and capability exchange parts. During this sequence, the transceivers are initialized to the default configuration. Then the connected M-PHY Lanes are identified and enumerated to produce a mapping between physical Lanes and logical Lanes. Finally, the peer PA Layers exchange capability information with each other. After the successful completion of the sequence, the Link capabilities (PA_MaxRxHSGear and PA_MaxRxPWMGear), the number of connected Lanes (PA_ConnectedTxDataLanes and PA_ConnectedRxDataLanes), and the logical Lane mapping (PA_LogicalLaneMap) are updated.

##### 5.7.8.1 Initialization Phase

A PA_LM_LINKSTARTUP.req triggers the following preparations:
- All available M-TX shall be requested to exit M-PHY HIBERN8 state.
- LINE-RESET shall be issued on all TX Lanes to reset any misconfigured basic MCs and peer
M-RXs. After this, all available M-TXs are in PWM-G1 and local PA Layer shall move to phase 0. The local M-RX is in HIBERN8 state, requiring M-LANE-HIBERN8Exit followed by M-CTRL-LINE-RESET from the peer in order to enter PWM-G1. A LINE-RESET received on M-RX shall not disrupt the Link Startup Sequence. The PA Layer shall be sensitized to listen to TRG_UPR0 reception in PWM-G1 mode an all available Lanes. A timer, PA_LINKSTARTUP_TIMER, shall be started upon entering phase 0 to provide a timeout signal if the procedure does not complete within a specified time, 100 ms with an accuracy of +/-10%. The PA_LINKSTARTUP_TIMER shall be restarted upon receiving the first TRG_UPR0 from the peer Device following the local PA_LM_LINKSTARTUP.req. If the timeout is triggered, the PA Layer shall abort the Link Startup Sequence immediately and terminate any active burst.

##### 5.7.8.2 Data Lane Discovery (Phases 0 and 0b)

The Link Startup Sequence starts with the discovery of the connected M-PHY Data Lanes. In the example shown in Figure 41, both Devices have four TX Data Lanes and four RX Data Lanes, but not all available Data Lanes are connected, and no assumptions are made regarding which TX Data Lane is connected to which RX Data Lane of the peer Device. The only constraint is that at least one Data Lane shall be connected in each direction (because UniPro does not support unidirectional Links). In the first phase, both Devices shall repeatedly send TRG_UPR0 triggers on all available Data Lanes. The TRG_UPR0 trigger data structure is defined in Section 5.7.6, but the data structure contains a field that shall be set by every transmitting Data Lane to hold that Data Lane's fixed, internal “Physical Data Lane number” (PL# in Figure 41). The peer Device shall update its local PeerTxConnectedLanesMask register to reflect the Data Lanes on which triggers have been received. This information is used in subsequent phases of this sequence. A Device shall continue transmitting TRG_UPR0 Messages until it receives a TRG_UPR0 Message from the peer Device, after which it shall send two extra TRG_UPR0 Messages before proceeding to the next phase. The following steps describe Initialization Phase in detail: 1. Request all available M-TX to exit from HIBERN8. 2. Wait for a period of PA_TActivate to wake-up peer M-RXs from HIBERN8 (see [MIPI02]). 3. Issue a LINE-RESET on all available TX Lanes and wait for PA_SaveConfigTime The following steps describe Phase 0 and Phase 0b operation in detail: 4. Begin burst (includes the transmission of the deskew pattern) on all available TX Lanes. 5. Send a TRG_UPR0 on all available TX Lanes. 6. End burst on all available TX Lanes. 7. Wait for a period of PA_TActivate to wake-up M-RXs from HIBERN8 (see [MIPI02]). 8. If a TRG_UPR0 has been received then continue from step 9, else continue from step 4. 9. Begin burst (includes the transmission of the deskew pattern) on all available TX Lanes. 10. Send two additional TRG_UPR0s on all available TX Lanes. 11. Exit to Phase 1.
TRG_UPR0 = MK1 + TRG0_code + TxLaneNumber

![Figure 41 — M-PHY Lanes Discovery](images/fig-41.png)

**Figure 41 — M-PHY Lanes Discovery**


##### 5.7.8.3 Data Lane Realignment (Phases 1 and 2)

In these phases, both Devices shall repeatedly send TRG_UPR1 triggers on all available Data Lanes. The TRG_UPR1 trigger structure is defined in Section 5.7.6, but the data structure contains a field that shall be set on each available Data Lane to the PeerTxConnectedLanesMask value set in the previous phase. Once the peer Device receives a TRG_UPR1 trigger, it shall use the PeerTxConnectedLanesMask information to update its LocalTxConnectedLanesMask register. This register assigns a Logical Data Lane number (LL#) to each connected Physical Data Lane (PL#). A Device shall continue transmitting TRG_UPR1 Messages until it receives a TRG_UPR1 Message, after which it shall send two extra TRG_UPR1 Messages before proceeding to the next phase. The following steps describe Phase 1 and Phase 2 operation in detail: 1. Send a TRG_UPR1 on all available TX Lanes. 2. If a TRG_UPR1 has been received then continue from Step 4. 3. Continue from Step 1. 4. Send two additional TRG_UPR1s on all available TX Lanes. 5. Reconfigure all available M-TXs and M-RXs to use single-Lane PWM-G1 Gear on future logical Lane #0. Unconnected or inactive Lanes are configured to enter HIBERN8. The new configuration does not become effective until the end of Phase 4, when the current burst is closed. 6. Exit to Phase 3.

| Node A Tx LocalTxConnectedLanesMask PL#3 1 PL#2 1 0 PL#1 0 PL#0 X 0 LL#0 1 0 X 0 X Rx PeerTxConnectedLanesMask | TRG_UPR1 (PeerTxConnectedLanesMask = 0100) TRG_UPR1 (PeerTxConnectedLanesMask = 0100) TRG_UPR1 (PeerTxConnectedLanesMask = 0100) TRG_UPR1 (PeerTxConnectedLanesMask = 0100) TRG_UPR1 (PeerTxConnectedLanesMask = 1100) TRG_UPR1 (PeerTxConnectedLanesMask = 1100) TRG_UPR1 (PeerTxConnectedLanesMask = 1100) TRG_UPR1 (PeerTxConnectedLanesMask = 1100) | Rx LL#1 LL#0 X X PL#3 PL#2 PL#1 PL#0 Tx |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

TRG_UPR1 = MK1 + TRG1_code + PeerTxConnectedLanesMask

![Figure 42 — Repeated Transmission of TRG_UPR1 Messages](images/fig-42.png)

**Figure 42 — Repeated Transmission of TRG_UPR1 Messages**


##### 5.7.8.4 Link Startup Sequence Termination (Phases 3 and 4)

In the final phases, both ends of connected PHY Data Lanes have matching Logical Data Lane numbers. Each Device shall update its PA_ConnectedTxDataLanes and PA_ConnectedRxDataLanes Attributes to reflect how many connected Data Lanes were discovered. Note: Because the discovery process is handled autonomously, and considered to be highly robust, information about which physical Data Lanes are connected and the interconnect topology are not made available to the Application in a normative way. In fact, both Physical and Logical Data Lane numbers as described in this Link Startup Sequence are invisible to higher protocol layers and to the Application. In these phases, TRG_UPR2 Messages (with no special payload) shall be repeatedly transmitted over all available Data Lanes until a TRG_UPR2 Message is received by the peer Device, after which the Device shall send two more TRG_UPR2 Messages over all available Data Lanes. These phases essentially serve to terminate previous phases in a robust and orderly manner. The following steps describe Phase 3 and Phase 4 operation in detail: 1. Send a TRG_UPR2 on all available TX Lanes 2. If a TRG_UPR2 has been received then continue from Step 4 3. Continue from Step 1 4. Send two additional TRG_UPR2s on all available TX Lanes 5. Close the burst (which activates the new Lane settings applied during configuration in Phase 2) 6. Update PA_LogicalLaneMap, and begin using the logical Lane numbering 7. M-TXs and M-RXs on unconnected Lanes shall be configured to the UNPOWERED state 8. Exit to Capability Phase

| Node A Tx LocalTxConnectedLanesMask LL#1 1 LL#0 1 0 X 0 X X 0 LL#0 1 0 X 0 X Rx PeerTxConnectedLanesMask | TRG_UPR2 TRG_UPR2 TRG_UPR2 TRG_UPR2 TRG_UPR2 TRG_UPR2 TRG_UPR2 TRG_UPR2 | Rx LL#1 LL#0 X X |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  | X LL#0 X X Tx |

TRG_UPR2 = MK1 + TRG2_code

![Figure 43 — Repeated Transmission of TRG_UPR2 Messages](images/fig-43.png)

**Figure 43 — Repeated Transmission of TRG_UPR2 Messages**


##### 5.7.8.5 Capability Exchange

After finishing Phase 4 of the Link Startup Sequence, the PA Layer shall start a Burst on logical Lane #0 and transmit its capabilities and the local version information to the peer Device using PACP_CAP_EXT2_ind (see Section 5.7.7.5), PACP_CAP_EXT1_ind (see Section 5.7.7.4), and PACP_CAP_ind (see Section 5.7.7.3) in this order, using the PHY configuration described in Step 5 of Section 5.7.8.3. If PACP_CAP_EXT1_ind frame is received, the PA Layer shall configure M-PHY attribute TX_LCC_Enable = “NO” on the activated M-TX (logical Lane #0), and ignore a potential reception of a M-CTRL- LCCReadStatus.indication primitive from the M-RX. When the PA Layer receives a PACP_CAP_ind frame it shall perform capability downgrading as described in Section 5.7.9. using information from PACP_CAP_ind, PACP_CAP_EXT1_ind and, if received, from PACP_CAP_EXT2_ind. The OMC related M-PHY MC capability attributes MC_*_Capability remain undefined and will not be factored in during the subsequent downgrading process. Capability Management as described in Section 5.7.9 shall be performed assuming a direct electrical connection on inbound and outbound Link. If PACP_CAP_EXT2_ind frame is not received while peer version info indicates that the peer supports UniPro v1.8, then the PA Layer shall time out the LINK-STARTUP procedure. If PACP_CAP_EXT1_ind frame is not received before the reception of PACP_CAP_ind, then the PA Layer shall time out the LINK-STARTUP procedure. Once receiving PACP_CAP_ind, the PA Layer shall close the Burst. The peer Device’s version information received in PACP_CAP_ind is stored in PA_RemoteVerInfo. This finishes the Link Startup Sequence. The M-PHY Link is now in the default Power Mode, i.e. PWM-G1, 1- Lane.
