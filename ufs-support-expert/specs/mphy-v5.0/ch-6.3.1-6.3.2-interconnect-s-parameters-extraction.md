---
spec: M-PHY
spec_version: "v5.0"
section: "6.3.1-6.3.2"
title: "6.3.1 Interconnect S-parameters Extraction ... 6.3.2 Simulation Environment Setup"
parent_sections: ["6 Electrical Interconnect (Informative)", "6.3 Methodology Guidance for Validating a LANE"]
pdf_pages: "136-139"
printed_pages: "116-119"
has_tables: false
figures: ["50", "51"]
---

# 6.3.1 Interconnect S-parameters Extraction

Interconnect S-parameters should be taken over the entire signaling spectral range, which extends from the Low Speed minimal bit rate to more than five times fU_RX of the highest supported GEAR. Both near and far end return loss, as well as forward and reverse insertion loss, should be measured since most simulation tools require a complete mixed-mode S-parameter representation.

#### 6.3.2 Simulation Environment Setup

A simple end-to-end simulation environment is illustrated in Figure 50. The environment includes an M-TX model, LINE model using interconnect S-parameters, an M-RX model, and stress pattern. A single LANE environment suffices for a topology with minimal crosstalk. Otherwise, the simulation environment needs to include noise source and noise target components as shown in Figure 51. At a minimum, the M-TX behavioral model should have an ideal source and consider all transmitter specification parameters listed in Section 5.1 to accommodate worst case simulations over the whole parameter range. Moreover, a realistic M-TX model should include package parasitic elements. Some parameters need to be simulated over their minimum to maximum range in order to guarantee worst case voltage and time margins for a particular interconnect. For example, VDIF_TX produces worst case eye margins when set to a minimum and at the same time produces low crosstalk. The test pattern needs to provide worst case results while conforming to 8b10b coding rules. The simulation environment should use CJTPAT since most M-PHY electrical parameters are derived from it. Other test patterns that create different stress conditions should also be considered. When the simulation environment is composed of several LANEs, either the same time-shifted pattern, or different patterns, can be used for individual LANEs.

![Figure 50 — Single LANE Simulation Environment](images/fig-50.png)

**Figure 50 — Single LANE Simulation Environment**


![Figure 51 — Multiple LANE Simulation Environment](images/fig-51.png)

**Figure 51 — Multiple LANE Simulation Environment**

This page intentionally left blank.
