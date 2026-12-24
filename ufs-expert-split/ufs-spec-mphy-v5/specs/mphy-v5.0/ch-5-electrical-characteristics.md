---
spec: M-PHY
spec_version: "v5.0"
section: "5"
title: "5 Electrical Characteristics"
parent_sections: []
pdf_pages: "75-76"
printed_pages: "55-56"
has_tables: true
figures: []
---

# 5 Electrical Characteristics

This section defines the electrical and low-level timing characteristics of M-TXs and M-RXs. The definitions of the common MODULE characteristics are followed by specific characteristics for HS-MODE, PWM-MODE, and SYS-MODE operation. Finally, this section specifies the general PIN characteristics for a MODULE. The definitions within this section refer to a MODULE in certain MODEs, which are referred to as FUNCTIONs. The FUNCTIONs are listed with their abbreviations in Table 13.


**Table 13 — FUNCTIONs and their Abbreviations**
| Abbreviation | FUNCTION |
|---|---|
| HS-TX | M-TX in HS-MODE |
| PWM-TX | M-TX in PWM-MODE |
| SYS-TX | M-TX in SYS-MODE |
| HS-RX | M-RX in HS-MODE |
| PWM-RX | M-RX in PWM-MODE |
| SYS-RX | M-RX in SYS-MODE |
| SQ-RX | M-RX in squelch |

The names of the FUNCTIONs correspond with the operational states of the M-TXs and M-RXs as specified in Section 4.6.3. A MODULE does not need to support all FUNCTIONs, only those required for the intended application. FUNCTIONs required for an M-TX or an M-RX implementation are defined in Section 4.4, Section 4.6, Section 4.7 and higher level protocol standards. Also, the high level timing of the FUNCTIONs and their operation are defined in Section 4. The electrical and timing characteristics of the M-TX and the M-RX are defined at the PINs of an IC. Only MODULE characteristics that are observable at the PINs are subject to specification. These characteristics shall meet their specifications for any supported FUNCTION. This specification is intended to be implementation agnostic. The section structure, which is based on FUNCTIONs, does not preclude integrated driver or receiver implementations. Although some figures in this section may suggest a certain driver or receiver implementation, they are used only for illustration purposes.
