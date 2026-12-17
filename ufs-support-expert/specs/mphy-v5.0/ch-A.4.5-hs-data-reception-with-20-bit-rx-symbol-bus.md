---
spec: M-PHY
spec_version: "v5.0"
section: "A.4.5"
title: "A.4.5 HS Data Reception with 20-bit RX_Symbol Bus"
parent_sections: ["Annex A Signaling Interface Description (normative)", "A.4 Interface Usage Examples"]
pdf_pages: "209-211"
printed_pages: "189-191"
has_tables: true
figures: ["61", "62"]
---

# A.4.5 HS Data Reception with 20-bit RX_Symbol Bus

Figure 61 shows the interface behavior for an M-RX with a 20-bit interface during HS data reception. 10b8b decoding is enabled in this use-case. In this use-case, the M-RX receives a data transmission from the attached M-TX. An RD error occurs near
| PREPARE | SYNC | MK0 A5 | Data B3 7F C4 FLR A9 | D.E. 82 E4 |  | TOB |  |
|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  | 00 |  | 11 11 | 11 | 11 | 01 | 00 |
|  |  |  |  |  |  |  |  |
|  | 00 |  | 01 00 | 10 | 00 | 00 | 00 |
|  |  |  | A5 7F 01 B3 00 00 | 80 C4 00 | 82 A9 10 00 00 E4 00 00 00 |  |  |
|  | 00 |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  | 00 |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  | 00 |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |

RXDP/RXDN
RX_SymbolClk
RX_DataNCtrl[1:0]
RX_Symbol[15:8]
RX_Symbol[7:0]
RX_Burst
D.E. = Disparity Error

![Figure 61 — Example 20 bit Interface Behavior for HS Data Reception](images/fig-61.png)

**Figure 61 — Example 20 bit Interface Behavior for HS Data Reception**

At T1, the M-RX detects the PREPARE sequence and sets RX_Burst to “1” on the rising edge of RX_SymbolClk at T2. At T3, the SYNC sequence ends. The M-RX receives the first two symbols, a MARKER0 (MK0) and A5 (data). At T4, on the rising edge of RX_SymbolClk, the M-RX sets RX_Symbol[7:0] to “01” (MARKER0) and RX_Symbol[15:8] to “A5”. The M-RX also sets RX_DataNCtrl[0] to “1” indicating a control symbol is on RX_Symbol[7:0], and sets RX_DataNCtrl[1] to “0” indicating data is on RX_Symbol[15:8]. RX_SymbolErr[1:0] is held at “00” indicating no errors on RX_Symbol. Finally, the M-RX sets RX_PhyDORDY[1:] to “11” indicating data is available on RX_Symbol. On the next rising edge of RX_SymbolClk, the M-RX sets RX_Symbol[7:0] and RX_Symbol[15:8] to the next two symbols received, “B3” and “7F”, respectively. The M-RX sets RX_DataNCtrl[1:0] to “00” indicating both symbols are data. The M-RX sets the remaining signals the same as at T4. At T5, the M-RX sets RX_DataNCtrl[1:0] to “10” indicating it received another control symbol. The M-RX also sets RX_Symbol[7:0] to “C4” (data) and RX_Symbol[15:8] to “80” (FILLER). The M-RX sets the remaining signals the same as at T4. Note: By itself, the FILLER symbol does not cause the M-RX to set RX_PhyDORDY[1] to “0”. However, a midstream deassertion of RX_PhyDORDY is possible in plesiochronous Type-I systems due to, e.g. internal FIFO refills in an M-RX implementation.
The M-RX receives the next two symbols, “A9” and “82”, in the same manner as the first six symbols. However, as shown in Figure 61, the “82” symbol has an RD error. At T6, on the rising edge of RX_SymbolClk, the M-RX sets RX_Symbol[7:0] to “A9”, RX_Symbol[15:8] to “82”, and RX_SymbolErr[1:0] to “10” indicating an error in the data on RX_Symbol[15:8]. Finally, the M-RX sets RX_PhyDORDY[1:0] to “11” indicating data is available on RX_Symbol. At T7, the M-RX detects the end of the BURST and determines it has received an odd number of symbols. It sets RX_Symbol[7:0] to “E4”, RX_Symbol[15:8] to “00”, and RX_PhyDORDY[1:0] to “01” indicating RX_Symbol[15:8] does not contain data. The M-RX also sets RX_DataNCtrl[1:0] to “00” indicating RX_Symbol does not contain any control symbols. Finally, the M-RX sets RX_SymbolErr[1:0] to “00” indicating there are no errors. At T8, on the rising edge of RX_SymbolClk, the M-RX sets RX_Burst to “0” indicating the end of the Burst. “00” on RX_Symbol[15:0] is a don't care condition.
A.4.6

#### A.4.6 TX_LineReset Behavior

Figure 62 shows a LINE-RESET use-case. In this use-case, the Protocol Layer sends a LINE-RESET to
TX_Reset

|  |  |  |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  | Don’t Care | Don’t Care |
|  |  |  |
|  |  |  |
|  | Don’t Care | Don’t Care |
|  |  |  |
|  | Don’t Care | Don’t Care |
|  |  |  |
| Previous Settings | Default Settings |  |

TX_CfgClk
TX_CfgUpdt
TX_CfgEnbl
TX_AttrID

![Figure 62 — Interface Behavior for a TX_LineReset Command](images/fig-62.png)

**Figure 62 — Interface Behavior for a TX_LineReset Command**

At T0, the Protocol Layer sets TX_DIFNDrive to “1” and holds it to “1” for TACTIVATE before issuing LINE-RESET. At T1, the Protocol Layer ensures the M-TX is in SLEEP or STALL state, and waits for TACTIVATE before issuing LINE-RESET. The M-TX detects TX_DIFNDrive at “1” and drives DIF-N on the LINE. At T2, the Protocol Layer sets TX_LineReset to “1” on the rising edge of TX_CfgClk, and optionally sets it to “0” one TX_CfgClk cycle later at T3. At T3, the M-TX sets TX_CfgRdyN to “1”, updates its internal configuration registers to their default values, and starts driving the LINE-RESET condition. The M-TX holds TX_CfgRdyN at “1” while it is processing the LINE-RESET. At T4, on the rising edge of TX_CfgClk, the M-TX sets TX_CfgRdyN to “0” to signal its internal FSM exit to SLEEP or STALL state. At this time, the M-TX is ready for any subsequent write command or TX_LineReset pulse.
