---
spec: M-PHY
spec_version: "v5.0"
section: "B.1"
title: "B.1 Test Pattern Generation"
parent_sections: ["Annex B Recommended Test Functionality (informative)"]
pdf_pages: "216-216"
printed_pages: "196-196"
has_tables: false
figures: ["65"]
---

# B.1 Test Pattern Generation

B.1.1

#### B.1.1 General Transmitter Test Approach

In order to perform transmitter signaling measurements such as amplitude (swing), rise and fall times, skew, jitter, etc, it is necessary for the M-PHY Device Under Test (DUT) to transmit known test patterns into a reference termination load. The signals observed at this reference load are captured using an oscilloscope, and measured for conformance. The reference termination may consist of an external fixture that contains a precision reference termination structure, which is then probed using high-bandwidth active probes. Or in some cases the oscilloscope itself may be used as the reference termination (in cases where a 100 Ω differential termination is required), in which case the signal is sent directly into the instrument, using coaxial cables. In the case of M-PHY technology, where signals must also be measured into an open (unterminated) termination, active probing must be used, as it is the only way to observe signals under these conditions. Active probing is also preferable for terminated measurements, as it allows the signal to be observed as close to the TX PINs as possible, and with minimal capacitive loading. An example transmitter test setup is shown in Figure 65, where the DUT is mounted on an SMA-based Test Vehicle Board (TVB), and is connected to a Reference Termination Board (RTB). Each signaling Lane is probed using two active differential probes.

![Figure 65 — Transmitter Test Setup](images/fig-65.png)

**Figure 65 — Transmitter Test Setup**

