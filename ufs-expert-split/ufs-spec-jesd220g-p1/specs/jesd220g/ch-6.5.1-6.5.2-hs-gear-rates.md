---
spec: JESD220G
spec_version: "UFS 4.1"
section: "6.5.1-6.5.2"
title: "6.5.1 HS Gear Rates ... 6.5.2 Host Controller Requirements for Reference Clock Generation"
parent_sections: ["6 UFS Electrical: Clock, Reset, Signals And Supplies", "6.5 Reference Clock (cont’d)"]
pdf_pages: "48-50"
printed_pages: "28-30"
has_tables: true
figures: ["6.5", "6.6", "6.7"]
---

# 6.5.1 HS Gear Rates

Table 6.7 defines the data rate values for the two rate series with respect REF_CLK frequency value (fref).


**Table 6.7 — HS-BURST Rates**
| HS-GEAR | Rate A-series | Rate B-series |  | Unit |
|---|---|---|---|---|
|  | fref | fref |  |  |
|  | 19.2 / 26.0 / 38.4 / 52.0 | 19.2 / 38.4 | 26.0 / 52.0 | MHz |
| HS-GEAR1 | 1248 (2) | 1459.2 | 1456.0 | Mbps |
| HS-GEAR2 | 2496 | 2918.4 | 2912.0 | Mbps |
| HS-GEAR3 | 4992 | 5836.8 | 5824.0 | Mbps |
| HS-GEAR4 | 9984 | 11673.6 | 11648.0 | Mbps |
| HS-GEAR5 | 19968 | 23347.2 | 23296.0 | Mbps |
| NOTE 1 “Mbps” indicates 1,000,000 bits per second. NOTE 2 1248 Mbps with fref = 38.4 MHz may be obtained using a prescaler. fref * M /P, M = 65 (PLL multiplier), P = 2 (Prescaler). |  |  |  |  |


#### 6.5.2 Host Controller Requirements for Reference Clock Generation



**Table 6.8 — Host Controller Reference Clock Parameters**
| Parameter | Symbol | Min | Max | Unit | NOTEs |
|---|---|---|---|---|---|
| DC Output High Voltage | VOH | 0.75 * VCCQ |  | V | 1, 2 |
| DC Output Low Voltage | VOL |  | 0.25 * VCCQ | V | 1, 2 |
| Output Clock Rise Time | tORISE |  | 2 | ns | 3 |
| Output Clock Fall Time | tOFALL |  | 2 | ns | 3 |
| Test Load Impedance | RLTest | 100 |  | kΩ | 1, 4, 5 |
|  | CLTest | 20 |  | pF | 1, 4, 5 |
| NOTE 1 Output load resistive and capacitance component are defined as 20 pF shunted by 100 KΩ. REF_CLK TX 20pF VRefClk 100KΩ VSS NOTE 2 Figure 6.6 shows Output driver and Input receiver levels. REF_CLK driver AC voltage (e.g., ring back) shall be kept inside Output Voltage limit. VCCQ MAX TX Output High RX Input High VOH, MIN VIH, MIN RX Threshold Region VIL, MAX VOL, MAX RX Input Low TX Output Low VSS Transmitter Receiver |  |  |  |  |  |


![Figure 6.5 — Test Load Impedance](images/fig-6-5.png)

**Figure 6.5 — Test Load Impedance**


![Figure 6.6 — Output Driver and Input Receiver Levels](images/fig-6-6.png)

**Figure 6.6 — Output Driver and Input Receiver Levels**

6.4.2 NOTE 3 Clock rise time and clock fall time shall be measured from 20% to 80% of the window defined by VOL,MAX and VOH,MIN.

![Figure 6.7 — Clock Output Levels, Rise Time and Fall Time](images/fig-6-7.png)

**Figure 6.7 — Clock Output Levels, Rise Time and Fall Time**

NOTE 4 Including transmitter output, Tx package, interconnect, Rx package and Rx input impedance NOTE 5 The Test Load Impedance is placed at the output of the driver, with the shortest interconnect.
