---
spec: JESD220G
spec_version: "UFS 4.1"
section: "6.9"
title: "6.9 AC and DC Operating Conditions"
parent_sections: ["6 UFS Electrical: Clock, Reset, Signals And Supplies"]
pdf_pages: "53-54"
printed_pages: "33-34"
has_tables: true
figures: ["6.8"]
---

# 6.9 AC and DC Operating Conditions

Table 6.13 shows the DC and AC voltage operating conditions for UFS.


**Table 6.13 — AC and DC Voltage Operating Conditions**
| Symbol | Low Freq Voltage Range (1)(3) (DC to 2MHz) |  |  |  | AC Noise voltage Range (2)(3) ( 2MHz ~ ) |  |
|---|---|---|---|---|---|---|
| UFS | Min | Typ | Max | Unit | Spec | Unit |
| VCC | 2.4 | 2.5 | 2.7 | V | Within ± 3% of the typical voltage | V |
| VCCQ | 1.14 | 1.2 | 1.26 | V |  | V |
| VCCQ2 | 1.70 | 1.8 | 1.95 | V |  | V |
| NOTE 1 DC to 2 MHz voltage range includes all noise measured at any UFS device VCC/VCCQ/VCCQ2 power ball, both DC and AC ripple fluctuations. NOTE 2 More than 2MHz, the AC noise shall be less than +/- 3% of the typical voltage measured at any UFS device VCC/VCCQ/VCCQ2 power ball. This AC noise specification is aligned to AC noise spec of the JEDEC NAND standard( JESD230D ) for standard and related product’s compatibility and interoperability. NOTE 3 The voltage including DC noise and AC noise should be between Min and Max voltage spec value in any case measured at any UFS device VCC/VCCQ/VCCQ2 power ball. Refer to the Figure 6.8 illustrating that the DC noises and AC noises shall be within the Min and Max voltage spec measured at any UFS device VCC/VCCQ/VCCQ2 power ball. |  |  |  |  |  |  |


![Figure 6.8 — DC and AC voltage Range for VCC/VCCQ/VCCQ2](images/fig-6-8.png)

**Figure 6.8 — DC and AC voltage Range for VCC/VCCQ/VCCQ2**

