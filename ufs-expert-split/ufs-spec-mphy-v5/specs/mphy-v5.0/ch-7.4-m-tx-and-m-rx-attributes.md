---
spec: M-PHY
spec_version: "v5.0"
section: "7.4"
title: "7.4 M-TX and M-RX Attributes"
parent_sections: ["7 The Protocol Interface"]
pdf_pages: "165-189"
printed_pages: "145-169"
has_tables: true
figures: []
---

# 7.4 M-TX and M-RX Attributes

Capability, configuration and status attributes for an M-TX are listed in Table 39, Table 40, and Table 41, respectively, and for an M-RX these attributes are listed in Table 42, Table 43, and Table 44. Capability attributes describe the capabilities of an implementation and shall be read-only. Currently, only one status attribute is defined for a MODULE to provide the current operating state of the MODULE. No request, such as M-CTRL-CFGSET.request, shall be made by Protocol to write any value to any capability or status attribute. Any write request, such as M-CTRL-CFGSET.request, to a capability or status attribute shall be ignored and shall not be responded by a MODULE. Configuration attributes are used for configuring a MODULE based on applicable capabilities, if there are any, to control its behavior. Configuration attributes shall be readable and writable. A write request, such as M-CTRL-CFGSET, to a configuration attribute shall hold a valid AttributeID and attribute value corresponding to that AttributeID. The attribute value shall not violate range of values of applicable capabilities, if any, for that attribute. Validity check of AttributeID and its corresponding value for a write request may not be performed in a MODULE. A read request, such as M-CTRL-CFGGET, to a configuration or capability attribute shall hold a valid AttributeID. Validity check of AttributeID for a read request may not be performed in a MODULE. No request, such as M-CTRL-CFGGET.request, shall be made by the Protocol Layer to read a value from a write-only attribute. Any read request, such as M-CTRL-CFGGET.request, to a write-only attribute shall be ignored and shall not be responded by a MODULE. The “Attribute Name” column in the tables specifies a symbolic name in a human readable form for an attribute. The “AttributeID” column contains a hexadecimal code for an attribute which shall be used in read or write request made to an attribute. The parameter MIBattribute of M-CTRL-CFGGET.request and M-CTRL-CFGSET.request service primitives shall contain AttributeID of an attribute. The “Description” column of an attribute provides a brief description of the attribute and four optional fields.
- 
The “Existence depends on” field of an attribute contains capability attributes that are applicable for its existence. An attribute becomes an Existence-dependant attribute if the “Description” contains an “Existence Depends on” field. An Existence-dependent attribute exists if all attributes listed in its “Existence Depends on” field are “TRUE”. Before making any read or write access to an existence dependant attribute, the Protocol shall ensure that all the applicable attributes for its existence are realizable to logical “TRUE” condition. If any of the attributes listed in the “Existence Depends on” field of an Existence-dependant attribute results in a logical “FALSE” condition then no access shall be made to that Existence-dependant attribute. For example, before accessing TX_Advanced_Hibern8Time_Capability attribute, TX_Advanced_Granularity_Capability attribute’s value is verified because the latter attribute is listed in the former attribute’s “Existence Depends on” field (see Table 39). The TX_Advanced_Hibern8Time_Capability attribute is accessed if and only if TX_Advanced_Granularity_Capability attribute’s value is “TRUE”.
- 
The “Value depends on” field of an attribute contains capability attributes that are applicable for defining its value. While writing to an attribute that has a “Value Depends on” field, the value being written to the attribute shall not exceed the worst-case value limits defined for those capability attributes that are listed in its “Value Depends on” field. For example, to set the TX_HSGEAR attribute’s value, the TX_HSGEAR_Capability attribute value must be read, as this attribute is listed in the former attribute’s “Value Depends on” field. For example, if the value of the TX_HSGEAR_Capability attribute is 3, then the value of the TX_HSGEAR attribute must be in the range [1, 3] (worst-case value limit).
- 
The “Req’d Values” field is applicable only to configuration attributes. If a configuration attribute is supported by a MODULE, then the MODULE shall support all values or range of values specified in the The “Req’d Values” field of that configuration attribute.
- 
The “Reset Value” field is applicable to configuration attributes only and specifies the default value of an attribute. A configuration attribute shall hold this default value after exiting the DISABLED state. The “FSM” column of an attribute contains those FSM types that this attribute shall be applicable. So, this column specifies the validity of an attribute to be used in either TYPE-I or TYPE-II or both (TYPE-I and TYPE-II). The “Type” column of an attribute specifies the type of data (as used in most common programming languages) it holds. The “Bits” column of an attribute either recommends or mandates which bits to use for representing the possible values listed inside an attribute’s value range. The “Range” column of an attribute specifies permissible limits of range of values that an attribute can take. Supported value range for an attribute shall not exceed the range of values specified in the “Range” column of that attribute.


**Table 39 — M-TX Capability Attributes**
| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| TX_HSMODE_Capability | 0x01 | Specifies support for HS-MODE. | Both | Bool | B[0]1 | TRUE = 1 |
| TX_HSGEAR_Capability | 0x02 | Specifies supported HS-GEARs. | Both | Enum | B[2:0]1 | HS_G1_ONLY = 1, HS_G1_TO_G2 = 2, HS_G1_TO_G3 = 3, HS_G1_TO_G4 = 4, HS_G1_TO_G5 = 5 |
| TX_PWMG0_Capability | 0x03 | Specifies support for PWM-G0. | TYPE-I | Bool | B[0]1 | NO = 03 |
| TX_PWMGEAR_Capability | 0x04 | Specifies support for PWM-GEAR. | TYPE-I Enum |  |  | B[2:0]1 PWM_G1_ONLY = 1, Reserved: 2 to 73 |
| TX_Amplitude_Capability | 0x05 | Specifies supported signal amplitude levels. | Both | Enum | B[1:0]1 | SMALL_AMPLITUDE_ONLY = 1, LARGE_AMPLITUDE_ONLY = 2, LARGE_AND_SMALL_AMPLITUDE = 33 |
| TX_ExternalSYNC_Capability | 0x06 | Specifies support for external SYNC pattern. | Both | Bool | B[0] | FALSE = 0, TRUE = 1 |
| TX_HS_Unterminated_LINE_Drive_Capability | 0x07 | Specifies whether or not M-TX supports driving an unterminated LINE in HS-MODE. | Both | Bool | B[0]1 | NO = 0, YES = 1 |
| TX_LS_Terminated_LINE_Drive_Capability | 0x08 | Specifies whether or not M-TX supports driving a terminated LINE in LS-MODE. | Both | Bool | B[0]1 | NO = 0, YES = 1 |
| TX_Min_SLEEP_NoConfig_Time_Capability | 0x09 | Specifies minimum time (in SI) in SLEEP state needed when inline configuration was not performed. | Both | Int |  | B[3:0]1 1 to 15 |
| TX_Min_STALL_NoConfig_Time_Capability | 0x0A | Specifies minimum time (in SI) in STALL state needed when inline configuration was not performed. | Both | Int |  | B[7:0]1 1 to 255 |
| TX_Min_SAVE_Config_Time_Capability2 | 0x0B | Specifies minimum reconfiguration time (in 40 ns steps). This applies only to SLEEP and STALL states. Is set to 250 (10000 ns), if TX_Extended_Min_SAVE_Config_Time_c apability exists. | Both | Int |  | B[7:0] 1 to 250 (10000 ns) |

147

| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| TX_REF_CLOCK_SHARED_Capability | 0x0C | Specifies support for a shared reference clock. | TYPE-I | Bool | B[0]1 | NO = 0, YES = 1 |
| TX_PHY_MajorMinor_Release_Capability | 0x0D | Specifies the major and minor numbers of the M-PHY version supported by the M-TX. | Both | Int |  | B[7:4] Major version number, 0 to 9 |
|  |  |  |  |  |  | B[3:0] Minor version number, 0 to 9 |
| TX_PHY_Editorial_Release_Capability | 0x0E | Specifies the sequence number of the M-PHY version supported by the M-TX. | Both | Int |  | B[7:0] 0 to 99 |
| TX_Hibern8Time_Capability | 0x0F | Specifies minimum time (in 100 µs steps) in HIBERN8 state. | Both | Int |  | B[7:0] 1 to 128 (100 µs to 12.8 ms) |
| TX_Advanced_Granularity_Capability | 0x10 | Support and degree of fine granularity steps for a reduced time in HIBERN8 state. If a finer granularity is specified, all coarser granularities shall be supported. | Both | Int | B[2:1] | step size b00 = 4 µs b01 = 8 µs b10 = 16 µs b11 = 32 µs |
|  |  |  |  |  | B[0] | supports fine granularity steps: No = 0 (100 µs step) Yes = 1 |
| TX_Advanced_Hibern8Time_Capability | 0x11 | Specifies minimum time in HIBERN8 state when advanced granularity is supported in steps defined by TX_Advanced_Granularity_Capability. Existence depends on: TX_Advanced_Granularity_Capability | Both | Int |  | B[7:0] 1 to 128 |
| TX_HS_Equalizer_Setting_Capability | 0x12 | Support for transmit path de-emphasis for HS-MODE | Both | Int | B[6:0] | TX equalization capabilities4: B[0]: De-emphasis of 0.8 dB supported B[1]: De-emphasis of 1.6 dB supported B[2]: De-emphasis of 2.5 dB supported B[3]: De-emphasis of 3.5 dB supported B[4]: De-emphasis of 4.7 dB supported B[5]: De-emphasis of 6.0 dB supported B[6]: De-emphasis of 7.6 dB supported For all bits:<br>1: Supported<br>0: Not supported |

148

| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| TX_Extended_Min_SAVE_Config_Time_Granu larity_Capability | 0x13 | Support for TX_Extended_Min_SAVE_Config_Time_C apability. | Both | Int | B[0] | 0: Not supports 1: Supported |
| TX_Extended_Min_SAVE_Config_Time_Capa bility | 0x14 | Specifies minimum reconfiguration time (in 1 µs steps). This applies only to SLEEP and STALL states. Existence depends on: TX_Extended_Min_SAVE_Config_Ti me_Granularity_Capability. | Both | Int |  | B[6:0] 1 to 100 (100 µS) |

Note: 1. Recommended bit assignment. 2. There is a potential timing mismatch between the setting of this capability, implementation width of RMMI when the prior gear is PWM-G1. As neither timing nor width is defined at the RMMI interface, if such a hazard exists for an M-PHY implementation, then the M-PHY IP has to advertise this in its data sheet. This allows the implementer to ensure the protocol and the selected M-PHY IP are in a good match and allows sufficient time for attributes to be updated. Since the sensitivity is only in PWM- G1, the protocol has to take the current GEAR into account while computing the minimum time between BURSTs after a configuration change. 3. PWM-G0 and PWM-G2 to PWM-G7 are no longer supported from M-PHY v5.0. Associated attributes are obsolete. 4. The TX equalization values are intended to cover a certain range. The attribute settings provide some possible nominal values. Actual values are implementation specific. Also tolerances are not specified. 149


**Table 40 — M-TX Configuration Attributes**
| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| TX_MODE | 0x21 | M-TX operating mode. Req’d Value: LS_MODE and HS_MODE Reset Value: Depends on ResetMode (see Section 7.3.7.1) | Both |  |  | Enum B[1:0]1 LS_MODE = 1, HS_MODE = 2 |
| TX_HSRATE_Series | 0x22 | HS mode RATE series value of M-TX. Req’d Value: A and B Reset Value: A | Both |  | Enum B[1:0]1 A = 1, | B = 2 |
| TX_HSGEAR | 0x23 | HS-GEAR value of M-TX. Value depends on: TX_HSGEAR_Capability Req’d Value: HS_G1 Reset Value: HS_G1 | Both |  | Enum B[2:0]1 | HS_G1 = 1, HS_G2 = 2, HS_G3 = 3, HS_G4 = 4, HS_G5 = 5 |
| TX_PWMGEAR | 0x24 | PWM-GEAR value of M-TX. Value depends on: TX_PWMGEAR_Capability Req’d Value: PWM_G1 Reset Value: PWM_G1 | TYPE-I |  | Enum B[2:0]1 | Reserved: 0, PWM_G1 = 1, Reserved: 2 to 711 |
| TX_Amplitude | 0x25 | Type of drive strength on PINs at M-TX. Value depends on: TX_Amplitude_Capability TX_HSGEAR_Capability13 Reset Value: LARGE_AMPLITUDE | Both |  |  | Enum B[1:0]1 SMALL_AMPLITUDE = 1, LARGE_AMPLITUDE = 2 |
| TX_HS_SlewRate | 0x26 | Slew Rate control of M-TX output driver. Reset Value: see 2 | Both | Int |  | B[7:0]3 0 to 2554 |
| TX_SYNC_Source | 0x27 | Source of synchronization pattern at M-TX. Existence depends on: TX_ExternalSync_Capability Req’d Value: INTERNAL_SYNC Reset Value: INTERNAL_SYNC | Both | Enum | B[0]1 | INTERNAL_SYNC = 0, EXTERNAL_SYNC = 1 |

150

| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| TX_HS_SYNC_LENGTH | 0x28 | High Speed Synchronization pattern length of M-TX in SI. Req’d Values: FINE, COARSE, 0 to 15 Reset Values: IF (Tx_ResetMode = HS_MODE) COARSE, 12 ELSE COARSE, 15 | Both | Int | B[7:6] | SYNC_range FINE = 0, COARSE = 1 |
|  |  |  |  |  | B[5:0] | SYNC_length6 1 to 15 for FINE, 0 to 15 for COARSE |
| TX_HS_PREPARE_LENGTH7 | 0x29 | HS PREPARE length multiplier for M-TX. Req’d Values: 0 to 156 Reset Value: 156 | Both | Int |  | B[3:0]1 0 to 15 |
| TX_LS_PREPARE_LENGTH7 | 0x2A | PWM-BURST or SYS-BURST PREPARE length multiplier for M-TX. Req’d Values: 0 to 107 Reset Value: 107 | Both | Int |  | B[3:0]1 0 to 10 |
| TX_HIBERN8_Control | 0x2B | M-TX HIBERN8 state control. Req’d Values: ENTER, EXIT Reset Value: ENTER for Local RESET EXIT for LINE-RESET | TYPE-I TYPE-II8 | Bool | B[0]1 | EXIT = 0, ENTER = 1 |
| TX_LCC_Enable | 0x2C | LCCs support by the M-TX. This attribute setting is immediately effective upon receipt of M-CTRL-CFGREADY.request (see Section 4.7.4.2). Req’d Values: NO12 Reset Value: NO9 | TYPE-I | Bool | B[0]1 | NO = 012 |
| TX_PWM_BURST_Closure_Extension | 0x2D | BURST CLOSURE sequence duration in SI. The value shall be greater than, or equal to, the value of RX_PWM_Burst_ Closure_Length_Capability. Req’d Values: 0 to 255 Reset Value: 32 | TYPE-I | Int |  | B[7:0]1 0 to 255 |
| TX_BYPASS_8B10B_Enable | 0x2E | Bypass 8b10b encoding operation at M-TX. Req’d Value: FALSE Reset Value: FALSE | Both | Bool | B[0]1 | FALSE = 0, TRUE = 1 |

151

| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| TX_DRIVER_POLARITY | 0x2F | M-TX output driver polarity. Req’d Values: NORMAL, INVERTED Reset Value: NORMAL for local RESET. LINE-RESET shall not reset the value of this attribute. | Both | Enum | B[0]1 | NORMAL = 0, INVERTED = 1 |
| TX_HS_Unterminated_LINE_Drive_Enable | 0x30 | Enable M-TX to drive unterminated LINE in HS-MODE. Existence depends on: TX_HS_Unterminated_LINE_Drive_Capability Req’d Values: NO Reset Value: NO | Both | Bool | B[0]1 | NO = 0 |
| TX_LS_Terminated_LINE_Drive_Enable | 0x31 | Enable M-TX to drive terminated LINE in LS-MODE. Existence depends on: TX_LS_Terminated_LINE_Drive_Capability Req’d Values: NO, YES Reset Value: NO | Both | Bool | B[0]1 | NO = 0, YES=1 |
| TX_LCC_Sequencer | 0x32 | To set bits for carrying out multiple LCC-READ or LCC-WRITE operations. To perform an LCC operation the corresponding bit for this attribute shall be set. TX_LCC_Sequencer bits are cleared by M-TX when it issues the associated LCC request. This attribute setting is immediately effective upon receipt of M-CTRL-CFGREADY.request (see Section 4.7.4.2). Req’d Values: 012 Reset Values: 0 (no READ or WRITE operation requested) | TYPE-I | Enum |  | B[7:0] B[7:0] Reserved, set to 012. |

152

| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| TX_Min_ActivateTime | 0x33 | Specifies minimum activate time needed in 100 µs steps. This value must be greater than or equal to the smaller of RX_Min_ActivateTime_Capability or RX_Advanced_Min_ActivateTime_ Capability from the remote M-RX. Reset Values: IF (Tx_ResetMode = HS_MODE) 4 ELSE 15 | Both | Int |  | B[3:0] 1 to 15 |
| TX_PWM_G6_G7_SYNC_LENGTH | 0x34 | Synchronization pattern length of M-TX, in SI, for PWM-G6 and PWM-G7 in LS-MODE. Existence depends on: TX_PWMGEAR_Capability Req’d Values: COARSE, 1511 Reset Values: COARSE, 15 | TYPE-I | Int | B[7:6] | SYNC_range FINE = 0, COARSE = 1 |
|  |  |  |  |  |  | B[5:0] SYNC_length5 0 to 15 |
| TX_Advanced_Granularity_Step | 0x35 | Support and degree of fine granularity steps for TACTIVATE Reset Value: 0 | Both | Int | B[2:1] | step size b00 = 4 µs b01 = 8 µs b10 = 16 µs b11 = 32 µs |
|  |  |  |  |  | B[0] | Supports advanced granularity No = 0 Yes = 1 |
| TX_Advanced_Granularity | 0x36 | Specifies minimum activate time when advanced granularity is supported in steps defined by TX_Advanced_Granularity_Step. The configured value has to meet the requirements of TACTIVATE in Table 5. Reset Value: 15 | Both | Int |  | B[3:0] 1 to 15 |

153

| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| TX_HS_Equalizer_Setting | 0x37 | HS Transmit path de-emphasis value selection. Existence depends on: TX_HS_Equalizer_Setting_Capability Value depends on: TX_HS_Equalizer_Setting_Capability Required Values: Support for de-emphasis from 0 dB up to 8.6 dBReset Value: 0 for local RESET. LINE-RESET shall not reset the value of this attribute. | Both | Int | B[2:0] | b000: No de-emphasis selected, b001: De-emphasis of 0.8 dB selected, b010: De-emphasis of 1.6 dB selected, b011: De-emphasis of 2.5 dB selected, b100: De-emphasis of 3.5 dB selected, b101: De-emphasis of 4.7 dB selected, b110: De-emphasis of 6.0 dB selected, b111: De-emphasis of 7.6 dB selected |
| TX_Min_SLEEP_NoConfig_Time | 0x38 | This amount of time (in SI) ensures M-RX has transitioned to termination disable entering SLEEP. Greater than or equal to the larger of TX_Min_SLEEP_NoConfig_Time_Capability and RX_Min_SLEEP_NoConfig_Time_Capability. Reset Value: 15. | Both | Int |  | B[3:0] 1 to 15 |
| TX_Min_STALL_NoConfig_Time | 0x39 | This amount of time (in SI) ensures M-RX has transitioned to termination disable entering STALL. Greater than or equal to the larger of TX_Min_STALL_NoConfig_Time_Capability and RX_Min_STALL_NoConfig_Time_Capability. Reset Value: 255. | Both | Int |  | B[7:0] 1 to 255 |
| TX_HS_ADAPT_LENGTH | 0x3A | High Speed adaptation pattern length of M-TX. Required Values: FINE, COARSE, 0 to 127 Reset Values: COARSE, 17 | Both | Int | B[7] | ADAPT_range FINE = 0, COARSE = 1 |
|  |  |  |  |  | B[6:0] | ADAPT_length10 0 to 127 for FINE 0 to 17 for COARSE |

Note: 1. Recommended bit assignment. 2. Implementation should ensure that the TX_HS_SlewRate value does not violate other parameter specifications. 3. 256 steps monotonically decreasing. 4. “0” represents the fastest slew rate value and “255” represents the slowest slew rate value. Maximum number of possible steps are 256 (0 to 255). An implementation may support less than 256 steps but be able to interpret the 8-bit range. 5. Actual SYNC length is calculated using the formula for TSYNC in Table 7. 6. Actual HS PREPARE length is calculated using the formula for THS_PREPARE in Table 7 with TX_HSGEAR.
154
7. Actual PWM PREPARE length is calculated using the formula for TPWM_PREPARE in Table 7 with TX_PWMGEAR. 8. TYPE-II with embedded HIBERN8 exit control. See Section 4.7.1.3. 9. The Reset Value was changed from YES to NO from M-PHY version v4.1 onward. 10. Actual ADAPT length is calculated using the formula for TADAPT in Table 7. 11. PWM-G0 and PWM-G2 to PWM-G7 are no longer supported in M-PHY v5.0. Associated attributes are obsolete. 12. LINE-CFG is no longer supported in M-PHY v5.0. Associated attributes are obsolete. 13. Small amplitude is not set in HS-G5 and above. 155


**Table 41 — M-TX Status Attributes**
| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| TX_FSM_State | 0x41 | To read out the current state of M-TX | Both | Enum | B[3:0] 1 | DISABLED = 0, HIBERN8 = 1, SLEEP = 2, STALL = 3, LS-BURST = 4, HS-BURST = 5, Reserved = 62, LINE-RESET = 7 |

Note: 1. Recommended bit assignment. 2. Value “6” was used for LINE-CFG up to M-PHY v4.1. This functionality is no longer supported in M-PHY v5.0.
156


**Table 42 — M-RX Capability Attributes**
| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| RX_HSMODE_Capability | 0x81 | Specifies support for HS-MODE. | Both | Bool | B[0]1 | TRUE = 1 |
| RX_HSGEAR_Capability | 0x82 | Specifies supported HS-GEARs. | Both | Enum | B[2:0]1 | HS_G1_ONLY = 1, HS_G1_TO_G2 = 2, HS_G1_TO_G3 = 3, HS_G1_TO_G4 = 4, HS_G1_TO_G5 = 5 |
| RX_PWMG0_Capability | 0x83 | Specifies support for PWM-G0. | TYPE-I | Bool | B[0]1 | NO = 07 |
| RX_PWMGEAR_Capability | 0x84 | Specifies supported PWM-GEAR. | TYPE-I | Enum | B[2:0]1 | PWM_G1_ONLY = 1, Reserved: 2 to 77 |
| RX_HS_Unterminated_Capability | 0x85 | Specifies support for disconnection of resistive termination in HS-MODE. | Both | Bool | B[0]1 | NO = 0 |
| RX_LS_Terminated_Capability | 0x86 | Specifies support for enabling resistive termination in LS-MODE. | TYPE-I | Bool | B[0]1 | NO = 0, YES = 1 |
| RX_Min_SLEEP_NoConfig_Time_Capability | 0x87 | Specifies minimum time (in SI) in SLEEP state needed when inline configuration was not performed. | Both | Int | B[3:0]1 | 1 to 15 |
| RX_Min_STALL_NoConfig_Time_Capability | 0x88 | Specifies minimum time (in SI) in STALL state needed when inline configuration was not performed. | Both | Int | B[7:0]1 | 1 to 255 |
| RX_Min_SAVE_Config_Time_Capability2 | 0x89 | Specifies minimum reconfiguration time (in 40 ns steps). This applies only to SLEEP and STALL states. Is set to 250 (10000 ns) if RX_Extended_Min_SAVE_Config_Time_Capabil ity exists. | Both | Int | B[7:0] | 1 to 250 (10000 ns) |
| RX_REF_CLOCK_SHARED_Capability | 0x8A | Specifies support for a shared reference clock. | TYPE-I | Bool | B[0]1 | YES = 1 |
| RX_HS_G1_SYNC_LENGTH_Capability | 0x8B | High Speed GEAR 1 Synchronization pattern length in SI. | Both | Int | B[7:6] | SYNC_range FINE = 0, COARSE = 1 |
|  |  |  |  |  | B[5:0] | SYNC_length3 1 to 15 for FINE, 0 to 12 for COARSE |
| RX_HS_G1_PREPARE_LENGTH_Capability6 | 0x8C | HS-G1 PREPARE length multiplier for M-RX. | Both | Int | B[3:0]1 | 0 to 15 |

157

| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| RX_LS_PREPARE_LENGTH_Capability5 | 0x8D | PWM-BURST or SYS-BURST PREPARE length multiplier for M-RX. | Both | Int | B[3:0]1 | 0 to 10 |
| RX_PWM_Burst_Closure_Length_Capability | 0x8E | Specifies minimum burst closure time (in SI) necessary to guarantee complete data processing inside M-RX | TYPE-I | Int | B[4:0] | 0 to 31 |
| RX_Min_ActivateTime_Capability | 0x8F | Specifies minimum activate time needed in 100 µs steps. | Both | Int | B[3:0] | 1 to 4 |
| RX_PHY_MajorMinor_Release_Capability | 0x90 | Specifies the major and minor numbers of the M-PHY version supported by the M-RX. | Both | Int | B[7:4] | Major version number, 0 to 9 |
|  |  |  |  |  | B[3:0] | Minor version number, 0 to 9 |
| RX_PHY_Editorial_Release_Capability | 0x91 | Specifies the sequence number of the M-PHY version supported by the M-RX. | Both | Int | B[7:0] | 0 to 99 |
| RX_Hibern8Time_Capability | 0x92 | Specifies minimum time (in 100 µs steps) in HIBERN8 state. | Both | Int | B[7:0] | 1 to 128 (100 µs to 12.8 ms) |
| RX_PWM_G6_G7_SYNC_LENGTH_Capability | 0x93 | Synchronization pattern length, in SI, for PWM-G6 and PWM-G7 in LS-MODE7. Existence depends on: RX_PWMGEAR_Capability | TYPE-I | Int | B[7:0] | Reserved |
| RX_HS_G2_SYNC_LENGTH_Capability | 0x94 | High Speed GEAR 2 Synchronization pattern length in SI. Existence depends on: RX_HSGEAR_Capability | Both | Int | B[7:6] | SYNC_range FINE = 0, COARSE = 1 |
|  |  |  |  |  | B[5:0] | SYNC_length3 1 to 15 for FINE, 0 to 15 for COARSE |
| RX_HS_G3_SYNC_LENGTH_Capability | 0x95 | High Speed GEAR 3 Synchronization pattern length in SI. Existence depends on: RX_HSGEAR_Capability | Both | Int | B[7:6] | SYNC_range FINE = 0, COARSE = 1 |
|  |  |  |  |  | B[5:0] | SYNC_length3 1 to 15 for FINE, 0 to 15 for COARSE |
| RX_HS_G2_PREPARE_LENGTH_Capability4 | 0x96 | HS-G2 PREPARE length multiplier for M-RX. Existence depends on: RX_HSGEAR_Capability | Both | Int | B[3:0]1 | 0 to 15 |

158

| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| RX_HS_G3_PREPARE_LENGTH_Capability4 | 0x97 | HS-G3 PREPARE length multiplier for M-RX. Existence depends on: RX_HSGEAR_Capability | Both | Int | B[3:0]1 | 0 to 15 |
| RX_Advanced_Granularity_Capability | 0x98 | Support and degree of fine granularity steps for THIBERN8 and TACTIVATE. | Both | Int | B[2:1] | step size b00 = 4 µs b01 = 8 µs b10 = 16 µs b11 = 32 µs |
|  |  |  |  |  | B[0] | supports fine granularity steps No = 0 (100 µs step) Yes = 1 |
| RX_Advanced_Hibern8Time_Capability | 0x99 | Specifies minimum time in HIBERN8 state when advanced granularity is supported in steps defined by RX_Advanced_Granularity_Capability. Existence depends on: RX_Advanced_Granularity_Capability | Both | Int | B[7:0] | 1 to 128 |
| RX_Advanced_Min_ActivateTime_Capability | 0x9A | Specifies minimum activate time when advanced granularity is supported in steps defined by RX_Advanced_Granularity_Capability. Existence depends on: RX_Advanced_Granularity_Capability | Both | Int | b[3:0] | 1 to 14 |
| RX_HS_G4_SYNC_LENGTH_Capability | 0x9B | High Speed GEAR 4 Synchronization pattern length in SI. Existence depends on: RX_HSGEAR_Capability | Both | Int | B[7:6] | SYNC_range FINE = 0, COARSE = 1 |
|  |  |  |  |  | B[5:0] | SYNC_length3 1 to 15 for FINE, 0 to 15 for COARSE |
| RX_HS_G4_PREPARE_LENGTH_Capability4 | 0x9C | HS-G4 PREPARE length multiplier for M-RX. Existence depends on: RX_HSGEAR_Capability | Both | Int | B[3:0]1 | 0 to 15 |
| RX_HS_Equalizer_Setting_Capability | 0x9D | Support for receiver path channel equalization for HS-MODE. | Both | Int | B[0] | B0 = 0: No equalization B0 = 1: Yes equalization |
| RX_HS_G4_ADAPT_REFRESH_Capability | 0x9E | REFRESH is used for RX adaptation refresh. High Speed GEAR 4 adaptation pattern length of M-RX. | Both | Int | B[7] | ADAPT_range FINE = 0, COARSE = 1 |

159

| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
|  |  | Existence depends on: RX_HS_Equalizer_Setting_Capability |  |  | B[6:0] | ADAPT_length6 0 to 127 for FINE, 0 to 17 for COARSE |
| RX_HS_G4_ADAPT_INITIAL_Capability | 0x9F | INITIAL is used for initial RX adaptation. High Speed GEAR 4 adaptation pattern length of M-RX. Existence depends on: RX_HS_Equalizer_Setting_Capability | Both | Int | B[7] | ADAPT_range FINE = 0, COARSE = 1 |
|  |  |  |  |  | B[6:0] | ADAPT_length6 0 to 127 for FINE, 0 to 17 for COARSE |
| RX_HS_G5_SYNC_LENGTH_Capability | 0x71 | High Speed GEAR 5 Synchronization pattern length in SI. Existence depends on: RX_HSGEAR_Capability | Both | Int | B[7:6] | SYNC_range FINE = 0, COARSE = 1 |
|  |  |  |  |  | B[5:0] | SYNC_length3 1 to 15 for FINE, 0 to 15 for COARSE |
| RX_HS_G5_PREPARE_LENGTH_Capability4 | 0x72 | HS-G5 PREPARE length multiplier for M-RX. Existence depends on: RX_HSGEAR_Capability | Both | Int | B[3:0]1 | 0 to 15 |
| RX_HS_G5_ADAPT_REFRESH_Capability | 0x73 | REFRESH is used for RX adaptation refresh. High Speed GEAR 5 adaptation pattern length of M-RX. Existence depends on: RX_HS_Equalizer_Setting_Capability | Both | Int | B[7] | ADAPT_range FINE = 0, COARSE = 1 |
|  |  |  |  |  | B[6:0] | ADAPT_length6 0 to 127 for FINE, 0 to 17 for COARSE |
| RX_HS_ G5_ADAPT_INITIAL_Capability | 0x74 | INITIAL is used for initial RX adaptation. High Speed GEAR 5 adaptation pattern length of M-RX. Existence depends on: RX_HS_Equalizer_Setting_Capability | Both | Int | B[7] | ADAPT_range FINE = 0, COARSE = 1 |
|  |  |  |  |  | B[6:0] | ADAPT_length6 0 to 127 for FINE, 0 to 17 for COARSE |
| RX_Extended_Min_SAVE_Config_Time_Granulari ty_Capability | 0x75 | Support for RX_Extended_Min_SAVE_Config_Time_Capabil ity. | Both | Int | B[0] | 0: Not Supported 1: Supported |

160

| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| RX_Extended_Min_SAVE_Config_Time_Capabilit | 0x76 | Specifies minimum reconfiguration time (in 1 µs steps). This applies only to SLEEP and STALL states. Existence depends on: RX_Extended_Min_SAVE_Config_Time_Gr anularity_Capability. | Both | Int | B[6:0] | 1 to 10 (10 µS) |

Note: 1. Recommended bit assignment. 2. There is a potential timing mismatch between the setting of this capability, implementation width of RMMI when the prior gear is PWM-G1. As neither timing nor width is defined at the RMMI interface, if such a hazard exists for an M-PHY implementation, then the M-PHY IP has to advertise this in its data sheet. This allows the implementer to ensure the protocol and the selected M-PHY IP are in a good match and allows sufficient time for attributes to be updated. Since the sensitivity is only in PWM-G1, the protocol has to take the current GEAR into account while computing the minimum time between BURSTs after a configuration change. 3. Actual SYNC length is calculated using the formula for TSYNC in Table 8. 4. Actual HS PREPARE length is calculated using the formula for THS_PREPARE in Table 8 with RX_HXGEAR. 5. Actual PWM PREPARE length is calculated using the formula for TPWM_PREPARE in Table 8 with RX_PWMGEAR. 6. Actual ADAPT length is calculated using the formula for TADAPT in Table 8. 7. PWM-G0 and PWM-G2 to PWM-G7 are no longer supported in M-PHY v5.0. Associated attributes are obsolete. 161


**Table 43 — M-RX Configuration Attributes**
| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| RX_MODE | 0xA1 | Operating mode. Req’d Value: LS_MODE and HS_MODE Reset Value: Depends on ResetMode (see Section 7.3.7.1) | Both | Enum |  | B[1:0]1 LS_MODE = 1, HS_MODE = 2 |
| RX_HSRATE_Series | 0XA2 | HS mode RATE series value. Req’d Values: A and B Reset Value: A | Both | Enum | B[1:0]1 A = 1, | B = 2 |
| RX_HSGEAR | 0xA3 | Current HS-GEAR. Value depends on: RX_HSGEAR_Capability Req’d Value: HS_G1 Reset Value: HS_G1 | Both | Enum | B[2:0]1 | HS_G1 = 1, HS_G2 = 2, HS_G3 = 3, HS_G4 = 4, HS_G5 = 5 |
| RX_PWMGEAR | 0xA4 | Current PWM-GEAR. Req’d Value: PWM_G1 Reset Value: PWM_G1 | TYPE-I | Enum | B[2:0]1 | Reserved: 0, PWM_G1 = 1, Reserved: 2 to 74 |
| RX_LS_Terminated_Enable | 0xA5 | Enable resistive termination of M-RX in LS-MODE. Existence depends on: RX_LS_Terminated_Capability Req’d Value: OFF Reset Value: OFF | TYPE-I | Bool | B[0]1 | OFF = 0, ON = 1 |
| RX_HS_Unterminated_Enable | 0xA6 | Enable disconnection of resistive termination of M-RX in HS-MODE. Existence depends on: RX_HS_Unterminated_Capability Req’d Value: OFF Reset Value: OFF | Both | Bool | B[0]1 | OFF = 0 |

162

| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| RX_Enter_HIBERN8 | 0xA7 | M-RX entry to HIBERN8 state control. Req’d Values: YES, NO Reset Value: YES for Local RESET, NO for LINE-RESET | TYPE-I TYPE-II2 | Bool | B[0]1 | NO = 0: Protocol Layer shall not set the value of this attribute to “NO”. When the M-RX is in HIBERN8 state, upon squelch detection the M-RX exits HIBERN8 state (to SLEEP or STALL state) and resets this attribute value to NO. YES = 1: Can be set by the Protocol. The M-RX enters from SLEEP or STALL state to HIBERN8 state, if it is not already inHIBERN8 state. |
| RX_BYPASS_8B10B_Enable | 0xA8 | Bypass 8b10b Decoding at the M-RX. Req’d Value: FALSE Reset Value: FALSE | Both | Bool | B[0]1 | FALSE = 0, TRUE = 1 |
| RX_Termination_Force_Enable | 0xA9 | Force connection of differential termination resistance, RDIF_RX, to enabled state, for RX S-Parameter test purposes. Req’d Value: NO Reset Value: NO | Both | Bool | B[0]1 | NO = 0, YES = 1 |
| RX_ADAPT_Control3 | 0xAA | M-RX ADAPT sub-state control and ADAPT_type. Req’d Values: ADAPT Control: ADAPT, SYNC ADAPT Type: REFRESH, INITIAL Reset Value: INITIAL, SYNC | Both | Int | B[1] | ADAPT_type INITIAL = 0, REFRESH = 1 |
|  |  |  |  |  | B[0] | ADAPT_control ADAPT = 0, SYNC = 1 |
| RX_RECEIVER_POLARITY | 0xAB | M-RX receiver polarity. Req’d Values: NORMAL, INVERTED Reset Value: NORMAL for local RESET. LINE-RESET shall not reset the value of this attribute. | Both | Enum | B[0] | NORMAL = 0, INVERTED = 1 |

Note: 1. Recommended bit assignment. 2. TYPE-II with embedded HIBERN8 exit control. See Section 4.7.1.3. 3. The local module sets to SYNC after completion of the ADAPT sub-state. 4. PWM-G0 and PWM-G2 to PWM-G7 are no longer supported in M-PHY v5.0. Associated attributes are obsolete. 163


**Table 44 — M-RX Status Attributes**
| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| RX_FSM_State | 0xC1 | To read out the current state of M-RX | Both | Enum | B[3:0] 1 | DISABLED = 0, HIBERN8 = 1, SLEEP = 2, STALL = 3, LS-BURST = 4, HS-BURST = 5, Reserved = 62, LINE-RESET = 7 |

Note: 1. Recommended bit assignment. 2. Value “6” was used for LINE-CFG up to M-PHY v4.1. This functionality is no longer supported in M-PHY v5.0.
164


**Table 45 — EYEMON Capability Attributes**
| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| RX_EYEMON_Capability | 0xF1 | Specifies support for eye monitor function. | Both | Int | B[0] | FALSE=0, TRUE=1 |
| RX_EYEMON_Timing_MAX_Steps_Capability1 | 0xF2 | Timing step maximum from center sampling point. Monotonicity and same step size toward both positive and negative side. Existence depends on: RX_EYEMON_Capability | Both | Int |  | B[5:0] 3 to 63 |
| RX_EYEMON_Timing_MAX_Offset_Capability2 | 0xF3 | Timing MAX offset. Minimum ±0.15 UI, value 15 toMaximum ±0.50 UI, value 50. Existence depends on: RX_EYEMON_Capability | Both | Int | B[5:0] | 0 (No support) or 15 to 50 (0.15 UI to 0.50 UI) |
| RX_EYEMON_Voltage_MAX_Steps_Capability3 | 0xF4 | Voltage step maximum from center sampling point. Monotonicity and same step size toward both positive and negative side. Existence depends on: RX_EYEMON_Capability | Both | Int |  | B[5:0] 6 to 63 |
| RX_EYEMON_Voltage_MAX_Offset_Capability4 | 0xF5 | Voltage MAX offset. Minimum ±30 mV, value 3 toMaximum ±310 mV, value 31. Existence depends on: RX_EYEMON_Capability | Both | Int | B[4:0] | 0 (No support) or 3 to 31 (30 mV to 310 mV) |

Note: 1. Corresponding to NMAX_TIMING_STEPS in Table 21. 2. Corresponding to TMAX_OFFSET in Table 21. 3. Corresponding to NMAX_VOLTAGE_STEPS in Table 21. 4. Corresponding to VMAX_OFFSET in Table 21. 165


**Table 46 — EYEMON Configuration Attributes**
| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| RX_EYEMON_Enable | 0xF6 | Eye Monitor Test control register. Existence depends on: RX_EYEMON_Capability Req’d Value: DISABLE, ENABLE Reset Value: DISABLE | Both | Bool | B[0] | DISABLE=0, ENABLE=1 |
| RX_EYEMON_Timing_Steps | 0xF7 | Timing offset step setting. Existence depends on: RX_EYEMON_Capability Value depends on: RX_EYEMON_Timing_MAX_Steps_Capability RX_EYEMON_Timing_MAX_Offset_Capability Req’d Value: 0 to RX_EYEMON_Timing_MAX_Steps_Capability Reset Value: Right Direction, 0 | Both | Int | B[6] | Right Direction=0, Left Direction=1 |
|  |  |  |  |  |  | B[5:0] 0 to 63 |
| RX_EYEMON_Voltage_Steps | 0xF8 | Voltage offset step setting. Existence depends on: RX_EYEMON_Capability Value depends on: RX_EYEMON_Voltage_MAX_Steps_Capability RX_EYEMON_Voltage_MAX_Offset_Capability Req’d Value: 0 to RX_EYEMON_Voltage_MAX_Steps_Capability Reset Value: Plus Direction, 0 | Both | Int | B[6] | Plus Direction=0, Minus Direction=1 |
|  |  |  |  |  |  | B[5:0] 0 to 63 |
| RX_EYEMON_Target_Test_Count | 0xF9 | Target test count: Value = 3*log2 [Actual Eye Monitor Test Bit Count] | Both | Int |  | B[6:0] 0 to 127 |

166


**Table 47 — EYEMON Status Attributes**
| Attribute Name | AttributeID | Description | FSM | Type | Bits | Range |
|---|---|---|---|---|---|---|
| RX_EYEMON_Tested_Count1 | 0xFA | To read out the tested bit count of Eye Monitor test. Value=3*log2 [Actual Eye Monitor Test Bit Count] Maximum 127 = 2^42.333… = 5.54*1e12 bit Stopped by RX_EYEMON_Start=0 (STOP), or by reaching or exceeding the RX_EYEMON_Target_Test_Count. | Both | Int |  | B[6:0] 0 to 127 |
| RX_EYEMON_Error_Count1 | 0xFB | To read out the current error bit count during Eye Monitor test. | Both | Int |  | B[5:0] 0 to 63 |
| RX_EYEMON_Start2 | 0xFC | Eye Monitor Test start/activation flag. | Both | Bool | B[0] | STOP=0, ACTIVE=1 |

Note: 1. Cleared at the start of a new EYEMON measurement, or LINE-RESET of main FSM, or system reset (see Section 4.11.2). If the value is saturated during measurement, then it is stopped at the maximum value. 2. Cleared by receiver upon error count saturation, or when testing count reaches target value, or when RX_EYEMON_Enable is disabled (see Section 4.11.2). 167
This page intentionally left blank.
