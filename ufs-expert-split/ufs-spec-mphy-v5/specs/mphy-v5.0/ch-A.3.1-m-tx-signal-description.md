---
spec: M-PHY
spec_version: "v5.0"
section: "A.3.1"
title: "A.3.1 M-TX Signal Description"
parent_sections: ["Annex A Signaling Interface Description (normative)", "A.3 The M-TX Signaling Interface"]
pdf_pages: "198-205"
printed_pages: "178-185"
has_tables: true
figures: ["57"]
---

# A.3.1 M-TX Signal Description

In Table 52 through Table 54, entries in the “Direction” column specifies the direction of each signal from the perspective of the M-TX. An input signal (abbreviated as “I”) is driven by the Protocol Layer. An output signal (abbreviated as “O”) is driven by the M-TX. The “Detection Type” column indicates the relevant condition for a given signal. A Detection Type of “Level” means the relevant information is either a high or low level on the signal. A Detection Type of “Transition” means a change from high-to-low or low-to-high causes the described action. A Detection Type of “Clock” indicates the signal is used to synchronize other signals on the interface. A Detection Type of “Asynch” means the signal changes state asynchronously to the relevant clock signal.


**Table 52 — M-TX-CTRL Interface Signals**
| Signal Name |  | Direction Detection Type Width |  | Signal Description |
|---|---|---|---|---|
| TX_CfgClk | I | Clock | 1 | Identical behavior as RX_CfgClk |
| TX_Reset | I | Asynch | 1 | Identical behavior as RX_Reset |
| TX_ResetMode | I | Level | 1 | Identical behavior as RX_ResetMode |
| TX_AttrID | I | Level | 8 | Identical behavior as RX_AttrID |
| TX_AttrRdVal | O | Level | 8 | Identical behavior as RX_AttrRdVal |
| TX_AttrRdCnf | O | Level | 1 | Identical behavior as RX_AttrRdCnf. TX_AttrRdCnf is an optional signal. |
| TX_AttrWrVal | I | Level | 8 | Identical behavior as RX_AttrWrVal |
| TX_AttrWRn | I | Level | 1 | Identical behavior as RX_AttrWRn |
| TX_CfgEnbl | I | Level | 1 | Identical behavior as RX_CfgEnbl |
| TX_CfgUpdt | I | Transition | 1 | Identical behavior as RX_CfgUpdt. Protocol shall not issue TX_CfgUpdt between the protocol setting TX_Burst to "1" and the M-TX setting TX_SaveState_Status_N to "1”. |
| TX_CfgRdyN | O | Level | 1 | Identical behavior as RX_CfgRdyN |
| TX_LineReset | I | Transition | 1 | TX_LineReset triggers the M-TX to issue a LINE-RESET condition. When TX_Controlled_ActTimer is set to “0”, or TX_Controlled_ActTimer is not implemented, the Protocol Layer shall set TX_Burst to “0” and wait for TACTIVATE after the M-TX sets TX_SaveState_Status_N to “0” before it sets TX_LineReset to “1” for one TX_CfgClk cycle. After the Protocol Layer sets TX_LineReset to “1” for one TX_CfgClk cycle, the M-TX shall immediately drive the LINE-RESET condition (see Section 4.7.4.1). When TX_Controlled_ActTimer is set to “1”, after the Protocol Layer sets TX_LineReset to “1” for one TX_CfgClk cycle, the M-TX shall immediately drive DIF-N for TACTIVATE, irrespective of its current state, before it drives the LINE-RESET condition. |

179

| Signal Name |  | Direction Detection Type Width |  | Signal Description |
|---|---|---|---|---|
| TX_Controlled_ActTimer | I | Level | 1 | TX_Controlled_ActTimer informs the M-TX which Layer controls the TACTIVATE time. TX_Controlled_ActTimer is an optional signal. The Protocol Layer shall set TX_Controlled_ActTimer to “1” to inform the M-TX to drive DIF-N for at least TACTIVATE, irrespective of the current M-TX state, before driving DIF-P for TLINE-RESET after TX_LineReset is asserted. The M-TX shall also control the TACTIVATE time upon HIBERN8 exit. When TX_Controlled_ActTimer is set to “0”, the Protocol Layer shall wait TACTIVATE after M-TX sets TX_SaveState_Status_N to “0” before asserting TX_LineReset. If TX_Controlled_ActTimer is set to “0”, when TX_LineReset is asserted, the M-TX shall immediately drive the LINE-RESET condition. The Protocol Layer shall also control the TACTIVATE time upon HIBERN8 exit. |
| TX_DIFNDrive | I | Level | 1 | Required only if TX_Controlled_ActTimer is 0 and M-TX supports RSE_PO_TX. When set to 1, supports the protocol control of M-TX output resistance to RSE_TX. If TX_Controlled_ActTimer is 0, the protocol shall set this signal to 1 for at least T_ACTIVATE before issuing a pulse on TX_LineReset or on exiting HIBERN8. |

180


**Table 53 — M-TX-DATA Interface Signals**
| Signal Name | Direction | Detection Type | Width | Signal Description |
|---|---|---|---|---|
| TX_SaveState_Status_N | O | Level | 1 | TX_SaveState_Status_N indicates the M-TX is entering or exiting a SAVE state. The Protocol Layer can use this signal to understand when the M-TX is not transmitting PREPARE, SYNC, HOB, PAYLOAD, TOB, or BURST Extension. The M-TX sets TX_SaveState_Status_N to “0” when it enters into a SAVE state. The M-TX sets TX_SaveState_Status_N to “1” when it exits a SAVE state. A Type-I implementation shall include this signal. Though not required, a Type-II implementation should include this signal. There may be a delay between the LINE state change and the indication of SAVE state entry. |
| TX_BitClk | I | Clock | 1 | Bit Clock TX_BitClk is used to transmit data bits over the LINEs. TX_BitClk may not be accessible in the M-TX-DATA interface for M-PHY implementations that comprise an integrated clock multiplier. TX_BitClk shall have no specific phase relationship requirement to any signal in the M-TX-DATA interface. |
| TX_SymbolClk | I | Clock | 1 | Symbol Clock All M-TX-DATA interface signals are synchronous with this signal. The Protocol Layer may disable TX_SymbolClk generation when the M-TX is not in PWM-BURST, SYS-BURST, or HS-BURST states. For this purpose, the Protocol Layer shall read the M-TX FSM state attribute. In HS-MODE and SYS-MODE, TX_SymbolClk shall have a period of 10 UI for a 10-bit TX_Symbol bus, 20 UI for a 20-bit TX_Symbol bus, 40 UI for a 40-bit TX_Symbol bus, or 80 UI for an 80-bit TX_Symbol bus. In PWM-MODE, TX_SymbolClk shall have a period of 10 TPWM_TX for a 10-bit TX_Symbol bus, 20 TPWM_TX for a 20-bit RX_Symbol bus, 40 TPWM_TX for a 40-bit TX_Symbol bus, or 80 TPWM_TX for an 80-bit TX_Symbol bus. The behavior of TX_SymbolClk must be glitch-free even when this signal is being enabled or disabled. TX_SymbolClk shall not have a “1” or “0” pulse with a duration less than one-quarter of the nominal TX_SymbolClk period. |
| TX_PhyDIRDY | O | Level | 1 | PHY Data Input Ready TX_PhyDIRDY indicates the M-TX is ready to accept new data on the TX_Symbol bus. The M-TX shall set TX_PhyDIRDY to “1” when the M-TX is ready to consume data. The M-TX shall set TX_PhyDIRDY to “0” when the M-TX is busy. The Protocol Layer should not update TX_Symbol while TX_PhyDIRDY is “0” and TX_Burst is “1”. |

181

| Signal Name | Direction | Detection Type | Width | Signal Description |
|---|---|---|---|---|
| TX_Symbol | I | Level | 10, 20, 40 or 80 | TX_Symbol is used for BURST data transfer to the M-TX. The contents of this bus depend on the interface width (10, 20, 40 or 80 bits, corresponding to 1, 2, 4 or 8 parallel symbols, respectively), and also on whether the 8b10b encoding function in the M-TX is bypassed. When the M-TX 8b10b encoding function is bypassed, TX_Symbol carries the raw data to send on the LINEs, parallelized according to the implemented width. The LSb of TX_Symbol shall correspond to the earliest transmitted bit. When the M-TX 8b10b encoding function is enabled, only the 8, 16, 32 or 64 LSbs of TX_Symbol are used to carry the unencoded DATA or control symbol. The M-TX shall ignore the unused MSbs of TX_Symbol. The Protocol Layer should set the unused MSbs to “0”. Control symbols shall be encoded as listed in Table 48. TX_Symbol is accepted by the M-TX on every TX_SymbolClk cycle in which TX_ProtDORDY, TX_PhyDIRDY and TX_Burst are “1”. |
| TX_ProtDORDY | I | Level | 1, 2, 4 or 8 | Protocol Data Output Ready TX_ProtDORDY indicates data is available in the corresponding TX_Symbol bus range. The width of TX_ProtDORDY is one, two, four or eight bits depending on the TX_Symbol bus width of 10, 20, 40, or 80 bits, respectively. Each bit in TX_ProtDORDY corresponds to a range of bits in the TX_Symbol bus. TX_ProtDORDY Bits TX_Symbol bits (8b10b enabled) 0 bits[9:0] (bits[7:0]) 1 bits[19:10] (bits[15:8]) 2 bits[29:20] (bits[23:16]) 3 bits[39:30] (bits[31:24]) 4 bits[49:40] (bits[39:32]) 5 bits[59:50] (bits[47:40]) 6 bits[69:60] (bits[55:48]) 7 bits[79:70] (bits[63:56]) When a TX_Symbol bus range contains new data, the Protocol Layer shall set the corresponding bit of TX_ProtDORDY to “1” for each TX_SymbolClk cycle. When a TX_Symbol bus range does not contain new data, the Protocol Layer shall set the corresponding bit of TX_ProtDORDY to “0” for each TX_SymbolClk cycle. When the M-TX 8b10b encoding function is bypassed, the Protocol Layer shall set the applicable bits of TX_ProtDORDY to “1” for each TX_SymbolClk cycle during a BURST. |

182

| Signal Name | Direction | Detection Type | Width | Signal Description |
|---|---|---|---|---|
| TX_DataNCtrl | I | Level | 1, 2, 4 or 8 | TX_DataNCtrl indicates the type of symbol on the indicated range of TX_Symbol. The width of the TX_DataNCtrl is one, two, four or eight bits depending on the TX_Symbol bus width of 10, 20, 40 or 80 bits, respectively. The bits of TX_DataNCtrl are mapped the same as the bits of TX_ProtDORDY. The Protocol Layer shall set the corresponding bit of TX_DataNCtrl to “0” when the related TX_Symbol bus range carries a data symbol. The Protocol Layer shall set the corresponding bit of TX_DataNCtrl to “1” when the related TX_Symbol bus range carries a control symbol. The Protocol Layer should set all bits of TX_DataNCtrl to “0” when 8b10b encoding is bypassed. The M-TX shall ignore all bits of TX_DataNCtrl when 10b8b decoding is bypassed. |
| TX_Burst | I | Transition | 1 | TX_Burst initiates a BURST. The Protocol Layer shall set TX_Burst to “1” to initiate a BURST, and hold the value for the duration of the BURST. Once TX_Burst is set to “1”, the M-TX shall send the PREPARE sequence (and SYNC sequence in the case of a HS-BURST), followed by data or FILLER symbols. If any bit of TX_ProtDORDY is set to “1”, the M-TX shall send the data present on the corresponding TX_Symbol bus range. If any bit of TX_ProtDORDY is set to “0”, the M-TX shall send one FILLER for each TX_ProtDORDY bit set to 0. Once TX_Burst is set to “0”, the M-TX shall send the TAIL-OF-BURST sequence (see Section 4.7.2.4). TX_Burst shall not be asserted while TX_ADAPT_ACTIVE or TX_ADAPT_REQ are asserted. |
| TX_ADAPT_ACTIVE | O | Level | 1 | TX_ADAPT_ACTIVE = 1 indicates to the Protocol that M-TX is in ADAPT sub-state. The signal is asserted after PREPARE. The signal is de-asserted with the end of the ADAPT sequence. |
| TX_ADAPT_REQ | I | Level | 1 | The Protocol Layer shall set TX_ADAPT_REQ to “1” to initiate an ADAPT sequence. Once set to “1”, the M-TX shall send the PREPARE sequence followed by the ADAPT sequence. The Protocol shall de-assert TX_ADAPT_REQ with TX_ADAPT_ACTIVE = 1 earliest, but latest with the end of the ADAPT sequence when the M-TX returns to STALL. The Protocol Layer shall ensure RX_ADAPT_Control set to ADAPT prior to assertion of this signal. |

183


**Table 54 — M-TX Test Extensions**
| Signal Name | Direction | Detection Type | Width | Signal Description |
|---|---|---|---|---|
| TST_RTObserve | O | Asynch | 8 | Identical behavior as in M-RX interface |
| TST_RTControl | I | Asynch | 8 | Identical behavior as in M-RX interface |

A.4

### A.4 Interface Usage Examples

To aid in the design of a conformant implementation, the following use-cases are provided depicting the required interface behavior. A.4.1

#### A.4.1 Attribute Read from Effective Configuration

Figure 57 illustrates an example of an attribute read from the M-RX. The example shows the M-RX effective
RX_Reset

|  |  |
|---|---|
|  |  |
|  |  |
| Valid Don’t Care | Don’t Care Valid Don’t Care |
|  | EFFECTIVE CONFIG VALUE |
| Previous Value | EFFECTIVE CONFIG VALUE |
|  |  |
|  |  |
|  |  |
| Don’t Care | Don’t Care Don’t Care |

RX_CfgClk
RX_CfgEnbl
RX_AttrID

![Figure 57 — Interface Behavior for Attribute Read Operations](images/fig-57.png)

**Figure 57 — Interface Behavior for Attribute Read Operations**

At T1, on the rising edge of RX_CfgClk, the Protocol Layer sets RX_CfgEnbl to “1”, sets RX_AttrWRn to “0”, and sets the value of RX_AttrID to the attribute identifier. At T2, on the rising edge of RX_CfgClk, the M-RX captures the command. In response, the M-RX updates RX_AttrRdVal with the effective configuration bank attribute value and, if implemented, asserts Rx_AttrRdCnf for one RX_CfgClk cycle. Also at T2, the Protocol Layer sets RX_CfgEnbl to “0” on the rising edge of RX_CfgClk. At T3, the Protocol Layer can capture RX_AttrRdVal. The M-RX holds the value on RX_AttrRdVal until a subsequent read operation, or local RESET. At T4, on the rising edge of RX_CfgClk, the Protocol Layer initiates a second read operation. In this instance, the M-RX has set RX_CfgRdyN set to “1” indicating it cannot process a write operation. Note that the read operation is unaffected by the RX_CfgRdyN signal.
