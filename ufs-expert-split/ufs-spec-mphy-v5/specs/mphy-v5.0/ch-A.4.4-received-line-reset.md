---
spec: M-PHY
spec_version: "v5.0"
section: "A.4.4"
title: "A.4.4 Received LINE-RESET"
parent_sections: ["Annex A Signaling Interface Description (normative)", "A.4 Interface Usage Examples"]
pdf_pages: "208-209"
printed_pages: "188-189"
has_tables: true
figures: ["60", "61"]
---

# A.4.4 Received LINE-RESET

Figure 60 shows a Type-I M-RX receiving a LINE-RESET.
|  |  |
|---|---|
| Don’t Care |  |
| Don’t Care |  |
| Don’t Care |  |
| Previous Settings | Default Settings |

RXDP/RXDN
RX_Reset
RX_LineReset
RX_CfgClk
RX_CfgRdyN
RX_CfgUpdt
RX_CfgEnbl
RX_AttrID
RX_AttrWRn
RX_AttrRdVal
RX_AttrWrVal
Internal M-RX Configuration

![Figure 60 — Interface Behavior for LINE-RESET](images/fig-60.png)

**Figure 60 — Interface Behavior for LINE-RESET**

A.4.5

#### A.4.5 HS Data Reception with 20-bit RX_Symbol Bus

Figure 61 shows the interface behavior for an M-RX with a 20-bit interface during HS data reception. 10b8b decoding is enabled in this use-case. In this use-case, the M-RX receives a data transmission from the attached M-TX. An RD error occurs near

| PREPARE | SYNC | MK0 A5 | Data B3 7F C4 FLR A9 | D.E. 82 E4 |  | TOB |  |
|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |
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
