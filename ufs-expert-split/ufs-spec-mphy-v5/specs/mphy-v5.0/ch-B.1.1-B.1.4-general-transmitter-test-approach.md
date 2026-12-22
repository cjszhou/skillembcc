---
spec: M-PHY
spec_version: "v5.0"
section: "B.1.1-B.1.4"
title: "B.1.1 General Transmitter Test Approach ... B.1.4 Continuous vs. Burst Modes"
parent_sections: ["Annex B Recommended Test Functionality (informative)", "B.1 Test Pattern Generation"]
pdf_pages: "216-217"
printed_pages: "196-197"
has_tables: false
figures: ["65"]
---

# B.1.1 General Transmitter Test Approach

In order to perform transmitter signaling measurements such as amplitude (swing), rise and fall times, skew, jitter, etc, it is necessary for the M-PHY Device Under Test (DUT) to transmit known test patterns into a reference termination load. The signals observed at this reference load are captured using an oscilloscope, and measured for conformance. The reference termination may consist of an external fixture that contains a precision reference termination structure, which is then probed using high-bandwidth active probes. Or in some cases the oscilloscope itself may be used as the reference termination (in cases where a 100 Ω differential termination is required), in which case the signal is sent directly into the instrument, using coaxial cables. In the case of M-PHY technology, where signals must also be measured into an open (unterminated) termination, active probing must be used, as it is the only way to observe signals under these conditions. Active probing is also preferable for terminated measurements, as it allows the signal to be observed as close to the TX PINs as possible, and with minimal capacitive loading. An example transmitter test setup is shown in Figure 65, where the DUT is mounted on an SMA-based Test Vehicle Board (TVB), and is connected to a Reference Termination Board (RTB). Each signaling Lane is probed using two active differential probes.

![Figure 65 — Transmitter Test Setup](images/fig-65.png)

**Figure 65 — Transmitter Test Setup**

B.1.2

#### B.1.2 Test Patterns

Some transmitter measurements, e.g., rise and fall times, are typically performed on short repeating patterns consisting of a single repeated 10-bit code word, e.g., D30.7, D10.2, etc. Other measurements, such as transmitter jitter, are required to be performed on longer repeating patterns such as CJTPAT and CRPAT (see [INC01]). As a result, it is desirable for M-PHY devices to support a mode that allows a test pattern (up to 2320 bits in length for CJTPAT, and 1960 bits for CRPAT). For maximum flexibility, this mode should allow arbitrary sequences of validly encoded 8b10b 10-bit codewords up to several thousand bits in length. B.1.3

#### B.1.3 Signaling Type and Speed

Two types of signaling are used for an M-PHY implementation, NRZ and PWM. A Type-I MODULE uses NRZ signaling for HS transmission and uses PWM signaling for LS transmission. A Type-II MODULE uses NRZ signaling for LS and HS transmission. In addition, different speed ranges (GEARs) are defined for both HS and LS transmission. DUTs should provide a mechanism that allows both the signaling type and GEAR to be controlled for test purposes. B.1.4

#### B.1.4 Continuous vs. Burst Modes

Under normal operation, data transmission occurs in bursts, with power-saving states occurring between bursts. Most transmitter measurements can be performed on burst-mode signaling using a real-time oscilloscope. These instruments can capture individual burst waveforms, which can then be post-processed to extract the required measurements. Note that a second class of oscilloscope exists, known as a sampling oscilloscope, which requires a continuous, repeating pattern in order to observe and measure a signal. These instruments sample multiple instances of the same repeating waveform at different time offsets in order to build a picture of the transmitted signal. These types of instruments are typically capable of higher bandwidths and greater vertical precision than real-time oscilloscopes, however they require a continuous, repeating pattern, and cannot measure burst-mode signaling. In order to support the widest range of test instruments and greatest measurement flexibility, M-PHY devices should support both burst-based and continuous transmission modes for test pattern generation. B.1.5

#### B.1.5 Disconnect

Mechanisms may exist within the protocol to allow configuration of desired test modes and capabilities through the Physical Layer interface. However in these instances, capability must be provided that allows the DUT to remain in the configured test mode once the test mode has been entered, such that it may be disconnected from a protocol-aware LINK partner (that may have been used to perform all or part of the configuration), and reconnected to the test setup. This implies that the DUT maintains the configured transmitter test mode even when no signaling is present at the DUT's receiver. This functionality is often informally referred to as 'disconnect' in the test community, in that if a DUT supports “disconnect”, it will maintain its test modes after being disconnected from a LINK partner. M-PHY devices should support disconnect for all test modes.
