---
spec: M-PHY
spec_version: "v5.0"
section: "A.2.1"
title: "A.2.1 M-RX Signal Description"
parent_sections: ["Annex A Signaling Interface Description (normative)", "A.2 The M-RX Signaling Interface"]
pdf_pages: "190-198"
printed_pages: "170-178"
has_tables: true
figures: ["56"]
---

# A.2.1 M-RX Signal Description

In Table 49 through Table 51, entries in the “Direction” column specifies the direction of each signal from the perspective of the M-RX. An input signal (abbreviated as “I”) is driven by the Protocol Layer. An output signal (abbreviated as “O”) is driven by the M-RX. The “Detection Type” column indicates the relevant condition for a given signal. A Detection Type of “Level” means the relevant information is either a high or low level on the signal. A Detection Type of “Transition” means a change from high-to-low or low-to-high causes the described action. A Detection Type of “Clock” indicates the signal is used to synchronize other signals on the interface. A Detection Type of “Asynch” means the signal changes state asynchronously to the relevant clock signal.


**Table 49 — M-RX-CTRL Interface Signals**
| Signal Name | Direction | Detection Type | Width | Signal Description |
|---|---|---|---|---|
| RX_CfgClk | I | Clock | 1 | Control Interface Clock. All M-RX-CTRL interface signals, with the exception of RX_Reset and RX_Hibern8Exit_Type-I, are synchronous with this signal. The exact frequency of RX_CfgClk is implementation specific. Choice of frequency should consider squelch detection, adequate measurement of TLINE-RESET and minimizing interface access latencies. RX_CfgClk may change frequency depending on state, but is expected to be available in all M-RX states except DISABLED and UNPOWERED. |
| RX_Reset | I | Asynch | 1 | RX_Reset is the active-high asynchronous reset for all logic inside the M-RX. RX_Reset implements the local RESET function as defined in Section 4.7. The Protocol Layer, or other source, shall set RX_Reset to “1” for at least 100 ns. |
| RX_ResetMode | I | Level | 1 | RX_ResetMode selects default operating mode value. 0: LS_MODE<br>1: HS_MODE This signal controls RX_MODE attribute reset value (includes LINE-RESET) RX_ResetMode implements the local RESET parameter ResetMode as defined in Section 4.7. RX_ResetMode shall be changed only when M-RX is in DISABLED state. RX_ResetMode shall have the same value as TX_ResetMode. |
| RX_LineReset | O | Transition | 1 | RX_LineReset indicates the status of the LINE-RESET action in the M-RX. M-RX shall set RX_LineReset to “1” when LINE-RESET is detected. M-RX shall set RX_LineReset to “0” once it has transitioned to the LINE-RESET exit state (see Section 4.7.4.1). |
| RX_AttrID | I | Level | 8 | RX_AttrID carries the AttributeID of M-RX Configuration attributes for read or write operations, or M-RX Capability attribute for read operation. |
| RX_AttrRdVal | O | Level | 8 | RX_AttrRdVal carries the attribute value read from an M-RX-MIB attribute specified by RX_AttrID. The M-RX-MIB attribute value should be held on this bus until a subsequent read command is issued by the protocol. When RX_AttrRdCnf is not implemented, the M-RX shall provide the specified attribute value within one- half of the RX_CfgClk period. |

171

| Signal Name | Direction | Detection Type | Width | Signal Description |
|---|---|---|---|---|
| RX_AttrRdCnf | O | Level | 1 | RX_AttrRdCnf confirms that RX_AttrRdVal carries a new value. M-RX shall set RX_AttrRdCnf to "1" for a single RX_CfgClk cycle to inform the Protocol Layer that RX_AttrRdVal carries a recently requested attribute read value. RX_AttrRdCnf is an optional signal. |
| RX_AttrWrVal | I | Level | 8 | RX_AttrWrVal carries the attribute value to write to an M-RX-MIB attribute specified by RX_AttrID. |
| RX_AttrWRn | I | Level | 1 | RX_AttrWRn specifies the operation, read or write, to perform on an M-RX-MIB attribute. The Protocol Layer shall set RX_AttrWRn to “0” to indicate a read operation. The Protocol Layer shall set RX_AttrWRn to “1” to indicate a write operation. |
| RX_CfgEnbl | I | Level | 1 | Config Enable The Protocol Layer shall set RX_CfgEnbl to “1” for a single RX_CfgClk cycle to perform an attribute read, or write, operation. The Protocol Layer shall set RX_CfgEnbl, RX_AttrID, RX_AttrWRn and RX_AttrWrVal in the same RX_CfgClk cycle. |
| RX_CfgUpdt | I | Transition | 1 | RX_CfgUpdt transfers the contents of the INLINE-CR registry to the effective configuration bank during a SAVE state. RX_CfgUpdt indicates the completion of the required configuration settings to the MODULE for effectuating configuration change requests atomically. The Protocol Layer shall set RX_CfgUpdt to “1” for a single RX_CfgClk cycle to trigger the upload of the entire M-RX shadow memory contents to the effective configuration bank. The Protocol Layer shall move the MODULE into a SAVE state, if not already in a SAVE state, before the new settings become effective. |

172

| Signal Name | Direction | Detection Type | Width | Signal Description |
|---|---|---|---|---|
| RX_CfgRdyN | O | Level | 1 | RX_CfgRdyN indicates the M-RX cannot process a register write command to its effective configuration bank. The M-RX shall set this signal to “1” in the same RX_CfgClk cycle that triggers its internal FSM exit from SLEEP, STALL, or HIBERN8 state to any other state. The M-RX may also set this signal to “1” while it is processing a Protocol-issued change to its effective configuration bank. The M-RX shall set this signal to “0” when its internal FSM is in SLEEP, STALL, or HIBERN8 state and the MODULE is ready to accept a register write command to any register of its effective configuration bank. For a RX_Reset (local RESET command), the M-RX shall set RX_CfgRdyN to “1” asynchronously. If the Protocol Layer issues write commands to the M-RX effective configuration bank (including RX_CfgUpdt) while RX_CfgRdyN is set to “0”, the M-RX shall process those commands immediately. If the Protocol Layer issues write commands to the M-RX effective configuration bank while RX_CfgRdyN is set to “1”, the specific M-RX behavior is dependent on the command itself addressing an OFFLINE-SET or INLINE-SET attribute. The M-RX shall execute a write command to an OFFLINE-SET Attribute in the effective configuration bank. The M-RX shall redirect a write command to an INLINE-SET attribute in the effective configuration bank to the associated shadow register. The M-RX shall not ignore a write command or Rx_CfgUpdt request from the Protocol Layer except inUNPOWERED and DISABLED states, or when local RESET is asserted. The M-RX shall respond to read commands from the Protocol Layer regardless of the value of RX_CfgRdyN. The M-RX shall process register write commands to its shadow memory bank regardless of the value of RX_CfgRdyN. |
| RX_Hibern8Exit_Type-I | O | Transition, Asynch | 1 | RX_Hibern8Exit_Type-I indicates the M-RX is exiting HIBERN8. The M-RX sets RX_Hibern8Exit_Type-I to “1” when it detects a HIBERN8 exit condition on the LINE (see Section 4.7.1.3 and Figure 11). The M-RX sets RX_Hibern8Exit_Type-I to “0” when the M-RX is in either HIBERN8 or DISABLED state. A Type-I implementation shall include this signal. |

173


**Table 50 — M-RX-DATA Interface Signals**
| Signal Name | Direction | Detection Type | Width | Signal Description |
|---|---|---|---|---|
| RX_RefClk | I | Clock | 1 | Reference Clock. RX_RefClk may not be accessible in the M-RX-DATA interface for an M-PHY implementation that comprises an integrated clock multiplier. RX_RefClk shall have no specific phase relationship requirement to any signal in the M-RX-DATA interface. |
| RX_SymbolClk | O | Clock | 1 | Symbol Clock. All M-RX-DATA interface signals are synchronous with this signal. The M-RX may disable RX_SymbolClk generation when the M-RX is not in PWM-BURST, SYS-BURST, or HS-BURST states. The M-RX shall provide the minimum number of cycles to transfer all M-RX data to the Protocol Layer. At the end of BURST, the M-RX shall provide a minimum of two additional clock cycles beyond the de-assertion of RX_Burst. In HS-MODE and SYS-MODE, RX_SymbolClk shall have a period of 10 UI for a 10-bit RX_Symbol bus, 20 UI for a 20-bit RX_Symbol bus, 40 UI for a 40-bit RX_Symbol bus, or 80 UI for an 80-bit RX_Symbol bus. In PWM-MODE, RX_SymbolClk shall have a period of 10 TPWM-RX for a 10-bit RX_Symbol bus, 20 TPWM-RX for a 20-bit RX_Symbol bus, 40 TPWM-RX for a 40-bit RX_Symbol bus or 80 TPWM-RX for an 80- bit RX_Symbol bus. The behavior of RX_SymbolClk must be glitch-free even when this signal is being enabled or disabled. The M-RX shall not provide a RX_SymbolClk “1” or “0” pulse with a duration less than one-quarter of the nominal RX_SymbolClk period. |
| RX_Symbol | O | Level | 10, 20, 40 or 80 | RX_Symbol is used for BURST data transfer to the Protocol Layer. The contents of this bus depend on the interface width (10, 20, 40 or 80 bits, corresponding to 1, 2, 4 or 8 parallel symbols, respectively), and also on whether or not the 10b8b decoding function is bypassed. When the 10b8b decoding function is disabled, RX_Symbol carries the raw data as received on the LINEs, parallelized according to the implemented width. The LSb of RX_Symbol shall correspond to the earliest received bit. When the 10b8b decoding function is enabled, only the 8, 16, 32 or 64 LSbs of RX_Symbol are used to carry the decoded DATA or control symbol. The M-RX shall set the remaining MSbs to “0”. Control symbols shall be decoded as listed in Table 48. |

174

| Signal Name | Direction | Detection Type | Width | Signal Description |
|---|---|---|---|---|
| RX_PhyDORDY | O | Level | 1, 2, 4 or 8 | PHY Data Output Ready. RX_PhyDORDY indicates data is available in the corresponding RX_Symbol bus range. The width of RX_PhyDORDY is one, two, four or eight bits depending on the RX_Symbol bus width of 10, 20, 40 or 80 bits, respectively. Each bit in RX_PhyDORDY corresponds to a 10b8b symbol in RX_Symbol bus. RX_PhyDORDY bit RX_Symbol bits (10b8b enabled) 0 bits[9:0] (bits[7:0]) 1 bits[19:10] (bits[15:8]) 2 bits[29:20] (bits[23:16]) 3 bits[39:30] (bits[31:24]) 4 bits[49:40] (bits[39:32]) 5 bits[59:50] (bits[47:40]) 6 bits[69:60] (bits[55:48]) 7 bits[79:70] (bits[63:56]) The M-RX shall set each bit of RX_PhyDORDY to “1” for every RX_SymbolClk cycle that the corresponding RX_Symbol bus range contains new data. The M-RX shall set each bit of RX_PhyDORDY bit to “0” for every RX_SymbolClk cycle that the corresponding RX_Symbol bus range does not contain new data. The Protocol Layer shall always be ready to consume the data from the M-RX. During ADAPT, the RX_Phy_DORDY signal shall be set to zero. |
| RX_DataNCtrl | O | Level | 1, 2, 4 or 8 | RX_DataNCtrl indicates the type of symbol on the indicated range of RX_Symbol. The width of RX_DataNCtrl is one, two, four or eight bits depending on the RX_Symbol bus width of 10, 20, 40 or 80 bits, respectively. RX_DataNCtrl are mapped the same as RX_PhyDORDY. The M-RX shall set the corresponding bit of RX_DataNCtrl to “0” when the related RX_Symbol bus range carries a data symbol. The M-RX shall set the corresponding bit of RX_DataNCtrl to “1” when the related RX_Symbol bus range carries a control symbol or a reserved symbol. The M-RX shall set all bits of RX_DataNCtrl to “0” when 10b8b decoding is bypassed. |

175

| Signal Name | Direction | Detection Type | Width | Signal Description |
|---|---|---|---|---|
| RX_SymbolErr | O | Level | 1, 2, 4 or 8 | The width of RX_SymbolErr is one, two, four or eight bits depending on the RX_Symbol bus width of 10, 20, 40 or 80 bits, respectively. The M-RX shall set each bit of RX_SymbolErr to “1” for one RX_SymbolClk cycle when any of the following conditions on the corresponding RX_Symbol bus range are “TRUE”:<br>• The 3b4b sub-block is in error while decoding the related 8b10b symbol received over the LINE<br>• The 5b6b sub-block is in error while decoding the related 8b10b symbol received over the LINE<br>• The Running Disparity algorithm computes an RD error for the related 8b10b symbol received over the LINE<br>• The related 8b10b symbol received over the LINE is a reserved symbol The M-RX shall set all bits of RX_SymbolErr to “0” for all other conditions. RX_Symbol shall carry, in the corresponding bus range, the remapped PAYLOAD byte. The M-RX shall set all bits of RX_SymbolErr to “0” when 10b8b decoding is bypassed. |
| RX_Burst | O | Transition | 1 | RX_Burst provides a framing window to the Protocol Layer for received BURSTs. The M-RX shall set RX_Burst to “1” when it detects the start of a PREPARE period. The M-RX shall set RX_Burst to “0” when it detects any of the BURST exit conditions and all 8b10b PAYLOAD data has been sent to the Protocol Layer via RX_Symbol (see Section 4.7.2.5). The M-RX shall set RX_Burst to “0” when it detects the ADAPT sub-state exit condition (see Section 4.7.2.3). |

176


**Table 51 — M-RX Test Extensions**
| Signal Name | Direction | Detection Type | Width | Signal Description |
|---|---|---|---|---|
| TST_RTObserve | O | Asynch | 8 | TST_RTObserve makes internal M-RX real-time signals observable, e.g. through DMA, by the Protocol Layer, or external test equipment. These signals are asynchronous to any clock on the M-RX-DATA or M-RX-CTRL interfaces. Signals are selected by programming implementation-specific M-RX registers using the M-RX-CTRL interface. The M-RX implementation shall not require TST_RTObserve for normal operation. |
| TST_RTControl | I | Asynch | 8 | TST_RTControl carries real-time signals to control implementation-specific signals, e.g. test features, inside the M-RX. These signals are asynchronous to any clock on the M-RX-DATA or M-RX-CTRL interfaces. Internal multiplexers with signals on this bus are selected by programming implementation-specific M-RX registers using the M-RX-CTRL interface. The M-RX implementation shall not require any specific behavior or value on TST_RTControl for normal operation. |

177
A.3

### A.3 The M-TX Signaling Interface

A schematic overview of the M-TX signaling interface is shown in Figure 56.

TX_InLnCfg* - This signal is optional. Implementations may choose appropriate fixed value for backward compatibility.

![Figure 56 — M-TX Signal Interfaces Diagram](images/fig-56.png)

**Figure 56 — M-TX Signal Interfaces Diagram**

A.3.1

#### A.3.1 M-TX Signal Description

In Table 52 through Table 54, entries in the “Direction” column specifies the direction of each signal from the perspective of the M-TX. An input signal (abbreviated as “I”) is driven by the Protocol Layer. An output signal (abbreviated as “O”) is driven by the M-TX. The “Detection Type” column indicates the relevant condition for a given signal. A Detection Type of “Level” means the relevant information is either a high or low level on the signal. A Detection Type of “Transition” means a change from high-to-low or low-to-high causes the described action. A Detection Type of “Clock” indicates the signal is used to synchronize other signals on the interface. A Detection Type of “Asynch” means the signal changes state asynchronously to the relevant clock signal.
