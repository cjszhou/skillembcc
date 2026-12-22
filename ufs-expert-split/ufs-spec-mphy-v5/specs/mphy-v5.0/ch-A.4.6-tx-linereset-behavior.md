---
spec: M-PHY
spec_version: "v5.0"
section: "A.4.6"
title: "A.4.6 TX_LineReset Behavior"
parent_sections: ["Annex A Signaling Interface Description (normative)", "A.4 Interface Usage Examples"]
pdf_pages: "211-212"
printed_pages: "191-192"
has_tables: true
figures: ["62", "63"]
---

# A.4.6 TX_LineReset Behavior

Figure 62 shows a LINE-RESET use-case. In this use-case, the Protocol Layer sends a LINE-RESET to
TX_Reset
|  |  |  |
|---|---|---|
|  | Don’t Care | Don’t Care |
|  | Don’t Care | Don’t Care |
|  | Don’t Care | Don’t Care |
| Previous Settings | Default Settings |  |

TX_CfgClk
TX_CfgUpdt
TX_CfgEnbl
TX_AttrID

![Figure 62 — Interface Behavior for a TX_LineReset Command](images/fig-62.png)

**Figure 62 — Interface Behavior for a TX_LineReset Command**

At T0, the Protocol Layer sets TX_DIFNDrive to “1” and holds it to “1” for TACTIVATE before issuing LINE-RESET. At T1, the Protocol Layer ensures the M-TX is in SLEEP or STALL state, and waits for TACTIVATE before issuing LINE-RESET. The M-TX detects TX_DIFNDrive at “1” and drives DIF-N on the LINE. At T2, the Protocol Layer sets TX_LineReset to “1” on the rising edge of TX_CfgClk, and optionally sets it to “0” one TX_CfgClk cycle later at T3. At T3, the M-TX sets TX_CfgRdyN to “1”, updates its internal configuration registers to their default values, and starts driving the LINE-RESET condition. The M-TX holds TX_CfgRdyN at “1” while it is processing the LINE-RESET. At T4, on the rising edge of TX_CfgClk, the M-TX sets TX_CfgRdyN to “0” to signal its internal FSM exit to SLEEP or STALL state. At this time, the M-TX is ready for any subsequent write command or TX_LineReset pulse.
Note: The M-TX only monitors the 0-to-1 transition on TX_LineReset to interpret the command. Consequently, the M-TX does not detect whether the Protocol Layer leaves TX_LineReset at “1” or sets it to “0” at T3. A.4.7

#### A.4.7 HS Transmission on 20-bit TX_Symbol Bus with Data Throttled by Protocol Layer

Figure 63 shows an HS transmission with the Protocol Layer controlling the data throughput. 8b10b encoding is enabled in this use-case. In this use-case, the Protocol Layer cannot supply transmission requests as fast as the M-TX transmissions on the LINE. The Protocol Layer throttles the data throughput by changing the value on TX_ProtDORDY. The M-TX continues to transmit, but inserts FILLER symbols whenever the Protocol Layer does not have

| PREPARE | SYNC | MK0 11 | Data A5 B3 7F FLR FLR 00 11 xx 00 xx 82 xxA9 | A9 82 |  | TOB |  |
|---|---|---|---|---|---|---|---|
|  |  |  |  |  | MK2 FLR |  | DIF-N |
|  |  |  |  |  |  |  |  |
| 11 |  |  |  | 01 |  | 00 |  |
|  |  |  |  |  |  |  |  |
| 01 |  | 00 |  | x1 |  | 00 |  |
|  |  | 7F B3 |  | xx 04 |  |  |  |
| A5 |  |  |  |  |  | 00 |  |
|  |  |  |  |  |  |  |  |
| 01 |  |  |  |  |  | 00 |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  | to STALL |
|  |  |  |  |  |  |  |  |

TXDP/TXDN
TX_SymbolClk
TX_ProtDORDY[1:0]
TX_DataNCtrl[1:0]
TX_Symbol[15:8]
TX_Symbol[7:0]
TX_PhyDIRDY
TX_Burst

![Figure 63 — Interface Behavior for HS Transmission with Protocol Layer Throttling Data](images/fig-63.png)

**Figure 63 — Interface Behavior for HS Transmission with Protocol Layer Throttling Data**

At T1, on the rising edge of TX_SymbolClk, the Protocol Layer sets TX_ProtDORDY[1:0] to “11”, indicating both TX_Symbol[7:0] and TX_Symbol[15:8] contain data; TX_DataNCtrl[1:0] to “01”, indicating the value on TX_Symbol[7:0] (01) is a control symbol (MARKER0), and the value on TX_Symbol[15:8] (A5) is a data symbol. Finally, the Protocol Layer initiates the HS transmission by setting TX_Burst to “1”. At T2, on the rising edge of TX_SymbolClk, the M-TX reads the Protocol Layer request and issues PREPARE and SYNC sequences. The M-TX also sets TX_SaveState_Status_N to “1”. At T3, on the rising edge of TX_SymbolClk, the M-TX sets TX_PhyDIRDY to “1”, far enough in advance of the start of data transmission for the Protocol Layer to read TX_PhyDIRDY at T4. At T4, on the rising edge of TX_SymbolClk, the Protocol Layer holds TX_ProtDORDY[1:0] at “11”, indicating new data is available, and sets TX_DataNCtrl[1:0] to “00”, indicating the values on TX_Symbol[7:0] (B3) and TX_Symbol[15:8] (7F) are data symbols. At T5, on the rising edge of TX_SymbolClk, the Protocol Layer sets TX_ProtDORDY to “00” indicating it does not have new data to send. The M-TX ignores the values on TX_DataNCtrl[1:0] and TX_Symbol[15:0], and inserts two FILLER symbols on the LINE. At T6, on the rising edge of TX_SymbolClk, the Protocol Layer sets TX_ProtDORDY[1:0] to “01”, indicating only TX_Symbol[7:0] has available data, and sets TX_DataNCtrl[1:0] to “01”, indicating the value on TX_Symbol[7:0] (04) is a control symbol (MARKER2).
