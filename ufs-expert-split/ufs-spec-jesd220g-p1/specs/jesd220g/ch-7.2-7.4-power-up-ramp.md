---
spec: JESD220G
spec_version: "UFS 4.1"
section: "7.2-7.4"
title: "7.2 Power Up Ramp ... 7.4 UFS Device Power Modes and LU Power Condition"
parent_sections: ["7 Reset, Power-Up And  Power-Down"]
pdf_pages: "59-61"
printed_pages: "39-41"
has_tables: true
figures: ["7.6", "7.7"]
---

# 7.2 Power Up Ramp

During power up, VCC and VCCQ2 should be applied as described in the following.
- 
Ta is the point where VCCQ or VCCQ2 power supply first reaches 300 mV.
- 
After Ta is reached, VCCQ2 should be greater than VCCQ - 200 mV.
- 
VCC can be ramped up independently from VCCQ value or VCCQ2 value.
- 
While powering on the device, o RST_n signal should be kept low o REF_CLK signal should be between VSS and VCCQ.
Figure 7.6 shows three power up ramp examples: case A and case B meet the requirement, while case C violates it in the time interval from Ta to Tb (VCCQ2 is lower VCCQ - 200 mV).



|  |
|---|
| VCCQ tTbTa |
|  |
|  |

VCCQ2 is too low between Ta and Tb NOTE 1 The green band represents the voltage range between VCCQ-200 mV and VCCQ.

![Figure 7.6 — Power Up Ramps](images/fig-7-6.png)

**Figure 7.6 — Power Up Ramps**


### 7.3 Power Off Ramp

During power off, VCC and VCCQ2 should be removed as described as follows:
- 
Tx is the point where VCCQ or VCCQ2 power supply decreases under its minimum operating condition value specified (see Table 6.4).
- 
Tz is the point where VCCQ and VCCQ2 power supplies are below 300 mV.
- 
VCCQ2 should be greater than VCCQ - 200 mV between Tx and Tz.
- 
VCC can be ramped down independently from VCCQ value or VCCQ2 value.
- 
While powering off the device, RST_n signal and REF_CLK signal should be between VSS and VCCQ. Figure 7.7 shows three power down ramp examples: case A and case B meet the requirement, while case C violates it in the time interval from Tb to Tz.

|  |
|---|
|  |
| Tx Tz |
| Tx Tb Tz |

between Tb and Tz NOTE 1 The green band represents the voltage range between VCCQ-200 mV and VCCQ.

![Figure 7.7 — Power Off Ramps](images/fig-7-7.png)

**Figure 7.7 — Power Off Ramps**

The requirements described in this paragraph may not be met only in case of a sudden power off event. Uncontrolled power off should be avoided. A violation of the power off ramp requirement should not result in any corruption of stored data.

### 7.4 UFS Device Power Modes and LU Power Condition

