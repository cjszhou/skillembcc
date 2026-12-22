---
spec: UniPro
spec_version: "v1.8"
section: "5.7.9-5.7.11"
title: "5.7.9 Capability Management ... 5.7.11 Lane Synchronization"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.7 PHY Adapter to MPHY Interaction"]
pdf_pages: "115-121"
printed_pages: "93-99"
has_tables: true
figures: ["44", "45"]
---

# 5.7.9 Capability Management

Local and peer M-TX and M-RX may differ in capabilities. To simplify capability checking, the PA Layer forms a common capability value for the whole inbound Link beginning from the peer M-TX and ending with the local M-RX. Equations for calculating the common capability values are listed later in this section. This capability downgrading is automatically performed at the end of the Link Startup Sequence (see Section 5.7.8.5). The following capabilities shall be collected to the PA Layer Attributes and downgraded based on the local and peer information (M-PHY MODULE Attributes prefixed with “peer” are received in the Link Startup Sequence via a PACP_CAP_ind frame): if (RX_HSMODE_Capability == TRUE) { PA_MaxRxHSGear = min(RX_HSGEAR_Capability, peer_TX_HSGEAR_Capability); } else { PA_MaxRxHSGear = 0; } PA_MaxRxPWMGear = min(RX_PWMGEAR_Capability, peer_TX_PWMGEAR_Capability); PA_RxHSUnterminationCapability = RX_HS_Unterminated_Capability && peer_TX_HS_Unterminated_LINE_Drive_Capability; PA_RxLSTerminationCapability = RX_LS_Terminated_Capability && peer_TX_LS_Terminated_LINE_Drive_Capability; PA_SleepNoConfigTime >= max(TX_Min_SLEEP_NoConfig_Time_Capability, peer_RX_Min_SLEEP_NoConfig_Time_Capability); PA_StallNoConfigTime >= max(TX_Min_STALL_NoConfig_Time_Capability, peer_RX_Min_STALL_NoConfig_Time_Capability); PA_SaveConfigTime >= max(TX_Min_SAVE_Config_Time_Capability, peer_RX_Min_SAVE_Config_Time_Capability); TX_Min_SLEEP_NoConfig_Time = max(TX_Min_SLEEP_NoConfig_Time_Capability, peer_RX_Min_SLEEP_NoConfig_Time_Capability); TX_Min_STALL_NoConfig_Time = max(TX_Min_STALL_NoConfig_Time_Capability, peer_RX_Min_STALL_NoConfig_Time_Capability); Derived values for PA_SleepNoConfigTime, PA_StallNoConfigTime, and PA_SaveConfigTime constitute a lower bound. An implementation may add margin to this timing. Since the automatic downgrading process cannot take into account a Basic OMC or the restrictions from the physical interconnection, the Application has the ability to overwrite the calculated capabilities through these Attributes. While the capability downgrading is done only once, at the end of the Link Startup Sequence, the capability checking is performed whenever there is a request to change the Power Mode. The PA Layer shall verify the inbound Link capabilities. For example, if the local Device wants to change parameters of the outbound Link, the peer PA Layer is responsible for verifying the Link capabilities.
A PA Layer that receives a PACP_CAP_EXT1_ind shall extend PA Layer attribute collection and downgrading of the following attributes: PA_TxMk2Extension = Status[0]; PA_PeerScrambling = Status[1]; PA_TxSkip = Status[2]; PA_Peer_TX_LCC_Enable: Status[3], fixed to 0; if ((peer_RX_Advanced_Granularity_Capability[0] == 1) && (TX_Advanced_Granularity_Capability[0] == 1)) { Scale = (2peer_RX_Advanced_Granularity_Capability[2:1]) / (2TX_Advanced_Granularity_Capability[2:1]); if (Scale >= 1) { PA_Granularity = TX_Advanced_Granularity_Capability[2:1]+2; PA_TActivate = peer_ RX_Advanced_Min_ActivateTime_Capability * Scale; PA_Hibern8Time = max(TX_Advanced_Hibern8_Capability, peer_RX_Advanced_Hibern8_Capability * Scale); } else { PA_Granularity = peer_RX_Advanced_Granularity_Capability[2:1]+2; PA_TActivate = peer_RX_Advanced_Min_ActivateTime_Capability; PA_Hibern8Time = max(TX_Advanced_Hibern8_Capability / Scale, peer_RX_Advanced_Hibern8_Capability); } } else { //compatibility mode PA_TActivate = peer_ RX_Min_ActivateTime_Capability; PA_Hibern8Time = max (TX_Hibern8Time_Capability, peer_RX_Hibern8Time_Capability); PA_Granularity = 6 (100us;) } PA_TxTrailingClocks = peer_MinRxTrailingClocks; PA_TxHsG1SyncLength = peer_RX_HS_G1_SYNC_LENGTH; PA_TxHsG1PrepareLength = peer_RX_HS_G1_PREPARE_LENGTH; PA_TxHsG2SyncLength = peer_RX_HS_G2_SYNC_LENGTH; PA_TxHsG2PrepareLength = peer_RX_HS_G2_PREPARE_LENGTH; PA_TxHsG3SyncLength = peer_RX_HS_G3_SYNC_LENGTH; PA_TxHsG3PrepareLength = peer_RX_HS_G3_PREPARE_LENGTH; A PA Layer that receives a PACP_CAP_EXT2_ind shall extend PA Layer attribute collection and downgrading of the following attributes: PA_TxHsG4SyncLength = peer_RX_HS_G4_SYNC_LENGTH; PA_TxHsG4PrepareLength = peer_RX_HS_G4_PREPARE_LENGTH; PA_PeerRxHsAdaptRefresh = peer_RX_HS_ADAPT_REFRESH: PA_PeerRxHsAdaptInitial = peer_RX_HS_ADAPT_INITIAL; The parameters RxPwmG6G7SyncLength, RxPwmPrepareLength, and RxPwmBurstClosureLength received with PACP_CAP_EXT1_ind are not mapped into the PA Layer attribute space as they do not need to be maintained within UniPro. Instead, they are statically copied to the relevant M-TX attributes TX_PWM_G6_G7_SYNC_LENGTH, TX_LS_PREPARE_LENGTH, and TX_PWM_BURST_Closure_Extension, and downgraded there if necessary (existence of the M-PHY attributes shall be ensured before setting them). If PACP_CAP_EXT1_ind is not received, configuration of the above M-TX attributes is left to the Application.
When receiving a PACP_CAP_EXT1_ind, the PA Layer shall automate the programming of M-PHY timing attributes TX_HS_SYNC_LENGTH and TX_HS_PREPARE_LENGTH dynamically with every Power Mode change from the set of parameters PA_TxHsG<x>SyncLength and PA_TxHsG<x>PrepareLength, where <x> denotes the TxHsGear to be set. The Application handles remaining M-PHY Attributes (see Section 5.7.2) which are not covered by the automated capability management procedure. Figure 44 and Figure 45 summarize phase 0 to 5 of the Link Startup sequence initiated from one side or from both sides of the Link.

| PA_LM_ RESET.cnf_L |  | PA_LM_ RESET.cnf_L |
|---|---|---|
| PA _LM_ ENABLE _ LAYER .req |  | PA _LM_ ENABLE _ LAYER .req |
| PA_LM_ ENABLE _ LAYER .cnf_L |  |  |
|  |  | PA_LM_ ENABLE _ LAYER .cnf_L |
| PA_LM_ LINKSTARTUP .req |  |  |
|  |  | PA_LM_ PHY_ RESET.ind |
| PA_LM_ PHY _ RESET .ind | M- LANE - HIBERN 8 Exit M- CTRL- LINE - RESET |  |
| 0 TRG _ UPR0 0 TRG_ UPR 0 PA_LM_ PHY _ RESET .ind | M- LANE - HIBERN 8 Exit |  |
|  |  | PA_LM_ LINKSTARTUP .ind |
|  |  | PA_LM_ LINKSTARTUP .ind |
|  |  | PA_LM_ LINKSTARTUP .req |
|  | M- CTRL- LINE - RESET | PA_LM_ PHY_ RESET.ind |
|  |  |  |
| 0 TRG_ UPR 0 0 TRG _ UPR0 0 TRG_ UPR 0 0 TRG_ UPR 0 TRG _ UPR0 0b TRG _ UPR0 TRG_ UPR 1 : : 1 TRG _ UPR1 TRG _ UPR1 TRG _ UPR1 2 TRG_ UPR 1 TRG _ UPR2 3 TRG _ UPR2 4 TRG _ UPR2 5 PACP _ CAP_ EXT2_ind 5 PACP _ CAP_ EXT1_ind 5 PACP _ CAP _ind PA_LM_ LINKSTARTUP .cnf_L |  | 0 TRG_ UPR 0 TRG_ UPR 0 0 bTRG _ UPR0 TRG_ UPR 1 : : : 1 : : : TRG _ UPR1 TRG_ UPR 1 TRG_ UPR 1 2 TRG _ UPR1 TRG _ UPR2 3 TRG _ UPR2 4 TRG _ UPR2 5 PACP _ CAP_ EXT2_ind 5 PACP _ CAP_ EXT1_ind PACP _ CAP_ind 5 PA_LM_ LINKSTARTUP .cnf_L |
|  |  |  |


![Figure 44 — Single Ended Link Startup Initiation (Informative)](images/fig-44.png)

**Figure 44 — Single Ended Link Startup Initiation (Informative)**


| DME PA Layer |  |  |  | DME PA Layer |
|---|---|---|---|---|
| PA_LM_ RESET .req |  |  |  |  |
|  | PA_LM_ RESET.cnf_L |  | PA_LM_ RESET .req PA_LM_ RESET.cnf_L |  |
|  | PA _LM_ ENABLE _ LAYER .req |  | PA _LM_ ENABLE _ LAYER .req |  |
|  | PA_LM_ ENABLE _ LAYER .cnf_L |  | PA_LM_ ENABLE _ LAYER .cnf_L |  |
|  | PA_LM_ LINKSTARTUP .req |  | PA_LM_ LINKSTARTUP .req |  |
|  | PA_LM_ PHY_ RESET.ind | M- LANE - HIBERN 8 Exit M- LANE - HIBERN 8 Exit | PA_LM_ PHY _ RESET.ind |  |
|  |  | M- CTRL- LINE - RESET |  |  |
|  |  | M- CTRL- LINE - RESET |  |  |
|  | PA_LM_ PHY_ RESET.ind |  | PA_LM_ PHY _ RESET.ind |  |
|  |  |  |  |  |
|  | 0 TRG _ UPR0 0 TRG_ UPR 0 0 TRG_ UPR 0 0 TRG_ UPR 0 TRG _ UPR0 0b TRG _ UPR0 TRG_ UPR 1 : : 1 TRG _ UPR1 TRG _ UPR1 TRG _ UPR1 2 TRG_ UPR 1 TRG _ UPR2 3 TRG _ UPR2 4 TRG _ UPR2 5 PACP _ CAP_ EXT2_ind 5 PACP _ CAP_ EXT1_ind 5 PACP _ CAP_ind PA_LM_ LINKSTARTUP .cnf_L |  | 0 TRG _ UPR0 TRG_ UPR 0 0 bTRG _ UPR0 TRG_ UPR 1 : : : 1 : : : TRG _ UPR1 TRG_ UPR 1 TRG_ UPR 1 2 TRG _ UPR1 TRG _ UPR2 3 TRG _ UPR2 4 TRG _ UPR2 5 PACP _ CAP_ EXT2_ind 5 PACP _ CAP_ EXT1_ind 5 PACP _ CAP_ind PA_LM_ LINKSTARTUP .cnf_L |  |
|  |  |  |  |  |


![Figure 45 — Link Startup Initiation from Both Ends (Informative)](images/fig-45.png)

**Figure 45 — Link Startup Initiation from Both Ends (Informative)**


#### 5.7.10 (Re-)Initialization

The PA Layer offers two mechanisms to reinitialize the Link. The less severe mechanism, deskew pattern injection, inserts additional deskew patterns to all active Lanes in order to fix any M-PHY symbol or PA Symbol synchronization issues. The insertion adds a one-symbol delay to the transmission, and may be requested at any point. The mechanism may be triggered by the DL Layer via the PA_LANE_ALIGN primitive (see Section 5.3.2.6). This request is ignored in SLEEP_STATE since there is no active burst on- going. The more severe mechanism involves reinitializing the power configuration of both inbound and outbound Links. The DL Layer can request this mechanism via a PA_INIT primitive (see Section 5.3.2.1). This re- initialization utilizes the Link Configuration procedure beginning with the first retry (see step 2 in Section 5.7.12.6), using the current power mode and does not exchange the PowerModeUserData. From the time the DL Layer is paused, all detailed steps of the Link Configuration, like handling communication errors, and performing M-PHY configuration shall also be done for PA-INIT. A summary of the procedure is as follows: 1. Begin a Burst, if one is not already existing, on the active Lanes; otherwise, else transmit a deskew pattern on an existing Burst. If communicating to peer Devices implementing a version of UniPro earlier than v1.8, begin a dummy Burst on inactive connected Lanes. 2. Send a PACP_PWR_req frame containing the Power Mode configuration used before PA_INIT was issued. The UserDataValid flag is set to ‘0’ as valid PAPowerModeUserData is not exchanged. The LINE-RESET request flag is set to ‘0’. 3. PACP_REQUEST_TIMER is set to PA_PACPReqTimeout and started. 4. Wait for a PACP_PWR_cnf frame from the peer Device, or for PACP_REQUEST_TIMER to timeout. If the PACP_PWR_cnf frame was received correctly, go to Step 10. 5. Issue LINE-RESET to reset outbound M-TX and M-RX to PWM-G1. 6. Begin a burst on logical Lane 0, and a dummy burst on other connected Lanes. 7. Send a PACP_PWR_req frame containing the Power Mode configuration used before PA_INIT was issued. The UserDataValid flag is set to ‘0’ as valid PAPowerModeUserData is not exchanged. If either outbound or inbound direction is configured to HS-G4, then the Adapt Field shall be configured with PA_AdaptAfterLRSTInPA_INIT. In any other case the Adapt field is set to 2’b11 (No ADAPT). The LINE-RESET request flag is set to request the peer Device issue LINE-RESET on the inbound Link. 8. PACP_REQUEST_TIMER is set to PA_PACPReqTimeout + TLINE-RESET and started 9. Wait for a PACP_PWR_cnf frame from the peer Device, or for PACP_REQUEST_TIMER to timeout. 10. Configure M-TX and M-RX. 11. End burst to activate the new PHY configuration. 12. Reply to the DL Layer via a PA_INIT.cnf_L primitive. If there is a timeout at Step 9, the Link is considered unusable and the reinitialization is aborted. The PA Layer replies to the DL Layer with a PA_INIT.cnf_L primitive, even though the reinitialization failed. The PA Layer shall be ready for a possible retry by the DL Layer. If the reinitialization succeeds, the Power Mode is reinitialized using the active settings, and a misconfigured M-RX receives correct settings.

#### 5.7.11 Lane Synchronization

PA Layer RX shall lock the PA Layer symbol synchronization on each Lane every time the deskew pattern is received. M-RX handles the M-PHY symbol synchronization by locking to MK0, which is the high part of the deskew pattern. In the multi-Lane usage, the PA Layer shall synchronize the multiple incoming Lanes because of the skew between the Lanes and because of the independent RX clocks of the M-RXs. The Lane synchronization happens by aligning the incoming deskew patterns that are sent in parallel from the transmitter. Depending of the deskew requirements, this may require, for example, creating shallow deskew-FIFOs within the PA Layer RX. The principle operation of the aligner shall be as follows: 1. When the burst starts, Lanes are not synchronized 2. Per each active Lane not having detected the deskew pattern, PA Layer RX discards PA symbols until it detects the deskew pattern 3. Once all active Lanes have received the deskew pattern, Lane synchronization is successful and PA Layer RX begins to consume PA symbols 4. If PA Layer RX detects a new deskew pattern, the Lane synchronization for all Lanes is lost and the operation returns to Step 2. In case a deskew pattern is lost and the PA Layer RX cannot acquire the Lane synchronization, the deskew- FIFOs of the synchronized Lanes overflow, which is the intended behavior. The PA Layer RX shall wait until the peer Device transmits another deskew pattern and shall lock on to this second pattern. At a minimum, the PA Layer shall be able to operate correctly with a Lane-to-Lane skew of four PA Symbols at its PHY_SAP, see Table 22 for details.
