---
spec: M-PHY
spec_version: "v5.0"
section: "4.7.3"
title: "4.7.3 BURST MODEs and GEARs"
parent_sections: ["4 Architecture and Operation", "4.7 FSM State Descriptions"]
pdf_pages: "64-67"
printed_pages: "44-47"
has_tables: true
figures: ["16"]
---

# 4.7.3 BURST MODEs and GEARs


##### 4.7.3.1 HS-BURST

HS-BURST is the data transmission state of HS-MODE. HS-BURST starts from STALL on a transition to DIF-P. Data shall be 8b10b encoded in this mode and transmitted using NRZ signaling. After the last symbol of the BURST, a MODULE enters STALL state. Eye monitor measurement can be executed during HS-BURST, see Section 4.11 for details of Eye Monitor operation.

###### 4.7.3.1.1 HS-GEARs

A MODULE in HS-BURST shall only operate at the defined data rate, DRHS. There are two RATE series, A and B, where each step in the series scales by a factor of two, while the speed rate difference between the two RATE series is about 15%, as listed in Table 10. If the data rates of the two RATE series are pair-wise coupled for closest rates (~15%), these individual couples are denoted as GEARs. A MODULE shall support both RATEs of a GEAR. A MODULE supporting HS-MODE shall support HS-G1. If a higher GEAR is supported all lower GEARs shall be supported as well.


**Table 10 — HS BURST: RATE Series and GEARs**
| RATE A-series (Mbps) | RATE B-series1 (Mbps) |  | High-Speed GEARs |
|---|---|---|---|
| 1248 | 1459.2 | 1456.0 | HS-G1 (A/B) |
| 2496 | 2918.4 | 2912.0 | HS-G2 (A/B) |
| 4992 | 5836.8 | 5824.0 | HS-G3 (A/B) |
| 9984 | 11673.6 | 11648.0 | HS-G4 (A/B) |
| 19968 | 23347.2 | 23296.0 | HS-G5 (A/B) |

Note: 1. The B series introduced are to allow integer multiples of reference frequencies 19.2 MHz or 26 MHz.

##### 4.7.3.2 PWM-BURST

PWM-BURST is the data transmission state of LS-MODE of Type-I LINKs. PWM-BURST starts from SLEEP on the transition to DIF-P. Data shall be 8b10b encoded in this mode and transmitted using PWM signaling. After the last symbol of the BURST, a sequence of same-value PWM bits is added, which creates an 8b10b run-length violation on the LINE. For a sequence of PWM-b0 with a trailing PWM-b1, both M-RX and M-TX shall return to SLEEP state. See Table 9 for more details.

###### 4.7.3.2.1 PWM-GEARs

PWM-BURST has one PWM GEAR with a limited speed range. Table 11 lists all the PWM-GEAR rate range. Only PWM-G1 is mandatory. PWM-G1 spans a speed range of a factor of three. This allows a continuum of possible rates. For PWM-G1 FIXED-RATIO signaling shall be applied.


**Table 11 — PWM BURST GEAR**
| PWM-GEARs | Min. (Mbps) | Max. (Mbps) |
|---|---|---|
| PWM-G1 | 3 | 9 |


##### 4.7.3.3 System-clock Synchronous BURST (SYS-BURST)

SYS-BURST is the data transmission state of LS-MODE of Type-II LINKs. SYS-BURST starts from SLEEP on the transition to DIF-P. Data shall be 8b10b encoded in this mode and transmitted using reference-clock synchronous NRZ signaling. After the last symbol of the BURST, the LINE is driven to DIF-N state. The long DIF-N creates an 8b10b run-length violation which ends SYS-BURST and moves both M-RX and M-TX to SLEEP state. In this mode, MODULEs depend on a shared reference clock for transmission. The transmission rate in this mode shall be an integer division of the shared reference clock frequency, fSYS_REF. The reference clock may originate from an independent system clock or from one of the two devices in the LINK. An example of the latter case is shown in Figure 16, where the device providing the clock is located on the left hand side of the figure. This document only partially specifies this mode, as it also relies on the specifications of the reference clock, the timing relationship between the clock pin on the devices and the reference clock input of the MODULEs (PIF), and the timing between reference clock input of the MODULEs and the LINE signals. Section 5 contains an informative guideline for timing between reference clock and LINE signals. The overall timing specifications for this signaling scheme shall be covered by the protocol specification utilizing this mode.

| M-TX Buffer M-RX |  | M-RX Buffer M-TX |
|---|---|---|
|  |  |  |
|  | SysClk |  |
|  |  |  |
|  |  |  |
|  |  |  |


![Figure 16 — Bidirectional SYS BURST Clocking Example](images/fig-16.png)

**Figure 16 — Bidirectional SYS BURST Clocking Example**

