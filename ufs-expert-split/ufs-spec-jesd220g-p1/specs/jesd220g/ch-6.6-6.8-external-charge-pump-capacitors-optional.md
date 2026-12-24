---
spec: JESD220G
spec_version: "UFS 4.1"
section: "6.6-6.8"
title: "6.6 External Charge Pump Capacitors (Optional) ... 6.8 Absolute Maximum DC Ratings and Operating Conditions"
parent_sections: ["6 UFS Electrical: Clock, Reset, Signals And Supplies"]
pdf_pages: "50-53"
printed_pages: "30-33"
has_tables: true
figures: []
---

# 6.6 External Charge Pump Capacitors (Optional)

In order to produce memory devices that can accommodate a low voltage core supply (VCC=1.8 V) an internal charge pump circuit may be required. Charge pump circuit requires extra-sized passive components. An optional usage of external charge pump capacitors is provided. Figure 6.1 shows the electrical connections required in case of charge pump implementation that uses external capacitors.  Table 6.9 provides description of the capacitors to be used.


**Table 6.9 — Charge Pump Capacitors Description**
| Capacitor Name | Min | Typ | Max | Description |
|---|---|---|---|---|
| CCP-IN | TBD | 4.7uF | TBD | When charge pump is used, this capacitor is used as the charge pump input bypass capacitor. When charge pump is not used this capacitor is used as a bypass capacitor for the memory. |
| CCP-OUT | TBD | 4.7uF | TBD | Charge pump output bypass capacitor |
| CCP | TBD | 0.22uF | TBD | Charge pump flying capacitor |

The charge pump capacitors are optional for UFS devices. Table 6.10 specifies name and description of the balls for connecting external charge pump capacitors.


**Table 6.10 — Charge Pump Related Ball Names**
| Ball Name | Description |
|---|---|
| C+ | CCP capacitor’s positive terminal |
| C- | CCP capacitor’s negative terminal |
| CPOUT1, CPOUT2 | Charge pump output capacitor (2 balls)1 |
| NOTE 1 Two CPOUT balls are required to reduce inductance, improve ripple and transient response NOTE 2 The given capacitors shall be placed close to the memory device to minimize the inductance. As a guideline for package design, it is recommended to place the CP related balls close to each other and close to the edge of the package. |  |


### 6.7 ZQ Calibration Resistor (optional)

In order to produce memory devices that can accommodate high performance, ZQ calibration resistors may be required. A ZQ calibration resistor requires a passive component. An optional usage of external ZQ calibration resistors is provided. Figure 6.1 shows an example of the electrical connections needed if the ZQ calibration implementation uses external resistors.  Table 6.11 provides a description of the resistors to be used.


**Table 6.11 — ZQ Calibration Resistors Description**
| Resistor Name |  | Type Nominal | Accuracy | Description |
|---|---|---|---|---|
| RZQ1 | Input | Vendor specific | 1% | Optional resistor for device internal calibration |
| RZQ2 | Input | 300ohm | 1% | Optional resistor for NAND interface’s calibration |


### 6.8 Absolute Maximum DC Ratings and Operating Conditions

Stresses greater than those listed in Table 6.12 may cause permanent damage to the device. This is a stress rating only, and functional operation of the device at these or any other conditions above those indicated in the operational sections of this standard is not implied. Exposure to absolute maximum rating conditions for extended periods may affect reliability.


**Table 6.12 — Absolute Maximum DC ratings and Operating Conditions**
| Parameter | Symbol | Min | Max | Unit | Notes |
|---|---|---|---|---|---|
| Voltage on M-PHY signals |  | - 0.2 | 0.9 | V | 1 |
| Voltage on REF_CLK, RST_n signals |  | - 0.2 | 1.5 | V | 1 |
| VCC supply voltage | VCC | - 0.3 | 3.2 | V | 1 |
| VCCQ supply voltage | VCCQ | - 0.2 | 1.5 | V | 1 |
| VCCQ2 supply voltage | VCCQ2 | - 0.2 | 2.4 | V | 1 |
| Storage Temperature Standard | TSTG _STD | - 40 | 85 | °C | 2, 5 |
| Operating Temperature Standard | TOPER_STD | - 25 | 85 | °C | 3, 5 |
| Storage Temperature Extended | TSTG _EXT | - 40 | 105 | °C | 2, 4, 5 |
| Operating Temperature Extended | TOPER_EXT | - 40 | 105 | °C | 3, 4, 5 |
| NOTE 1 Voltage relative to VSS. NOTE 2 Storage Temperature is the package case surface temperature of the UFS device when power is not supplied. NOTE 3 Operating Temperature is the package case surface temperature of the UFS device when UFS device is operating. NOTE 4 This is supported only when the device supports Extended Temperature which is indicated by bit[6] of bUFSFeaturesSupport as ‘1’. NOTE 5 For device safety (e.g., keeping designed reliability characteristics of device), in case package case temperature exceeds defined temperature range, device may not guarantee proper operation. |  |  |  |  |  |

