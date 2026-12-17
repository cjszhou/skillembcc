---
spec: JESD220G
spec_version: "UFS 4.1"
section: "B.4"
title: "B.4 Test Setup"
parent_sections: ["Annex B (Informative) Reference Clock Measurement Procedure"]
pdf_pages: "523-524"
printed_pages: "503-504"
has_tables: false
figures: []
---

# B.4 Test Setup

Figure B.1 — Test Setup Note on the above setup.
- 
The DUT is connected to the DSO using low loss 50Ω SMA or equivalent lab grade cable.
- 
The cable measures the single-ended reference clock signal with respect to PCB ground (VSS).
- 
The DUT should be configured to transmit continuous reference clock signaling for consistency purpose.
- 
The DSO vertical gain should be optimized so that the signaling spans as much of the vertical height of the DSO screen as possible to reduce jitter measurement error.
- 
The DSO bandwidth should be limited to 2GHz, so that the DSO does not include unnecessary noise from higher bandwidth.
Annex C (Informative) Reference Clock Detection in HS-LSS : An Implementation Example
C.1

### C.1 Overview

This standard defines HS-LSS for faster initialization. In HS-LSS, the reference clock should be identified by device automatically. This application note outlines a method for the UFS device to easily identify the current reference clock frequency given by the host at M-PHY layer initialization stage. C.2

### C.2 Method Outline

1. The device has two counters, called SYS_CNT and REF_CNT, and reset those counters at the same time. 2. The SYS_CNT counter is clocked by the UFS device internal system clock SYS_CLK. 3. The REF_CNT counter is clocked by Reference Clock REF_CLK provided by the host. 4. Since the UFS device knows its internal system clock frequency, the UFS device can identify the reference clock frequency given by the host, based on the ratio of the counter value of SYS_CNT and REF_CNT.
Figure C.1 — REF CLK Frequency Detection in HS-LSS
