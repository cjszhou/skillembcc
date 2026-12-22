---
spec: UniPro
spec_version: "v1.8"
section: "5.8.2"
title: "5.8.2 PHY Adapter M-PHY-Specific Attributes"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.8 Management Information Base and Protocol Constants"]
pdf_pages: "150-159"
printed_pages: "128-137"
has_tables: true
figures: []
---

# 5.8.2 PHY Adapter M-PHY-Specific Attributes



**Table 27 — PHY Adapter (gettable, dynamic) M-PHY-Specific Attributes**
| Attribute | Attribute ID | Description | Unit | Valid Attribute Value(s) |
|---|---|---|---|---|
| PA_RemoteVerInfo | 0x15A0 | Peer Device version information. Available after a successful Link StartUp Sequence. | 16-bit word | See Section 9.9 |



**Table 28 — PHY Adapter (gettable, settable) M-PHY-Specific Attributes**
| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| PA_TxHsG1SyncLength | 0x1552 | Start of Burst: High Speed Synchronization pattern Length in HS-G1 Follows [MIPI02] definition for TX_HS_SYNC_LENGTH | Integer | – | Bit [7:6]: 0 to 1 Bit [5:0]: 0 to 15 A value of 255 is also valid, but indicates non-existence of this Gear at the peer Device |  | Bit [7:6]: 1 Bit [5:0]: 15 |
| PA_TxHsG1PrepareLength | 0x1553 | Start of Burst: Minimum Prepare time in HS-G1 Follows [MIPI02] definition for TX_HS_PREPARE_LENGTH | Integer | – | 0 to 15 A value of 255 is also valid, but indicates non-existence of this Gear at the peer Device |  | 15 |
| PA_TxHsG2SyncLength | 0x1554 | Start of Burst: High Speed Synchronization pattern Length in HS-G2 Follows [MIPI02] definition for TX_HS_SYNC_LENGTH | Integer | – | Bit [7:6]: 0 to 1 Bit [5:0]: 0 to 15 A value of 255 is also valid, but indicates non-existence of this Gear at the peer Device |  | Bit [7:6]: 1 Bit [5:0]: 15 |
| PA_TxHsG2PrepareLength | 0x1555 | Start of Burst: Minimum Prepare time in HS-G2 Follows [MIPI02] definition for TX_HS_PREPARE_LENGTH | Integer | – | 0 to 15 A value of 255 is also valid, but indicates non-existence of this Gear at the peer Device |  | 15 |
| PA_TxHsG3SyncLength | 0x1556 | Start of Burst: High Speed Synchronization pattern Length in HS-G3 Follows [MIPI02] definition for TX_HS_SYNC_LENGTH | Integer | – | Bit [7:6]: 0 to 1 Bit [5:0]: 0 to 15 A value of 255 is also valid, but indicates non-existence of this Gear at the peer Device |  | Bit [7:6]: 1 Bit [5:0]: 15 |

128

| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| PA_TxHsG3PrepareLength | 0x1557 | Start of Burst: Minimum Prepare time in HS-G3 Follows [MIPI02] definition for TX_HS_PREPARE_LENGTH | Integer | – | 0 to 15 A value of 255 is also valid, but indicates non-existence of this Gear at the peer Device |  | 15 |
| PA_TxMk2Extension | 0x155A | Peer supports MK2 signaling (inbound direction) | Enum | – | 0=unsupported 1=supported | 0 | 0= unsupported |
| PA_PeerScrambling | 0x155B | Peer supports scrambling | Enum | – | 0=unsupported 1=supported | 0,1 | 0= unsupported |
| PA_TxSkip | 0x155C | Peer indicates requirement for skip symbol insertion (Set during Link Startup) | Enum | – | 0=not required 1=required | 0,1 | not required |
| PA_TxSkipPeriod | 0x155D | A skip symbol <MK4,MK4> shall be inserted at least every interval with a number of PA_PDUs equal to PA_TxSkipPeriod The value 250 should correspond to +/- 2000ppm difference between local and peer | Integer | – | 200-10000 | – | 250 |
| PA_Local_TX_LCC_Enable | 0x155E | Local M-PHY Line Configuration Enable | Boolean | – | Fixed to 0=NO 1=YES is deprecated | 0 | 0=NO |
| PA_Peer_TX_LCC_Enable | 0x155F | Peer M-PHY Line Configuration Enable Updated on reception of PACP_CAP_EXT1_ind frame | Boolean | – | 0=NO 1=YES is deprecated | 0 | 0=NO |
| PA_ConnectedTxDataLanes | 0x1561 | Number of TX Data Lanes connected | Integer | – | 0 to PA_Max DataLanes | 0 to PA_AvailTx DataLanes | 0 |

129

| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| PA_TxGear | 0x1568 | TX Gear in PWM or HS Mode | Enum | – | PWM_G1 =1 PWM_G2 =2 PWM_G3 =3 PWM_G4 =4 PWM_G5 =5 PWM_G6 =6 PWM_G7 =7 HS_G1=1 HS_G2=2 HS_G3=3 HS_G4=4 | PWM_G1 | PWM_G1 |
| PA_TxTermination | 0x1569 | TX Termination | Enum | – | OFF=0 ON=1 | OFF ON | OFF |
| PA_HSSeries | 0x156A | TX and RX Frequency Series in High Speed Mode | Enum | – | A=1 B=2 |  | A |
| PA_PWRMode4 | 0x1571 | TX/RX Power Mode: TX[b3:b0] RX[b7:b4] Setting of this Attribute triggers the Link Configuration procedure (see Section 5.7.12). | Enum | – | Fast_Mode=1 Slow_Mode=2 FastAuto_Mode =4 SlowAuto_Mode =5 | Slow_Mode, SlowAuto_ Mode | SlowAuto_ Mode |
| PA_ConnectedRxDataLanes1 | 0x1581 | Number of RX Data Lanes connected | Integer | – | 0 to PA_Max DataLanes | 0 to PA_AvailRxD ataLanes | 0 |

130

| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| PA_RxGear | 0x1583 | RX Gear in PWM or HS Mode | Enum | – | PWM_G1 =1 PWM_G2 =2 PWM_G3 =3 PWM_G4 =4 PWM_G5 =5 PWM_G6 =6 PWM_G7 =7 HS_G1=1 HS_G2=2 HS_G3=3 HS_G4=4 | PWM_G1 | PWM_G1 |
| PA_RxTermination | 0x1584 | RX Termination | Enum | – | OFF=0 ON=1 | OFF, ON | OFF |
| PA_Scrambling | 0x1585 | Scrambling Request | Enum | – | OFF=0 ON=1 | OFF,ON | OFF |
| PA_MaxRxPWMGear | 0x1586 | Maximum RX Low Speed Gears (PWM) | Integer | – | PWM_G1 =1 PWM_G2 =2 PWM_G3 =3 PWM_G4 =4 PWM_G5 =5 PWM_G6 =6 PWM_G7 =7 | PWM_G1 to RX_PWM GEAR_ Capability | PWM_G1 |
| PA_MaxRxHSGear | 0x1587 | Maximum RX High Speed Gears (HS) 0 means no HS available | Integer | – | NO_HS=0 HS_G1=1 HS_G2=2 HS_G3=3 HS_G4=4 | NO_HS to RX_HS GEAR_ Capability | NO_HS |

131

| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| PA_PACPReqTimeout | 0x1590 | Expiration value of the PACP_REQUEST_TIMER when the PA Layer is waiting for a cnf Message (see Section 5.7.12.6 & Section 5.7.14.3). The actual duration of the timeout period shall be the value set in the Attribute ±10% | Integer | ms | 1 to 63 |  | 63 |
| PA_PACPReqEoBTimeout | 0x1591 | Expiration value of the PACP_REQUEST_TIMER when the PA Layer is waiting for the end of burst (see Section 5.7.12.6) The actual duration of the timeout period shall be the value set in the Attribute ±10% | Integer | ms | 1 to 15 |  | 15 |
| PA_LogicalLaneMap1 | 0x15A1 | Logical to Physical Lane mapping Attribute contains a valid value after a successful Link StartUp Sequence TX Lanes: Bits [1:0]: Physical Lane of Logical Lane 0 Bits [3:2]: Physical Lane of Logical Lane 1 Bits [5:4]: Physical Lane of Logical Lane 2 Bits [7:6]: Physical Lane of Logical Lane 3 RX Lanes: Bits [9:8]: Physical Lane of Logical Lane 0 Bits [11:10]: Physical Lane of Logical Lane 1 Bits [13:12]: Physical Lane of Logical Lane 2 Bits [15:14]: Physical Lane of Logical Lane 3 | 16-bit word | – | Implementation-specific |  | Any |
| PA_SleepNoConfigTime1 | 0x15A2 | Minimum time to wait between bursts in PWM mode when no new configuration was performed | Integer | SI | 1 to 15 |  | 15 |
| PA_StallNoConfigTime1 | 0x15A3 | Minimum time to wait between bursts in HS mode when no new configuration was performed | Integer | SI | 1 to 255 |  | 255 |
| PA_SaveConfigTime1 | 0x15A4 | Minimum time to wait between bursts when a new configuration was performed | Integer | 40 ns | 1 to 2503 |  | 250 |

132

| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) |  | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|---|
| PA_RxHSUnterminationCapability | 0x15A5 | Specifies whether or not the inbound Link supports unterminated line in HS mode | Boolean | – | FALSE=0 TRUE=1 |  | FALSE | FALSE |
| PA_RxLSTerminationCapability | 0x15A6 | Specifies whether or not the inbound Link supports terminated line in PWM mode | Boolean | – | FALSE=0 TRUE=1 |  | FALSE | FALSE |
| PA_Hibern8Time | 0x15A7 | Minimum time to wait in HIBERN8 before allowing a M-TX to exit HIBERN8 | Integer | PA_ Granular ity | 0 to 10000 |  |  | 128 |
| PA_TActivate | 0x15A8 | Time to wait before activating a burst in order to wake-up peer M-RX | Integer | PA_ Granular ity | 1 to 10000 |  |  | 16 |
| PA_LocalVerInfo | 0x15A9 | Local version info Delivered during Link Startup Sequence to the peer Device and stored in PA_RemoteVerInfo in the peer Device. | 16-bit word | – | See Section 9.9 |  |  | 0 |
| PA_Granularity | 0x15AA | Granularity for PA_TActivate and PA_Hibern8Time | Integer | µs | 1=1 µs 2=4 µs 3=8 µs 4=16 µs 5=32 µs 6=100 µs |  |  | 6 |
| PA_MK2ExtensionGuardBand | 0x15AB | MK2 extension time | Integer | PA_ Granular ity | 0 to 10000 | 0 |  | 0 |
| PA_PWRModeUserData [0 to 11] | 0x15B0 to 0x15BB | Data to be sent within PACP_PWR_req and delivered to the peer DME | 12x 16-bit word | – | See Table 102 |  |  | 0 |
| PA_PACPFrameCount2 | 0x15C0 | Number of valid PACP frames received | Integer | – | 0 to 4294967295 |  |  | 0 |
| PA_PACPErrorCount2 | 0x15C1 | Number of erroneous PACP frames received | Integer | – | 0 to 4294967295 |  |  | 0 |

133

| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| PA_PHYTestControl | 0x15C2 | PHY Test Feature control register b0 : ContBurst b1 : CfgReady b2 : LineReset b3 : TestPatternTransmit b4 : TestPatternSelect b5 : Adapt Setting this Attribute has side-effects (see Section 5.7.15). | 6-bit word | – | All |  | 0 |
| PA_TxHsG4SyncLength | 0x15D0 | Start of Burst: High Speed Synchronization pattern Length in HS-G4 Follows [MIPI02] definition for TX_HS_SYNC_LENGTH | Integer | – | Bit [7:6]: 0 to 1 Bit [5:0]: 0 to 15 A value of 255 is also valid, but indicates non-existence of this Gear at the peer Device |  | Bit [7:6]: 1 Bit [5:0]: 15 |
| PA_TxHsG4PrepareLength | 0x15D1 | Start of Burst: Minimum Prepare time in HS-G4 Follows [MIPI02] definition for TX_HS_PREPARE_LENGTH | Integer | – | 0 to 15 A value of 255 is also valid, but indicates non-existence of this Gear at the peer Device |  | 15 |
| PA_PeerRxHsAdaptRefresh | 0x15D2 | Start of Burst: High Speed adaption pattern Length Follows [MIPI02] definition for TX_HS_ADAPT_LENGTH when M-PHY is configured for ADAPT state. | Integer | – | Bit [7]: 0 to 1 Bit [6:0]: 0 to 127 A value of 255 is also valid, but indicates non-existence of ADAPT support at the peer device receiver |  | 0 |
| PA_PeerRxHsAdaptInitial | 0x15D3 | Start of Burst: High Speed adaption pattern Length Follows [MIPI02] definition for TX_HS_ADAPT_LENGTH when M-PHY is configured for ADAPT state. | Integer | – | Bit [7]: 0 to 1 Bit [6:0]: 0 to 127 A value of 255 is also valid, but indicates non-existence of ADAPT support at the peer device receiver |  | 0 |
| PA_TxHsAdaptType | 0x15D4 | Adapt Type selector (See Section 5.7.12.4) | Enum | – | 00 = REFRESH 01 = INITIAL 10 = Reserved 11 = No ADAPT |  | 11 |

134

| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| PA_AdaptAfterLRSTInPA_INIT5 | 0x15D5 | Adapt Type selector This value is used in PACP_PWR_req which is transmitted in SlowAuto_Mode as part of PA_INIT (see Section 5.7.10) | Enum | – | 00 = REFRESH 01 = INITIAL 10 = Previous ADAPT value 11 = No ADAPT |  | 10 |

Note: Attribute should be set only when needed by PHY Testing (see Section 5.7.15). 1. Statistic. See Section 9.3 for reset behavior. 2. 3. For backward compatibility with UniPro v1.6x the range is limited to 250. Implementers may choose to extend the range to account for application specific requirements. 4. Starting from UniPro v1.8, it is deprecated for the Application to issue power mode change requests with PWR_MODE set to 7 (UNCHANGED). The UniPro PA layer shall reject such requests locally. This means that if the PA layer receives PA_LM_SET.req(AttrSetType, MIBattribute, MIBvalue, SelectorIndes) with MIBAttribute = PA_PWRMode and MIBvalue= UNCHANGED, then the PA layer shall generate PA_LM_SET.cnf_L() with ConfigResultCode=INVALID_MIB_ATTRIBUTE_VALUE. However, for backward compatibility in cases where UniPro v1.8 is able to communicate with an earlier UniPro version, the PA receiver must support Power Mode Change requests with PWR_MODE set to UNCHANGED. 5. If PA_AdaptAfterLRSTInPA_INIT == 00, then the 'Adapt' field in PACP_PWR_req is set to 00 (REFRESH) if PA_AdaptAfterLRSTInPA_INIT == 01, then the 'Adapt' field in PACP_PWR_req is set to 01 (INITIAL) if PA_AdaptAfterLRSTInPA_INIT == 11, then the 'Adapt' field in PACP_PWR_req is set to 11 (No ADAPT) if PA_AdaptAfterLRSTInPA_INIT == 10, then the following values shall be used: 'Adapt' = 00 in PACP_PWR_req if previous PMC had REFRESH as 'Adapt'. 'Adapt' = 01 in PACP_PWR_req if previous PMC had INITAL as 'Adapt'. 'Adapt' = 11 in PACP_PWR_req if previous PMC had 'NO ADAPT' as 'Adapt' 135
This page intentionally left blank.
