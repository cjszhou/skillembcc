---
spec: JESD220G
spec_version: "UFS 4.1"
section: "6.1-6.2"
title: "6.1 UFS Signals ... 6.2 Reset Signal and LSS Signal"
parent_sections: ["6 UFS Electrical: Clock, Reset, Signals And Supplies"]
pdf_pages: "40-43"
printed_pages: "20-23"
has_tables: true
figures: ["6.1"]
---

# 6.1 UFS Signals

Figure 6.1 represents a conceptual drawing of UFS device. Utilization of internal regulators and connection of those to different parts of the sub-system may differ per implementation.
NOTE 1 The memory core power supply may be connected to VCC power supply ball, or the VCC regulator output, while it is connected to the charge pump output if VCC =1.8 V and the memory requires 2.5 V core power supply. NOTE 2 The memory IO may consume power from any power supply: VCC, VCCQ or VCCQ2. NOTE 3 C CP-IN, CCP and CCP-OUT may be required only when internal charge pump is used.

![Figure 6.1 — Conceptual UFS Device Block Diagram](images/fig-6-1.png)

**Figure 6.1 — Conceptual UFS Device Block Diagram**



**Table 6.1 — Signal Name and Definitions**
| Name | Type | Description |
|---|---|---|
| VCC | Supply | Supply voltage for the memory devices |
| VCCQ | Supply | Supply voltage used typically for the memory controller and optionally for the PHY interface, the memory IO, and any other internal very low voltage block |
| VCCQ2 | Supply | Supply voltage used typically for the PHY interface and the memory controller and any other internal low voltage block |
| VDDiQ (1) | Input | Input terminal to provided bypass capacitor for VCCQ internal regulator |
| VDDiQ2 (1) | Input | Input terminal to provide bypass capacitor for VCCQ2 internal regulator |
| VDDi (1) | Input | Input terminal to provide bypass capacitor for VCC internal regulator |
| VSS | Supply | Ground |
| RST_n | Input | Input hardware reset signal. This is an active low signal |
| REF_CLK | Input | Input reference clock. When not active, this signal should be pull-down or driven low by the host SoC. |
| Differential input signals into UFS device from the host |  |  |
| DIN_t or DIN0_t (2) DIN_c or DIN0_c (2) | Input | Downstream data lane 0. DIN_t is the positive node of the differential signal. |
| DIN1_t (2), DIN1_c (2) | Input | Downstream data lane 1. |
| Differential output signals from the UFS device to the host |  |  |
| DOUT_t or DOUT0_t (3) DOUT_c or DOUT0_c (3) | Output | Upstream data lane 0. DOUT_t is the positive node of the differential signal. |
| DOUT1_t (3), DOUT1_c (3) | Output | Upstream data lane 1. |
| C+ | Input | Optional charge pump capacitor, positive terminal. For more information, please refer to 6.6 |
| C- | Input | Optional charge pump capacitor, negative terminal. For more information, please refer to 6.6 |
| CPOUT1, CPOUT2 | Input | Optional Charge pump output capacitor terminal. For more information, please refer to 6.6 |
| LSS(4) | Input | Input Link Startup Sequence (LSS) mode. 0: low speed link startup sequence (LS-LSS)<br>1: high speed link startup sequence (HS-LSS) This pin may be directly driven by the host or connected to external pull-up or pull-down according to the selected Link Startup Sequence mode. This value is expected to be fixed before RST_n is high to determine the Link Startup mode. |
| RZQ1/RZQ2 | Input | External Calibration Resistor (optional). Refer to datasheet to determine if resistors are needed. |
| NOTE 1 If there is no internal regulator requiring output capacitor then VDDi pins should be internally connected as follows: VDDi to VCC, VDDiQ to VCCQ, and VDDiQ2 to VCCQ2. NOTE 2 DIN0_t/_c and DIN1_t/_c apply if the device has two downstream lanes. NOTE 3 DOUT0_t/_c and DOUT1_t/_c apply if the device has two upstream lanes. NOTE 4 HS-LSS mode support is optional and LS-LSS mode support is mandatory. Refer to the vendor datasheet to determine if HS-LSS mode is supported or not. Based on HS-LSS support, a system vendor could connect LSS to establish the link in either LS-LSS or HS-LSS mode. |  |  |

It is recommended to apply [HBM-MM] and [CDM] to all signals described in Table 6.1. See Table 6.2 for ESD specification This standard does not require use of the Machine Model for ESD qualification.


**Table 6.2 — Electrostatic Discharge Sensitivity Characteristics**
| Parameter | Symbol | Min | Max | Unit | NOTEs |
|---|---|---|---|---|---|
| Human body model (HBM) | ESDHBM | 1000 | - | V | 1 |
| Charged-device model (CDM) | ESDCDM | 250 | - | V | 2 |
| NOTE 1 Refer to ESDA/JEDEC Joint Standard JS-001-2024 for HBM measurement procedures. NOTE 2 Refer to ESDA/JEDEC Joint Standard JS-002-2022 for CDM measurement procedures. |  |  |  |  |  |


### 6.2 Reset Signal and LSS Signal

To meet the requirements of the JEDEC Standard [JESD8-12A], the RST_n and LSS signal voltages shall be within the specified ranges for VCCQ in Table 6.3.


**Table 6.3 — Reset Signal and LSS Signal Electrical Parameters**
| Parameter | Symbol | Min | Max | Unit | Notes |
|---|---|---|---|---|---|
| Input HIGH voltage | VIH | 0.65*VCCQ | VCCQ+0.3 | V | For VCCQ as defined in Table 6.4 |
| Input LOW voltage | VIL | VSS-0.3 | 0.35*VCCQ | V | For VCCQ as defined in Table 6.4 |
| Input Capacitance | Cin |  | 10 | pF |  |
| Input leakage Current | Ilkg |  | 10 | µA |  |

