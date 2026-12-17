---
spec: UniPro
spec_version: "v1.8"
section: "5.7.7"
title: "5.7.7 PA Control Protocol (PACP)"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.7 PHY Adapter to MPHY Interaction"]
pdf_pages: "99-110"
printed_pages: "77-88"
has_tables: true
figures: ["28", "29", "30", "31", "32", "33", "34", "35", "36", "37", "38", "39", "40"]
---

# 5.7.7 PA Control Protocol (PACP)

| Lane information | Value of C | EscParam | M-PHY Symbol Pair |
|---|---|---|---|
| Lane 0 | 0b0001 | 0x81 | <MK1, 0x81> |
| Lane 0 and 1 | 0b0011 | 0x83 | <MK1, 0x83> |
| Lane 0, 1, 2, and 3 | 0b1111 | 0x8F | <MK1, 0x8F> |
| Lane 3 and 1 | 0b1010 | 0x8A | <MK1, 0x8A> |

The PA Layer uses PA Control Protocol (PACP) to communicate with the peer PA Layer. A PACP frame is transmitted as any other DL Layer or PA Layer data on active Lanes with the exception that the start of a PACP frame shall be aligned to Logical Lane 0. The PA Layer may transmit FILLERs, if necessary, to guarantee this alignment. The PACP frame may be interleaved into a DL Frame transmission, either respecting the DL Frame boundary or completely being nested into a single DL Frame. PACP frames themselves cannot be nested with other PACP frames or be preempted by DL Frames. Before transmitting a PACP frame, the PA Layer shall get permission to use the Link from the DL Layer. This is accomplished by issuing a PA_DL_PAUSE.ind primitive to the DL Layer. When the DL Layer has reached to a state where it can pause its transmission, it replies with a PA_DL_PAUSE.rsp_L primitive. Once the PA Layer has finished the operation, e.g. a Power Mode change, it shall indicate the DL Layer via the PA_DL_RESUME.ind primitive that the DL Layer can continue its transmission. The PACP frame structure is shown in Figure 28. All bits that are marked as Reserved shall be set to ‘1’. All fields of a PACP frame shall be encoded in Big-endian format.

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Parameters |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | ... |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 28 — PACP Frame Structure](images/fig-28.png)

**Figure 28 — PACP Frame Structure**

The receiving PA Layer detects the beginning of a PACP frame from the unique start symbol, an escaped PA_PDU with EscParam set to PACP_BEGIN, which is equal to 0x01. The 16-bit field PACP_FunctionID identifies the function and also determines how many 16-bit parameters, if any, follow. The PACP frame ends with a CCITT CRC-16 field. The CRC shall cover all symbols, including bit 16, from the start symbol coding the PACP_BEGIN up to, but not including the CCITT CRC-16 symbol of the frame. Also, bit 16 of the PA Layer data symbol that carries the CCITT CRC-16 checksum, which is always set to 0, shall not be covered. The CRC-16 checksum shall be calculated over the whole PACP frame using the same algorithm as in the DL Layer (see Section 6.6.11). The receiving PA Layer shall silently ignore all PACP frames that fail the checksum check, use an invalid PACP_FunctionID, or fail the length check against the lower 8 bits of
PACP_FunctionID. The reception of a new PACP start symbol shall cause the PA Layer to discard any PACP frame that has not been received completely.
Table 17 defines all valid values for PACP_FunctionID and are described in detail in other sections.


**Table 17 — PACP Functions**
| PACP_FunctionID | Name | Parameter Count | Description |
|---|---|---|---|
| 0x010E | PACP_PWR_req | 14 | Power Mode change request |
| 0x020D | PACP_PWR_cnf | 13 | Power Mode change confirmation |
| 0x0306 | PACP_CAP_ind | 6 | Capability information. |
| 0x0309 | PACP_CAP_EXT1_ind | 9 | Capability information extension 1 |
| 0x030C | PACP_CAP_EXT2_ind | 12 | Capability information extension 2 |
| 0x0400 | PACP_EPR_ind | 0 | EndPointReset request |
| 0x0500 | PACP_TEST_MODE_req | 0 | To set PA Layer in PHY testing mode |
| 0x0602 | PACP_GET_req | 2 | Request the value of an Attribute |
| 0x0703 | PACP_GET_cnf | 3 | Return the value of an Attribute |
| 0x0805 | PACP_SET_req | 5 | Set the value of an Attribute |
| 0x0901 | PACP_SET_cnf | 1 | Return result of setting the value of an Attribute |
| 0x0A3F | PACP_TEST_DATA_0 | 63 | Encapsulated test pattern for PHY testing, four different payload lengths. |
| 0x0A7D | PACP_TEST_DATA_1 | 125 |  |
| 0x0ABD | PACP_TEST_DATA_2 | 189 |  |
| 0x0AFD | PACP_TEST_DATA_3 | 253 |  |

The PA Layer has two counters for counting received PACP frames, PA_PACPFrameCount and PA_PACPErrorCount. PA_PACPFrameCount shall be incremented by one if the received frame has a valid FunctionID and passes the checksum verification. PA_PACPErrorCount shall be incremented by one for each PACP start symbol that is not part of a PACP frame that incremented PA_PACPFrameCount. The counters shall automatically roll-over to zero on an overflow. A PA_LM_SET request to PA_PACPFrameCount or PA_PACPErrorCount shall set the counter to zero.

##### 5.7.7.1 PACP_PWR_req

A PACP_PWR_req frame is used when changing a Link’s power configuration (see Section 5.7.12.2). A complete frame is shown in Figure 29. The frame parameters contain the requested power configuration for both directions and a data payload (PAPowerModeUserData) for DME. Note that in this frame “TX” and “RX” refer to the outbound and inbound directions of the requestor, respectively. The fields shall be as follows (related PA Layer Attribute given in parenthesis):
- DevID: Local Device ID, set to 0x80 when N_DeviceID_valid is FALSE, otherwise set to the
value of N_DeviceID
- Flags
Flags[5]: Scrambling request: set to ‘1’ if scrambling is requested. The value of Flags[5] is based on Attribute PA_Scrambling, when the Power Mode Change is initiated by the Application. During PA_INIT, Flags[5] value is based on the current Power Mode Configuration. Flags[5] shall be considered as a scrambling request only if
PA_PeerScrambling is set to 1 (peer indicated scrambling capability in PACP_CAP_EXT1_ind frame). Flags[4]: UserDataValid, set to ‘1’ if the frame contains valid PAPowerModeUserData Flags[3]: HS Series, set to ‘0’ for Series A and to’1’ for Series B (PA_HSSeries) Flags[2]: LINE-RESET request Flags[1]: TX-direction termination enable (PA_TxTermination) Flags[0]: RX-direction termination enable (PA_RxTermination)
- Adapt: This field indicates the presence of ADAPT and type of ADAPT range selected for the
current Power Mode Change (PA_TxHsAdaptType).
- TxMode: UniPro Power Mode for TX-direction (PA_PWRMode[b2:b0]). Set to 0x3 when
entering hibernate.
- TxLane: Active Lane count for TX-direction (PA_ActiveTxDataLanes)
- set to ‘0’ when PA_ActiveTxDataLanes=4, else set to PA_ActiveTxDataLanes
- TxGear: PWM or HS gear for TX-direction (PA_TxGear)
- RxMode: UniPro Power Mode for RX-direction (PA_PWRMode[b6:b4]). Set to value 0x3 when
entering hibernate.
- RxLane: Active Lane count for RX-direction, set to ‘0’ when count = 4 (PA_ActiveRxDataLanes)
- set to ‘0’ when PA_ActiveRxDataLanes=4, else set to PA_ActiveRxDataLanes
- RxGear: PWM or HS gear for RX-direction (PA_RxGear)
- PAPowerModeUserData: user-data for peer DME (PA_PWRModeUserData)
The direction-specific parameters shall be ignored if the direction’s Mode is set to UNCHANGED (Refer footnote 4 in Table 28). However, UniPro configures the M-PHY with the current active configuration and applies M-CTRL-CFGREADY. If the LINE-RESET flag is asserted, the receiving PA Layer shall issue a LINE-RESET before processing the received frame. If the UserDataValid flag is set to ‘1’, the receiving PA Layer shall pass the data received in the PAPowerModeUser field to the DME via the PA_LM_PWR_MODE.ind primitive (see Section 5.7.12.4).

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_PWR_req |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | DevID |  |  |  |  |  |  |  | Adapt |  | Flags |  |  |  |  |  |
| 0 | TxMode |  |  | TxLane |  | TxGear |  |  | RxMode |  |  | RxLane |  | RxGear |  |  |
| 0 | PAPowerModeUserData[0] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[1] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[2] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[3] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[4] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[5] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[6] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[7] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[8] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[9] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[10] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[11] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 29 — PACP_PWR_req](images/fig-29.png)

**Figure 29 — PACP_PWR_req**


##### 5.7.7.2 PACP_PWR_cnf

The PACP_PWR_cnf frame is a response to a PACP_PWR_req frame. The frame structure is shown in Figure 30. The frame’s fields shall be set as follows:
- Status:
- The Status field shall contain the status of the requested Power Mode change. The possible
values of the Status field are listed in Table 18.
- FC:
- Shall be set to '0'. if a '1' is received, then the PACP_PWR_cnf definition follows legacy
UniPro version.
- Adapt: The definition of this field is identical to the field defined in PACP_PWR_req, Section
5.7.7.1. The value of the field shall be exactly the same as what is received in the corresponding PACP_PWR_req frame.
- PAPowerModeUserData [0..9]:
- The PAPowerModeUserData [0..9] parameters carry the data payload delivered from DME
via PA_LM_PWR_MODE.rsp_L (PAPowerModeUserData[0..9]) primitive.
- DevID, Flags, TxMode, TxLane, TxGear, RxMode, RxLane, and RxGear:
- The definition of these fields are identical to the fields defined in PACP_PWR_req,
Section 5.7.7.1. The value of the fields shall be exactly the same as what is received in the corresponding PACP_PWR_req frame.
- These parameters are only used for debug and testing thus the parameters shall be ignored
and silently discarded by the receiver.

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_PWR_cnf |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  | FC | Status |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[0] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[1] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[2] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[3] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[4] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[5] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[6] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[7] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[8] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | PAPowerModeUserData[9] |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | DevID |  |  |  |  |  |  |  | Adapt |  | Flags |  |  |  |  |  |
| 0 | TxMode |  |  | TxLane |  | TxGear |  |  | RxMode |  |  | RxLane |  | RxGear |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 30 — PACP_PWR_cnf](images/fig-30.png)

**Figure 30 — PACP_PWR_cnf**



**Table 18 — PACP_PWR_cnf Status Values**
| Status | Enumeration | Description |
|---|---|---|
| PWR_OK | 0 | Request was accepted and executed. |
| PWR_BUSY | 3 | Request was rejected due to concurrent access. |
| PWR_ERROR_CAP | 4 | Request was rejected due to capability mismatch. |


##### 5.7.7.3 PACP_CAP_ind

The PACP_CAP_ind frame is shown in Figure 31. It shall be used in the last state of the Link Startup Sequence to notify the peer PA Layer of the local M-TX and M-RX capabilities (see Section 5.7.8). The frame’s fields shall be set as follows (source of the information given in parenthesis):
- Flags
- Flags[1]: HS_MODE untermination capability
(TX_HS_Unterminated_LINE_Drive_Capability)
- Flags[0]: LS_MODE termination capability
(TX_LS_Terminated_LINE_Drive_Capability)
- MaxHS: maximum HS gear, zero if HS mode unavailable (TX_HSGEAR_Capability,
TX_HSMODE_Capability) This field shall be ignored by the PA receiver if PACP_CAP_EXT2_ind is received. Instead, the MaxHS field of PACP_CAP_EXT2_ind shall be used.
If TX_HSGEAR_Capability is returned with value 4 or above, the PA transmitter shall set this field with value 2’b11, in all other cases, the PA transmitter shall set this field with the value retrieved from TX_HSGEAR_Capability[1:0].
- MaxPWM: Maximum PWM gear (TX_PWMGEAR_Capability)
- TSleepNoConfig: M-PHY timing information (RX_Min_SLEEP_NoConfig_Time_Capability)
- TStallNoConfig: M-PHY timing information (RX_Min_STALL_NoConfig_Time_Capability)

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_CAP_ind |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | TSleepNoConfig |  |  |  | Reserved |  |  |  |  | Flags |  | MaxHS |  | MaxPWM |  |  |
| 0 | TStallNoConfig |  |  |  |  |  |  |  | TSaveConfig |  |  |  |  |  |  |  |
| 0 | VersionInfo |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 31 — PACP_CAP_ind](images/fig-31.png)

**Figure 31 — PACP_CAP_ind**


##### 5.7.7.4 PACP_CAP_EXT1_ind

The PACP_CAP_EXT1_ind frame is shown in Figure 32. It gathers all evolutionary introduced capabilities defined from M-PHY specification revision 2.0 onwards. It shall be used in the last state of the Link Startup Sequence directly before transmission of the PACP_CAP_ind to notify the peer PA Layer of the local M-TX, M-RX and PA Layer capabilities (see Section 5.7.8). Legacy Devices prior to UniPro version 1.6 not being able to recognize PACP_CAP_EXT1_ind shall silently discard the reception of those PACP frames and proceed to PACP_CAP_ind reception. The frame’s fields shall be set as follows (source of the information given in parenthesis):
- Status
- Status[0]: MK2 Extension Support
- 1: PA exploits EoB extension <MK2, MK2>
- 0: PA does not exploit EoB extension <MK2, MK2>
- Status[1]: scrambling support
- 1: PA implements scrambling
- 0: PA does not implement scrambling
- Status[2]: PA RX skip symbol requirement
- 0: PA RX does not require skip symbol insertion
- 1: PA RX requires skip symbol insertion
- Status[3]: copy from attribute PA_Local_TX_LCC_Enable, fixed to 0b0
- 0: request to skip M-PHY Line Configuration states
- THibern8: M-PHY timing information (RX_Hibern8Time_Capability)
- TMinActivate: M-PHY timing information (RX_Min_ActivateTime_Capability)
- TAdvHibern8: M-PHY timing information (RX_Advanced_Hibern8Time_Capability)
- TAdvMinActivate: M-PHY timing information (RX_Advanced_Min_ActivateTime_Capability)
- RxAdvGranularity: M-PHY timing information (RX_Advanced_Granularity_Capability)
- MinRxTrailingClocks: (PA_MinRxTrailingClocks)
- RxPwmBurstClosureLength: (RX_PWM_BURST_Closure_Length_Capability)
- RxPwmG6G7SyncLength: M-PHY timing information
(RX_PWM_G6_G7_SYNC_LENGTH_Capability)
- RxLsPrepareLength: M-PHY timing information (RX_LS_PREPARE_LENGTH_Capability)
- RxHsG1SyncLength: M-PHY timing information (RX_HS_G1_SYNC_LENGTH_Capability)
- RxHsG1PrepareLength: M-PHY timing information
(RX_HS_G1_PREPARE_LENGTH_Capability)
- RxHsG2SyncLength: M-PHY timing information (RX_HS_G2_SYNC_LENGTH_Capability)
- RxHsG2PrepareLength: M-PHY timing information
(RX_HS_G2_PREPARE_LENGTH_Capability)
- RxHsG3SyncLength: M-PHY timing information (RX_HS_G3_SYNC_LENGTH_Capability)
- RxHsG3PrepareLength: M-PHY timing information
(RX_HS_G3_PREPARE_LENGTH_Capability)

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_CAP_EXT1_ind |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | THibern8 |  |  |  |  |  |  |  | TMinActivate |  |  |  | Status |  |  |  |
| 0 | TAdvHibern8 |  |  |  |  |  |  |  | TAdvMinActivate |  |  |  | RxAdvGranularity |  |  |  |
| 0 | MinRxTrailingClocks |  |  |  |  |  |  |  | RxPwmBurstClosureLength |  |  |  |  |  |  |  |
| 0 | RxLsPrepareLength |  |  |  |  |  |  |  | RxPwmG6G7SyncLength |  |  |  |  |  |  |  |
| 0 | RxHsG1PrepareLength |  |  |  |  |  |  |  | RxHsG1SyncLength |  |  |  |  |  |  |  |
| 0 | RxHsG2PrepareLength |  |  |  |  |  |  |  | RxHsG2SyncLength |  |  |  |  |  |  |  |
| 0 | RxHsG3PrepareLength |  |  |  |  |  |  |  | RxHsG3SyncLength |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 32 — PACP_CAP_EXT1_ind](images/fig-32.png)

**Figure 32 — PACP_CAP_EXT1_ind**


##### 5.7.7.5 PACP_CAP_EXT2_ind

The PACP_CAP_EXT2_ind frame is shown in Figure 33. It gathers all evolutionarily introduced capabilities defined from M-PHY specification revision 4.0 onwards. It shall be used in phase 5 of Link Startup Sequence before transmission of the PACP_CAP_EXT1_ind to notify the peer PA Layer of the local M-TX, M-RX, and PA Layer capabilities (see Section 5.7.8). Legacy Devices prior to UniPro version 1.8 not being able to recognize PACP_CAP_EXT2_ind shall silently discard the reception of those PACP frames and proceed to PACP_CAP_EXT1_ind or PACP_CAP_ind reception. The frame’s fields shall be set as follows (source of the information given in parenthesis):
- MaxHS: Maximum HS gear, or zero if HS mode is unavailable (TX_HSGEAR_Capability,
TX_HSMODE_Capability)
This field overrides the field with the same name that is found in PACP_CAP_ind frame.
- RxHsG4SyncLength: M-PHY timing information (RX_HS_G4_SYNC_LENGTH_Capability)
- RxHsG4PrepareLength: M-PHY timing information
(RX_HS_G4_PREPARE_LENGTH_Capability)
- RxHsAdaptInitial: M-PHY timing information (RX_HS_ADAPT_INITIAL_Capability)
- RxHsAdaptRefresh: M-PHY timing information (RX_HS_ADAPT_REFRESH_Capability)

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_CAP_EXT2_ind |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  | MaxHS |  |  |
| 0 | RxHsG4PrepareLength |  |  |  |  |  |  |  | RxHsG4SyncLength |  |  |  |  |  |  |  |
| 0 | RxHsAdaptRefresh |  |  |  |  |  |  |  | RxHsAdaptInitial |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 0 | Reserved CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 33 — PACP_CAP_EXT2_ind](images/fig-33.png)

**Figure 33 — PACP_CAP_EXT2_ind**


##### 5.7.7.6 PACP_EPR_ind


| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_EPR_ind |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 34 — PACP_EPR_ind](images/fig-34.png)

**Figure 34 — PACP_EPR_ind**


##### 5.7.7.7 PACP_TEST_MODE_req

The PACP_TEST_MODE_req frame is shown in Figure 35. It is used to set the peer Device in PHY testing

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_TEST_MODE_req |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 35 — PACP_TEST_MODE_req](images/fig-35.png)

**Figure 35 — PACP_TEST_MODE_req**


##### 5.7.7.8 PACP_GET_req

The PACP_GET_req frame is shown in Figure 36. This PACP frame shall be sent when a PA_LM_PEER_GET.req primitive is generated by the DME or when the PHY Test Feature requests it. The frame’s fields shall be set as follows:
- MIBattribute: defines the Attribute to be accessed in the peer Device

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_GET_req |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | MIBattribute |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | GenSelectorIndex |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 36 — PACP_GET_req](images/fig-36.png)

**Figure 36 — PACP_GET_req**


##### 5.7.7.9 PACP_GET_cnf

The PACP_GET_cnf frame is shown in Figure 37. When the DME generate the PA_LM_PEER_GET.rsp primitive or when the PHY Test Feature requests it, the PA Layer shall send the PACP_GET_cnf frame. The frame’s fields shall be set as follows:

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_GET_cnf |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | ConfigResultCode |  |  |  |  |  |  |  | Reserved |  |  |  |  |  |  |  |
| 0 | MIBvalue (high word) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | MIBvalue (low word) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 37 — PACP_GET_cnf](images/fig-37.png)

**Figure 37 — PACP_GET_cnf**


##### 5.7.7.10 PACP_SET_req

The PACP_SET_req frame is shown in Figure 38. This PACP frame shall be sent when a PA_LM_PEER_SET.req primitive is generated by the DME or when the PHY Test Feature requests it. The frame’s fields shall be set as follows:
- Cnf: defines the behavior of the receiving PA Layer
- 0: no PACP_SET_cnf frame shall be sent
- 1: a PACP_SET_cnf frame shall be sent to acknowledge the reception of the PACP_SET_req
frame and to return the result of the operation
- T: defines the target Attribute type (AttrSetTypeType)
- 0: NORMAL
- 1: STATIC
- MIBattribute: defines the Attribute to be accessed in the peer Device

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_SET_req |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | Cnf | T | Reserved |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | MIBattribute |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | GenSelectorIndex |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | MIBvalue (high word) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | MIBvalue (low word) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 38 — PACP_SET_req](images/fig-38.png)

**Figure 38 — PACP_SET_req**


##### 5.7.7.11 PACP_SET_cnf

The PACP_SET_cnf frame is shown in Figure 39. When the DME generates the PA_LM_PEER_SET.rsp primitive, the PA Layer shall send the PACP_SET_cnf frame. The frame’s fields shall be set as follows:

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_SET_cnf |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | ConfigResultCode |  |  |  |  |  |  |  | Reserved |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 39 — PACP_SET_cnf](images/fig-39.png)

**Figure 39 — PACP_SET_cnf**


##### 5.7.7.12 PACP_TEST_DATA

The PACP_TEST_DATA frame is shown in Figure 40. There are four variations of the basic PACP_TEST_DATA frame, each having a different FunctionID and different payload length. The frame is used in PHY testing as explained in Section 5.7.15. The TestPattern field carries the PHY test pattern. The transmitted patterns are defined in Section 5.7.15. The received patterns are undefined since the receiver shall only check the header, the length, and the checksum

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_PA |  |  |  |  |  |  |  | EscParam_PA = PACP_BEGIN |  |  |  |  |  |  |  |
| 0 | PACP_FunctionID = PACP_TEST_DATA |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | TestPattern[0] |  |  |  |  |  |  |  | TestPattern[1] |  |  |  |  |  |  |  |
| 0 | TestPattern[2] |  |  |  |  |  |  |  | TestPattern[3] |  |  |  |  |  |  |  |
| 0 | ... |  |  |  |  |  |  |  | ... |  |  |  |  |  |  |  |
| 0 | TestPattern[n-2] |  |  |  |  |  |  |  | TestPattern[n-1] |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 40 — PACP_TEST_DATA](images/fig-40.png)

**Figure 40 — PACP_TEST_DATA**

