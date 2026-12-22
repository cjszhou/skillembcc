---
spec: M-PHY
spec_version: "v5.0"
section: "4.2.1-4.2.2"
title: "4.2.1 Termination Scheme ... 4.2.2 Signal Amplitudes"
parent_sections: ["4 Architecture and Operation", "4.2 LINE States"]
pdf_pages: "31-32"
printed_pages: "11-12"
has_tables: false
figures: ["2"]
---

# 4.2.1 Termination Scheme

An M-TX shall terminate both wires in the LINE with a characteristic impedance RSE_TX during any DIF-P or DIF-N state, both differentially as well as common-mode with respect to ground. The M-TX can have a larger resistance during SLEEP and STALL as described in Section 5.1.1.3 as RSE_PO_TX. An M-RX does not always terminate the LINE, but certain options such as HS-MODE require support for terminated operation. Therefore, an M-RX including these options shall include a switchable differential LINE termination. The M-RX termination condition are optionally indicated in the electrical parameter and LINE state name by a subscript RT (Resistively Terminated) or NT (Not Terminated). For example, DIF-PRT is a DIF-P state with receiver termination enabled. Figure 2 shows an example of a LINE termination scheme. The electrical characteristics of LINE states and terminations are specified in Section 5.

![Figure 2 — Example I/O Termination](images/fig-2.png)

**Figure 2 — Example I/O Termination**


#### 4.2.2 Signal Amplitudes

All communication is based on low-swing, DC-coupled, differential signaling. The LINE driver in an M-TX may support two drive strengths, Large Amplitude (LA) and Small Amplitude (SA), resulting in different signal amplitudes. Detailed electrical level specifications are provided in Section 5. Drivers can support either one of these two, or both, amplitudes. If both amplitudes are supported, Large Amplitude shall be the default configuration setting. An M-RX is able to receive both amplitudes if an appropriate interconnect is used according to the guidelines in Section 6. Signal amplitudes are optionally indicated in parameter names by an “LA” or an “SA” subscript.
