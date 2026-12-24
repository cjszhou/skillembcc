---
spec: M-PHY
spec_version: "v5.0"
section: "4.5.1-4.5.2"
title: "4.5.1 Data Symbols ... 4.5.2 Control Symbols"
parent_sections: ["4 Architecture and Operation", "4.5 Line Coding"]
pdf_pages: "35-39"
printed_pages: "15-19"
has_tables: true
figures: []
---

# 4.5.1 Data Symbols

The coding of each byte consist of a 5b6b and a 3b4b sub-block encoding. The bits in a data byte are indicated by the capital letters HGFEDCBA. The five data bits “EDCBA” shall encode into a 6-bit sub-block “abcdei”, according to Table 2. The three data bits “HGF” shall encode into the 4-bit sub-block “fghj”, according to Table 3. For D.x.7 there is a Primary (D.x.P7) and an Alternate (D.x.A7) coding as shown in the table. The Alternate encoding shall be selected if the Primary coding combined with the preceding 5b/6b code results in five or more consecutive zeroes or ones. This implies that D.x.A7 shall only be used for x=17, x=18, and x=20 when RD=-1 and for x=11, x=13, and x=14 when RD=+1. With x=23, x=27, x=29, and x=30, the Alternate code represents the control symbol K.x.7. Any other x.A7 code cannot be used as it would result in chances for misaligned comma sequences. Several 5b and 3b sub-blocks have two complimentary encoded representations with opposite disparity. The representation with the disparity sign opposite to the running disparity shall be applied for DC balance. For more information on disparity control, see Section 4.5.3.1. For selection of the correct 3b4b sub-block representation, the RD shall be evaluated including the preceding 5b6b sub-block, which is part of the same symbol.


**Table 2 — 5b6b Sub-Block Data Encoding**
| Input Data |  | RD = -1 | RD = +1 | Input Data |  | RD = -1 | RD = +1 |
|---|---|---|---|---|---|---|---|
| Symbol | EDCBA | abcdei |  | Symbol | EDCBA | abcdei |  |
| D.00 | 00000 | 100111 | 011000 | D.16 | 10000 | 011011 | 100100 |
| D.01 | 00001 | 011101 | 100010 | D.17 | 10001 | 100011 | – |
| D.02 | 00010 | 101101 | 010010 | D.18 | 10010 | 010011 | – |
| D.03 | 00011 | 110001 | – | D.19 | 10011 | 110010 | – |
| D.04 | 00100 | 110101 | 001010 | D.20 | 10100 | 001011 | – |
| D.05 | 00101 | 101001 | – | D.21 | 10101 | 101010 | – |
| D.06 | 00110 | 011001 | – | D.22 | 10110 | 011010 | – |
| D.07 | 00111 | 111000 | 000111 | D/K.23 | 10111 | 111010 | 000101 |
| D.08 | 01000 | 111001 | 000110 | D.24 | 11000 | 110011 | 001100 |
| D.09 | 01001 | 100101 | – | D.25 | 11001 | 100110 | – |
| D.10 | 01010 | 010101 | – | D.26 | 11010 | 010110 | – |
| D.11 | 01011 | 110100 | – | D/K.27 | 11011 | 110110 | 001001 |
| D.12 | 01100 | 001101 | – | D.28 | 11100 | 001110 | – |
| D.13 | 01101 | 101100 | – | K.28 | 11100 | 001111 | 110000 |
| D.14 | 01110 | 011100 | – | D/K.29 | 11101 | 101110 | 010001 |
| D.15 | 01111 | 010111 | 101000 | D/K.30 | 11110 | 011110 | 100001 |
| – | – | – | – | D.31 | 11111 | 101011 | 010100 |



**Table 3 — 3b4b Sub-Block Data Encoding**
| Input |  | RD = -1 | RD = +1 | Input |  | RD = -1 | RD = +1 |
|---|---|---|---|---|---|---|---|
| Symbol | HGF | fghj |  | Symbol | HGF | fghj |  |
| D.x.0 | 000 | 1011 | 0100 | K.x.0 | 000 | 1011 | 0100 |
| D.x.1 | 001 | 1001 | – | K.x.11 | 001 | 0110 | 1001 |
| D.x.2 | 010 | 0101 | – | K.x.21 | 010 | 1010 | 0101 |
| D.x.3 | 011 | 1100 | 0011 | K.x.3 | 011 | 1100 | 0011 |
| D.x.4 | 100 | 1101 | 0010 | K.x.4 | 100 | 1101 | 0010 |
| D.x.5 | 101 | 1010 | – | K.x.51 | 101 | 0101 | 1010 |
| D.x.6 | 110 | 0110 | – | K.x.61 | 110 | 1001 | 0110 |
| D.x.P7 | 111 | 1110 | 0001 | – | – | – | – |
| D.x.A7 | 111 | 0111 | 1000 | K.x.71 | 111 | 0111 | 1000 |

1 The alternate encoding for the K.x.y codes with disparity 0 allow for K.28.1, K.28.5, and K.28.7 to be “comma” codes that contain a bit sequence that can't be found elsewhere in the data stream.

#### 4.5.2 Control Symbols

Control symbols are special symbols that do not occur in the data symbol set, that can be used for embedded control features during BURSTs. Table 4 lists all control symbols of the 8b10b code set. M-PHY technology exploits four control symbols, namely K28.1, K28.3, K28.5, and K28.6. Their functions are briefly mentioned in the table. Symbol K28.5 has comma properties, and shall be detected anywhere in the bitstream for symbol alignment. Details on usage of symbols can be found in Section 4.7. An M-PORT shall not use a reserved control symbol.


**Table 4 — Control Symbols**
| Input |  | RD = -1 | RD = +1 | Name | Function |
|---|---|---|---|---|---|
| Symbol | HGF EDCBA | abcdei fghj | abcdei fghj |  |  |
| K.28.0 | 000 11100 | 001111 0100 | 110000 1011 | Reserved | – |
| K.28.11 | 001 11100 | 001111 1001 | 110000 0110 | FILLER | NOP |
| K.28.2 | 010 11100 | 001111 0101 | 110000 1010 | Reserved | – |
| K.28.3 | 011 11100 | 001111 0011 | 110000 1100 | MARKER1 | Protocol Separator |
| K.28.4 | 100 11100 | 001111 0010 | 110000 1101 | Reserved | – |
| K.28.51 | 101 11100 | 001111 1010 | 110000 0101 | MARKER0 | HEAD-OF-BURST; Start-of-FRAME; Symbol Alignment |
| K.28.6 | 110 11100 | 001111 0110 | 110000 1001 | MARKER2 | Protocol Separator |
| K.28.72 | 111 11100 | 001111 1000 | 110000 0111 | Reserved | – |
| K.23.7 | 111 10111 | 111010 1000 | 000101 0111 | MARKER3 | Defined in protocol specification |
| K.27.7 | 111 11011 | 110110 1000 | 001001 0111 | MARKER4 | Defined in protocol specification |
| K.29.7 | 111 11101 | 101110 1000 | 010001 0111 | MARKER5 | Defined in protocol specification |
| K.30.7 | 111 11110 | 011110 1000 | 100001 0111 | MARKER6 | Defined in protocol specification |

Note: 1. Within the control symbols, K.28.1, K.28.5 are comma symbols. Comma symbols are used for synchronization (finding the alignment of the 8b and 10b codes within a bit-stream). K28.7 has also comma properties, but sets constraints on the symbols around it. Because K.28.7 is not used, the unique comma sequences 0011111 or 1100000 cannot be found at any bit position within any combination of normal codes. 2. See note 1 for Table 3.
