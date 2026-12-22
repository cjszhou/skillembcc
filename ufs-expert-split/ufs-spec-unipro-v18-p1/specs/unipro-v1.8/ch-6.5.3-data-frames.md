---
spec: UniPro
spec_version: "v1.8"
section: "6.5.3"
title: "6.5.3 Data Frames"
parent_sections: ["6 Data Link Layer (L2)", "6.5 Structure and Encoding of Protocol Data Units"]
pdf_pages: "179-182"
printed_pages: "157-160"
has_tables: true
figures: ["57", "58", "59"]
---

# 6.5.3 Data Frames

| TC | Traffic Class |
|---|---|
| 11 | Reserved |
| 10 | Reserved |
| 01 | TC1 |
| 00 | TC0 |

All Traffic Classes in DL Layer shall use the same format of user Data Frames, which shall encapsulate upper layer PDU. Each upper layer PDU shall be encapsulated in one Data Link Layer Frame, and one Data Frame shall only encapsulate one upper layer PDU. A Data Frame shall always start with a SOF symbol. After the SOF symbol, the Data Frame shall, as payload, include all the data symbols composing the Frame’s SDU, i.e., the PDU provided by L3. In case the Frame payload contains an odd number of bytes, the last data symbol shall carry the last payload byte in the symbol’s most significant byte, and the least significant byte shall contain 0x00. In case of preemption, COF symbols shall be included in between data symbols when Frame transmission is resumed. The Data Frame shall end with either an EOF_EVEN symbol or an EOF_ODD symbol when it encapsulates an even or an odd number of payload bytes, respectively. The EOF_EVEN or EOF_ODD symbol shall be followed by a data symbol carrying the Frame checksum using the CCITT CRC-16 [ITUT03] standard as described in Section 6.6.11. For all Data Link Layer Data Frames, the following rules shall apply:
- The Data Link Layer Data Frames are protected by a CCITT CRC-16 [ITUT03] checksum.
- The Data Link Layer Data Frame information shall be used only when the CRC checksum is
correct. Figure 57 shows a Data Link Layer Data Frame with an even number of DL_SDU bytes. Figure 58 shows a Data Link Layer Data Frame with an odd number of DL_SDU bytes plus a padding byte. The maximum length of DL_SDU shall not exceed DL_SYMBOL_MTU symbols (including the padding byte, but excluding SOF symbol, EOF_EVEN or EOF_ODD symbol, COF and CRC symbols).

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | SOF |  |  | TC |  | Reserved |  |  |
| 0 | DL_SDU – Byte 0 |  |  |  |  |  |  |  | DL_SDU – Byte 1 |  |  |  |  |  |  |  |
| 0 . |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


| 0 | DL_SDU – Byte n-2 (n <= DL_MTU) | DL_SDU – Byte n-1 (n <= DL_MTU) |  |
|---|---|---|---|
| 1 | ESC_DL | EOF_EVEN | Frame Seq. Number |
| 0 | CCITT CRC-16 |  |  |


![Figure 57 — Data Frame with Even Number of DL_SDU Bytes](images/fig-57.png)

**Figure 57 — Data Frame with Even Number of DL_SDU Bytes**

The padding is always placed in the least significant byte of the last data symbol before the EOF_ODD symbol of a Data Frame. The transmitter shall set the padding byte to zero and at the receiver this padding byte shall be discarded after it has been fed through the CRC checker. The padding byte shall not be passed

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | SOF |  |  | TC |  | Reserved |  |  |
| 0 | DL_SDU – Byte 0 |  |  |  |  |  |  |  | DL_SDU – Byte 1 |  |  |  |  |  |  |  |
| 0 . |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


| 0 | DL_SDU – Byte n-1 (n <= DL_MTU) | Padding Byte = 0x00 |  |
|---|---|---|---|
| 1 | ESC_DL | EOF_ODD | Frame Seq. Number |
| 0 | CCITT CRC-16 |  |  |


![Figure 58 — Data Frame with Odd Number of DL_SDU Bytes](images/fig-58.png)

**Figure 58 — Data Frame with Odd Number of DL_SDU Bytes**

Figure 59 shows a Data Link Layer Data Frame with an even number of DL_SDU bytes that is preempted

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | SOF |  |  | TC |  | Reserved |  |  |
| 0 | DL_SDU – Byte 0 |  |  |  |  |  |  |  | DL_SDU – Byte 1 |  |  |  |  |  |  |  |
| 0 . |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


| 0 | DL_SDU – Byte x-2 | DL_SDU – Byte x-1 |  |  |  |
|---|---|---|---|---|---|
| 1 | ESC_DL | NAC | Reserved |  | RReq |
| 0 | CCITT CRC-16 |  |  |  |  |
| 1 | ESC_DL | COF | TC | Reserved |  |
| 0 | DL_SDU – Byte (x) | DL_SDU – Byte (x+1) |  |  |  |
| 0 . |  |  |  |  |  |


| 0 | DL_SDU – Byte n-2 (n <= DL_MTU) | DL_SDU – Byte n-1 (n <= DL_MTU) |  |
|---|---|---|---|
| 1 | ESC_DL | EOF_EVEN | Frame Seq. Number |
| 0 | CCITT CRC-16 |  |  |


![Figure 59 — Data Frame with Preemption](images/fig-59.png)

**Figure 59 — Data Frame with Preemption**

