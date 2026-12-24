---
spec: UniPro
spec_version: "v1.8"
section: "B.3"
title: "B.3 CCITT CRC-16 Example"
parent_sections: ["Annex B Data Link Layer (informative)"]
pdf_pages: "354-355"
printed_pages: "332-333"
has_tables: true
figures: ["138"]
---

# B.3 CCITT CRC-16 Example

An illustrative example of the CCITT CRC-16 is given in Figure 138. The example shows a TC0 Frame with ASCII characters ‘1’ through ‘9’, ‘A’, ‘B’ and ‘C’.
| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | SOF |  |  | TC=TC0 |  | Reserved |  |  |
| 0 | L3s=1 | DestDeviceID_Enc = 2 |  |  |  |  |  |  | L4s=1 | DestCPortID_Enc = 1 |  |  |  |  | FCT=0 | ECM=0 |
| 0 | ‘1’ (0x31) |  |  |  |  |  |  |  | ‘2’ (0x32) |  |  |  |  |  |  |  |
| 0 | ‘3’ (0x33) |  |  |  |  |  |  |  | ‘4’ (0x34) |  |  |  |  |  |  |  |
| 0 | ‘5’ (0x35) |  |  |  |  |  |  |  | ‘6’ (0x36) |  |  |  |  |  |  |  |
| 0 | ‘7’ (0x37) |  |  |  |  |  |  |  | ‘8’ (0x38) |  |  |  |  |  |  |  |
| 0 | ‘9’ (0x39) |  |  |  |  |  |  |  | ‘A’ (0x41) |  |  |  |  |  |  |  |
| 0 | ‘B’ (0x42) |  |  |  |  |  |  |  | ‘C’ (0x43) |  |  |  |  |  |  |  |
| 1 | ESC_DL |  |  |  |  |  |  |  | EOF_EVEN |  |  | Frame Seq. Number=0x0A |  |  |  |  |
| 0 | CCITT CRC-16 = 0x4A20 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 138 — CCITT CRC Example](images/fig-138.png)

**Figure 138 — CCITT CRC Example**

