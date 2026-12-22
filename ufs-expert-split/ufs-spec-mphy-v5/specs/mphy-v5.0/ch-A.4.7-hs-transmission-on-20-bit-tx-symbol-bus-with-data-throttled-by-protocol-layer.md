---
spec: M-PHY
spec_version: "v5.0"
section: "A.4.7"
title: "A.4.7 HS Transmission on 20-bit TX_Symbol Bus with Data Throttled by Protocol Layer"
parent_sections: ["Annex A Signaling Interface Description (normative)", "A.4 Interface Usage Examples"]
pdf_pages: "212-214"
printed_pages: "192-194"
has_tables: true
figures: ["63", "64"]
---

# A.4.7 HS Transmission on 20-bit TX_Symbol Bus with Data Throttled by Protocol Layer

Figure 63 shows an HS transmission with the Protocol Layer controlling the data throughput. 8b10b encoding is enabled in this use-case. In this use-case, the Protocol Layer cannot supply transmission requests as fast as the M-TX transmissions on the LINE. The Protocol Layer throttles the data throughput by changing the value on TX_ProtDORDY. The M-TX continues to transmit, but inserts FILLER symbols whenever the Protocol Layer does not have
| PREPARE | SYNC | MK0 11 | Data A5 B3 7F FLR FLR 00 11 xx 00 xx 82 xxA9 | A9 82 |  | TOB |  |
|---|---|---|---|---|---|---|---|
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
At T7, on the rising edge of TX_SymbolClk, the Protocol Layer sets TX_Burst to “0” indicating the end of the HS-BURST. In this use-case, the M-TX inserts a FILLER symbol after the MARKER2 symbol. “00” on TX_Symbol[15:0] is a don't care condition. At T8, on the rising edge of TX_SymbolClk, the M-TX reads the TX_Burst signal as “0” and begins transmitting the TAIL-OF-BURST sequence on the LINE. The M-TX sets TX_PhyDIRDY to “0”, indicating it is no longer prepared to accept new data to transmit. At T9, on completion of TOB, the M_TX sets TX_SaveState_Status_N to “0” and enters STALL state, leaving TX_SaveState_Status_N at “1”.
A.4.8

#### A.4.8 HS Transmission on 20-bit TX_Symbol Bus with Data Throttled by M-TX

Figure 64 shows an HS transmission with the M-TX controlling the data throughput. 8b10b encoding is enabled in this use-case. In this use-case, the M-TX transmissions on the LINE lag the Protocol Layer requests so the M-TX needs to slow down the transfer from the Protocol Layer. The M-TX throttles the data throughput by changing the

| PREPARE | SYNC |  |  | Data |  | TOB |  |
|---|---|---|---|---|---|---|---|
|  |  |  | MK0 A5 B3 | 7F A9 82 E4 | MK2 |  | DIF-N |
|  |  |  |  | 11 11 00 10 82 04 A9 E4 |  |  |  |
| 11 |  | 11 |  |  |  | 00 |  |
|  |  |  |  |  |  |  |  |
| 01 |  | 00 |  |  |  | 00 |  |
|  |  | 7F B3 |  |  |  |  |  |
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

![Figure 64 — Interface Behavior for HS Transmission with M-TX Throttling Data](images/fig-64.png)

**Figure 64 — Interface Behavior for HS Transmission with M-TX Throttling Data**

At T1, on the rising edge of TX_SymbolClk, the Protocol Layer sets TX_ProtDORDY[1:0] to “11”, indicating both TX_Symbol[7:0] and TX_Symbol[15:8] contain data; TX_DataNCtrl[1:0] to “01”, indicating the value on TX_Symbol[7:0] (01) is a control symbol (MARKER0), and the value on TX_Symbol[15:8] (A5) is a data symbol. Finally, the Protocol Layer initiates the HS transmission by setting TX_Burst to “1”. At T2, on the rising edge of TX_SymbolClk, the M-TX reads the Protocol Layer request and issues PREPARE and SYNC sequences. The M-TX also sets TX_SaveState_Status_N to “1”. At T3, on the rising edge of TX_SymbolClk, the M-TX sets TX_PhyDIRDY to “1”, far enough in advance of the start of data transmission for the Protocol Layer to read TX_PhyDIRDY. At T4, on the rising edge of TX_SymbolClk, the Protocol Layer sets TX_ProtDORDY[1:0] to “11”, indicating new data is available, and sets TX_DataNCtrl[1:0] to “00”, indicating the values on TX_Symbol[7:0] (B3) and TX_Symbol[15:8] (7F) are data symbols. At T5, on the rising edge of TX_SymbolClk, the M-TX sets TX_PhyDIRDY to “0”, indicating the M-TX is busy. The Protocol Layer holds TX_ProtDORDY at “11” indicating it has new data to send. At T6, on the rising edge of TX_SymbolClk, the M-TX sets TX_PhyDIRDY to “1” indicating it is again available to accept new data. However, the Protocol Layer reads TX_PhyDIRDY as “0”, and consequently holds the values on TX_ProtDORDY[1:0], TX_DataNCtrl[1:0], and TX_Symbol[15:0]. On the next rising edge of TX_SymbolClk, the Protocol Layer sets TX_ProtDORDY[1:0] to “11”, and sets TX_DataNCtrl[1:0] to “10”, indicating the value on TX_Symbol[7:0] (E4) is a data symbol and the value on TX_Symbol[15:8] (04) is a control symbol (MARKER2). At T7, on the rising edge of TX_SymbolClk, the Protocol Layer sets TX_Burst to “0” indicating the end of the HS-BURST. At T8, the M-TX reads the TX_Burst signal as “0” on the rising edge of TX_SymbolClk, and begins transmitting the TAIL-OF-BURST sequence on the LINE. The M-TX sets TX_PhyDIRDY to “0”, indicating it is no longer prepared to accept new data to transmit. At T9, on completion of TOB, the M_TX sets TX_SaveState_Status_N to “0” and enters STALL state, leaving TX_SaveState_Status_N at “1”.
