---
spec: UniPro
spec_version: "v1.8"
section: "5.7.1-5.7.2"
title: "5.7.1 Data Transmission ... 5.7.2 PHY Control and Attributes"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.7 PHY Adapter to MPHY Interaction"]
pdf_pages: "88-90"
printed_pages: "66-68"
has_tables: false
figures: []
---

# 5.7.1 Data Transmission

An M-TX is capable of transmitting eight bit data symbols and a few control symbols. A UniPro stack shall use the following M-PHY control symbols: MARKER0 (MK0), MARKER1 (MK1), MARKER2 (MK2), MARKER3 (MK3), MARKER4 (MK4) and FILLER (FLR). PA TX shall use the following M-PHY M-TX-DATA primitives to transmit M-PHY symbols and to control the Link’s state:
- M-LANE-SYMBOL
- M-LANE-PREPARE
- M-LANE-BurstEnd
- M-LANE-SaveState
- M-LANE-AdaptStart
- M-LANE-AdaptComplete
PA RX shall use the following M-PHY M-RX-DATA SAP primitives to receive M-PHY symbols, to detect errors, and to detect changes in the Link’s state:
- M-LANE-SYMBOL
- M-LANE-PREPARE
- M-LANE-BurstEnd
- M-LANE-HIBERN8Exit
- M-LANE-MRXSaveState
- M-LANE-AdaptComplete

#### 5.7.2 PHY Control and Attributes

Each M-TX and M-RX has a separate set of Attributes as defined in [MIPI02]. These Attributes are accessed using the following M-PHY M-TX-CTRL-SAP and M-RX-CTRL-SAP primitives:
- M-CTRL-CFGGET
- M-CTRL-CFGSET
In addition, the following M-PHY primitives shall also be used for controlling and for monitoring the PHY:
- M-CTRL-CFGREADY
- M-CTRL-RESET
- M-CTRL-LINERESET
The PA Layer shall control M-TX Tactivate timing generation (TActivateControl = “ProtocolControlled” with M-TX RSE_PO_TX control), if required by the M-TX architecture. The PA Layer shall provide an access to all local M-PHY MODULE Attributes via the PA_LM_GET.req and PA_LM_SET.req primitives. The peer M-PHY MODULE Attributes are accessible via the PA_LM_PEER_GET.req and PA_LM_PEER_SET.req primitives. The M-PHY Attributes (0x00 to 0xFF, see [MIPI02]) shall be linearly mapped to UniPro Attributes 0x0000 to 0x00FF. For example, M-PHY’s TX_Amplitude Attribute (0x25) can be accessed using UniPro Attribute ID 0x0025. A particular M-TX or
M-RX shall be identified using a selector where the values 0 to 3 are mapped to TX logical Lanes 0 to 3 and the values 4 to 7 are mapped to RX logical Lanes 0 to 3. After UniPro Cold Reset or UniPro Warm Reset, the Logical Lane map is undefined until attribute PA_LogicalLaneMap is initially set. During this time the selector shall signify the Physical Lane Number instead of the Logical Lane Number. The Logical Lane map is defined after reception of a PA_LM_LINKSTARTUP.cnf_L, reception of a PA_LM_TEST_MODE.ind or after local confirmation PA_LM_SET.cnf_L from setting attribute PA_LogicalLaneMap. The following Attributes are write-protected after PA_LM_LINKSTARTUP.cnf_L(SUCCESS) due to their critical nature in the PA Layer’s Power Mode control:
- TX_MODE
- TX_PWMGEAR
- TX_HSGEAR
- TX_HSRATE_Series
- TX_HIBERN8_Control
- TX_LCC_Sequencer
- TX_LCC_Enable
- TX_HS_Unterminated_LINE_Drive_Enable
- MC_HS_Unterminated_LINE_Drive_Enable
- MC_HS_Unterminated_Enable
- TX_LS_Terminated_LINE_Drive_Enable
- MC_LS_Terminated_LINE_Drive_Enable
- MC_LS_Terminated_Enable
- RX_MODE
- RX_PWMGEAR
- RX_HSGEAR
- RX_HSRATE_Series
- RX_Enter_HIBERN8
- RX_HS_Unterminated_Enable
- RX_LS_Terminated_Enable
Trying to set these Attributes shall be rejected with a READ_ONLY_MIB_ATTRIBUTE error. An access to an Attribute of an unavailable Lane shall be rejected with a BAD_INDEX error. The UniPro protocol determines PA_SaveConfigTime as the maximum of local TX_Min_SAVE_Config_Time_Capability and peer RX_Min_SAVE_Config_Time_Capability. In order to calculate PA_SaveConfigTime correctly, the start of both time periods denoted by the two Min_SAVE_Config_Time_Capabilities needs to be synchronized to the entry into M-PHY SAVE state (ideally the time of M-PHY RCT). After elapsed PA_SaveConfigTime, the UniPro protocol may start immediately requesting a new M-TX Burst and hence requires a peer M-RX being able to receive the Burst. The UniPro Protocol requires that TX_Min_SAVE_Config_Time_Capability advertised in the M-TX corresponds to a time period starting with the entry into M-TX SAVE state and finishing with the M-TX being able to transmit the next Burst. The UniPro Protocol requires that RX_Min_SAVE_Config_Time_Capability advertised in the M-RX corresponds to a time period starting with the entry into M-RX SAVE state and finishing with the M-RX being ready to receive the next Burst. In case of ambiguities resulting from implementation or detection, both TX_Min_SAVE_Config_Time_Capability and peer RX_Min_SAVE_Config_Time_Capability shall reflect the worst case minimum period required in SAVE state. These periods defined by TX_Min_SAVE_Config_Time_Capability and RX_Min_SAVE_Config_Time_Capability shall include all
timings required to enter M-PHY SAVE state and to exit from SAVE state, including those timings not accounted for in [MIPI02], such as power ramping and clock ramping. An M-PHY may exhibit an implementation specific delay between the entry into SAVE state and the execution of the RCT. Capabilities shall always advertise their values based on the assumption of zero delay between RCT and entry into SAVE state. 5.7.2.1 LINE-RESET The PA Layer issues a LINE-RESET to the PHY in three cases: 1. At the beginning of phase 0 of the Link Startup Sequence 2. At the recovery step in the Power Mode change operation 3. On a request from the DL Layer with a PA_INIT.req primitive The LINE-RESET shall be issued on all connected TX Lanes if the Link Startup Sequence has been completed. Otherwise, the LINE-RESET shall be issued on all available TX Lanes. Before issuing the LINE-RESET, the PA Layer shall close an existing TX burst, wake up all available or connected TX Lanes, and wait for PA_TActivate. After completing the LINE-RESET operation, the PA Layer shall wait for PA_SaveConfigTime. The PA Layer shall indicate to the DME via a PA_LM_PHY_RESET.ind primitive if the PHY has been reset due to a received LINE-RESET or due to a transmitted LINE-RESET. Since LINE-RESET causes PHY to reset many of its Attributes to their default values, the Application needs to SET the optimized values after each reset.
