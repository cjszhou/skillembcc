---
spec: JESD220G
spec_version: "UFS 4.1"
section: "D.3"
title: "D.3  System Board PCB Noise Margin Recommendation"
parent_sections: ["Annex D (Informative) Board Design Guideline"]
pdf_pages: "528-529"
printed_pages: "508-509"
has_tables: true
figures: []
---

# D.3  System Board PCB Noise Margin Recommendation

At design/simulation stage, Board designer could study which type of PMIC will be used, and can get the characteristics of the PMIC from PMIC vendor. Within DC voltage margin ( 4%/5%/5.6% ) as shown in Table D.2 and the PMIC noise characteristics, board designer can calculate the voltage noise margin remained for the system board PCB. Based on this, board designer can finally determine the PMIC type to use, and voltage drop margin remained for system board design. By using better characteristic PMIC, like LDO type which shows less than 50% less noise than Buck type normally, system board designer may have more PCB design voltage noise margin. Table D.2 shows the budget PMIC & PCB budget in voltage level corresponding to the Z(f) value in Table D.1.
Table D.2 — Recommended Max PMIC & PCB Noise Margin
|  | Voltage spec |  |  | Voltage Margin |  |  |  | in case of BUCK type PMIC in case of LDO type PMIC |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|
|  | min typ max |  |  | Neg delta | Neg % (margin) | Pos delta | Pos % (margin) | PMIC Budget (DC+AC) | PCB Budget (DC+AC) | PMIC Budget (DC+AC) | PCB Budget (DC+AC) |
| VCC | 2.4 | 2.5 2.7 |  | 0.1 | 4.0% | 0.2 | 8.0% | 2.0% | 2.0% | 1.5% | 2.5% |
| VCCQ |  |  |  | 1.14 1.2 1.26 0.06 5.0% |  | 0.06 | 5.0% | 3.0% | 2.0% | 2.0% | 3.0% |
| VCCQ2 1.7 |  |  | 1.8 1.95 0.1 |  | 5.6% | 0.15 | 8.3% | 3.6% | 2.0% | 2.6% | 3.0% |

If board designer wants to give more margin for LDO type PMIC for VCC, supplying typical voltage of 2.55V instead of 2.5V for VCC could give more noise margin for PMIC and Board for VCC as shown in Table D.3 alternative example
Table D.3 — (Alternative) 2.55 VCC to Allow More PMIC & PCB Noise Margin

|  | Voltage spec |  |  | Voltage Margin |  |  |  | in case of BUCK type PMIC in case of LDO type PMIC |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|
|  | min typ max |  |  | Neg delta | Neg % (margin) | Pos delta | Pos % (margin) | PMIC Budget (DC+AC) | PCB Budget (DC+AC) | PMIC Budget (DC+AC) | PCB Budget (DC+AC) |
| VCC | 2.4 | 2.55 2.7 |  | 0.15 5.9% |  |  | 0.15 5.9% | 3.9% | 2.0% | 2.9% | 2.9% |
| VCCQ |  |  |  | 1.14 1.2 1.26 0.06 5.0% |  | 0.06 5.0% |  | 3.0% | 2.0% | 2.0% | 3.0% |
| VCCQ2 1.7 |  |  | 1.8 1.95 0.1 |  | 5.6% | 0.15 8.3% |  | 3.6% | 2.0% | 2.6% | 3.0% |

Annex E (Informative) Differences Between Revisions
E.1

### E.1 Changes Between JESD220G and its Predecessor JESD220F (August 2022)

E.1.1

#### E.1.1  NEW Features

The following items were added:
- 
Device Level Exception Event (see 13.4.12.1)
- 
Host Initiated Defragmentation (see 13.4.20)
- 
Device Health Exception (see 13.4.12)
- 
WriteBooster buffer Resizing (13.4.18.6)
- 
Partial Flush Modes of WriteBooster (13.4.18.7)
- 
bBootLunEn attribute protection improvement (see 13.1.2)
- 
Authentication via RPMB in for vendor specific commands (see 12.4.7.3.9-10 and 12.4.7.4.9-10)
- 
Fast Recovery Mode (see 13.4.21) E.1.2

#### E.1.2  Changes in Clause 2 "Normative References"

Updated the following references cited in this document:
- 
UniPro 2.0's publication date
- 
JEDEC publication references are updated to their respective latest revision and publication date E.1.3

#### E.1.3  Changes in Features Already Defined in UFS 4.0

- 
VCCQ Absolute DC Max alignment to NAND interface standard (see 6.7)
- 
Defined the number of simultaneous operations allowed in RPMB (see 13.4.13)
- 
Added precision in Capacity Adjustment Factors (see 13.2.3 and 14.1.4.4)
- 
Authenticated Secure Write Protect Configuration Block Write LUN mismatch error in Advanced RPMB mode (see 12.4.7.4.5)
- 
13.4.18.5 sub-clause title changed from  Preserve User Space Option to User Space Modes Minor editorial clarifications were added, typographic errors were corrected, and minor formatting changes were made to comply with , JM7A, in Style Manual for Standards and Other Publications of JEDEC addition to what is summarized above.
