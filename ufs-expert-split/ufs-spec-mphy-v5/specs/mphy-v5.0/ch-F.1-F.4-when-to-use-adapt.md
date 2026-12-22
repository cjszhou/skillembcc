---
spec: M-PHY
spec_version: "v5.0"
section: "F.1-F.4"
title: "F.1 When to Use ADAPT ... F.4 ADAPT Sequence"
parent_sections: ["Annex F Guidance for Protocols on Managing ADAPT Sub-State and RX Equalization (informative)"]
pdf_pages: "233-235"
printed_pages: "213-215"
has_tables: false
figures: ["68", "69", "70"]
---

# F.1 When to Use ADAPT

The specification does not mandate the use of ADAPT sequences. A protocol running on top of M-PHY should implement provisions to initiate the ADAPT sub-state, but should not enforce the use of ADAPT. In general, a long length Initial ADAPT sequence is intended only for the first M-RX calibration after power up, to train the M-RX equalizer onto the channel and M-TX characteristics. The Initial ADAPT sequence can also be used by the protocol when handling fatal LINK error recovery. A Refresh ADAPT sequence is much shorter than an Initial ADAPT sequence. Refresh ADAPT is intended to compensate for temperature and voltage drifts in the channel by incrementally adjusting the equalizer settings. However, a protocol may not always need to do this, particularly under the following conditions:
- 
The M-RX implementation can guarantee signal reception under worst-case channel conditions, specifically when an application uses a low-loss channel.
- 
Temperature and voltage drifts are compensated sufficiently by the implementation. An embedded application may not require an Initial ADAPT training sequence. For example, if the optimal equalizer settings are determined during laboratory bring-up and restored using vendor-specific sideband programming any time the LINK enters operation in HS-G4 and HS-G5. At the expense of additional power consumption, an M-RX may not need Refresh ADAPT training. It may continuously or periodically re-adapt its equalizer using information from toggling activities during an HS- BURST. There is no requirement to initiate ADAPT after HIBERN8 exit, as the equalizer settings are retained during HIBERN8. However, a Refresh ADAPT can be required after a lengthy HIBERN8 due to temperature and voltage drift. A protocol should initiate ADAPT after a change, which affects the signal waveform, e.g., the M-TX equalizer settings, the M-TX amplitude setting, or a HS RATE series change. F.2

### F.2 Detecting the Need for ADAPT

The M-PHY ADAPT sequence is an open-loop training. This specification does not define a means for an M-TX to detect if the M-RX equalizer training is successful. It is assumed that an M-RX receives data with the defined BER at the end of an ADAPT sequence. However, the protocol needs to ensure that channel degradations are monitored at the M-RX and that this information may be used by the peer M-TX to trigger an ADAPT sequence. F.3

### F.3 ADAPT Sequences in Lower HS-GEARS

This specification defines ADAPT for use in the HS-G4 and HS-G5 RATE series A and B only.
F.4

### F.4 ADAPT Sequence

This section provides additional guidance for the ADAPT sequence specified in Section  4.7.2.3. The ADAPT sequence is defined as an 8b10b encoded pattern of MK0, followed by a PRBS9 sequence 511 bits in length, beginning with 9 b1 bits and ending with a single b0 bit. This is shown in Figure 68.

![Figure 68 — One ADAPT Sequence Before 8b10b Encoding](images/fig-68.png)

**Figure 68 — One ADAPT Sequence Before 8b10b Encoding**

The line coding is defined in Section 4.5, which also specifies that the LSb of an 8b10b encoded symbol is transmitted first. The ADAPT sequence before and after 8b10b encoding is shown in Figure 69, based on the definitions in Section 4.5.

![Figure 69 — Symbol Encoding Within ADAPT Sequence (Before Enc. -> Data Byte)](images/fig-69.png)

**Figure 69 — Symbol Encoding Within ADAPT Sequence (Before Enc. -> Data Byte)**

The start and end fragments of the serialized 8b10b encoded ADAPT sequence are shown in Figure 70.

![Figure 70 — Start and End of Serialized 8b10b Encoded ADAPT Sequence](images/fig-70.png)

**Figure 70 — Start and End of Serialized 8b10b Encoded ADAPT Sequence**

