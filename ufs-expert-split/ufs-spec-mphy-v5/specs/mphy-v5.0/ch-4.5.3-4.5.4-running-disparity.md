---
spec: M-PHY
spec_version: "v5.0"
section: "4.5.3-4.5.4"
title: "4.5.3 Running Disparity ... 4.5.4 Bit Order and Binary Value"
parent_sections: ["4 Architecture and Operation", "4.5 Line Coding"]
pdf_pages: "39-41"
printed_pages: "19-21"
has_tables: true
figures: ["5"]
---

# 4.5.3 Running Disparity

The applied 8b10b transmission coding is a DC-balanced coding scheme. The Running-Disparity (RD) is the disparity between the number of ones and zeroes in the proceeding part of the BURST, where each one is counted as +1 and each zero is counted as -1. RD tracking is necessary for correct encoding in the M-TX and error checking in the M-RX.

##### 4.5.3.1 RD Characteristics and M-TX Coding Rules

In the absence of transmission errors, the RD stays within -3 and +3, while it always equals -1 or +1 at any of the 6b and 4b sub-block boundaries. All sub-blocks have a disparity of 0, -2, or +2. Sub-blocks with non-zero disparity have complementary representations with positive and negative disparity. In these cases, the representation with the disparity polarity opposite to the RD shall be used such that RD changes from -1 to +1 or vice versa at sub-block boundaries, and accumulation of disparity cannot occur. The starting value of the RD may be +1 or -1 for any BURST. The M-TX shall follow the RD rules for a BURST, from the first SYNC symbol up to, and including, the last 8b10b symbol preceding TAIL-OF-BURST.

##### 4.5.3.2 M-RX Disparity Handling

Although decoding 8b10b does not require RD information, it is useful for error checking purposes. Therefore, the M-RX shall track the RD and flag per symbol to the protocol if an |RD|>1 condition is observed at any sub-block boundary. An erroneous RD shall be clipped immediately to +1 or -1, which in most cases corresponds to the correct value, such that the RD tracking is immediately capable of detecting further RD errors in subsequent symbols (see Figure 5). Normally, bit errors occur during bit synchronization, and the M-RX is not symbol synchronized until the first MARKER0. Therefore, the M-RX shall not report RD errors during the HEAD-OF-BURST to the protocol. The M-RX shall begin a new RD tracking sequence after receipt of a MARKER0 inside a BURST.

![Figure 5 — Running Disparity (RD) State Diagram](images/fig-5.png)

**Figure 5 — Running Disparity (RD) State Diagram**


#### 4.5.4 Bit Order and Binary Value

Throughout this document, the chronology for serial binary sequences and timing diagrams is from left (first in time) to right (last in time). Therefore, the notation for 8b10b symbols is “abcdeifghj”, where the “a” bit is transmitted first. When 8b10b encoding is bypassed, the “j” bit is transmitted first. The notation of binary data values is MSb to LSb when reading from left to right. Data bytes are therefore indicated by “HGFEDCBA” where “H” is the MSb and “A” is the LSb. This notation is used for PAYLOAD data bytes as well as for configuration parameter values. When 8b10b encoding is bypassed, LSb of DataValue in M-LANE-SYMBOL.request is transmitted first. Protocol shall enable 8b10b encoding/decoding for normal protocol operation. The protocol may bypass 8b10b encoding/decoding for testing purposes. The behavior of a MODULE whether to include PREPARE, SYNC, TOB, or PIF is implementation specific when 8b10b encoding/decoding is bypassed.
