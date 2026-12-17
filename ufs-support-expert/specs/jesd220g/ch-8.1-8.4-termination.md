---
spec: JESD220G
spec_version: "UFS 4.1"
section: "8.1-8.4"
title: "8.1 Termination ... 8.4 HS Burst"
parent_sections: ["8 UFS UIC Layer: MIPI M-PHY"]
pdf_pages: "77-78"
printed_pages: "57-58"
has_tables: false
figures: ["8.1"]
---

# 8.1 Termination

The M‐TX shall be terminated as defined in the “Termination Scheme” clause of the M‐PHY specification [MIPI-M-PHY]. The M‐RX shall include switchable differential termination. By default the M‐RX termination shall be off in PWM‐BURST state and may be turned on setting the proper MIPI Attribute. The termination shall be on by default in HS‐BURST state as un-terminated HS-BURST is not supported. There shall be no termination in SLEEP and STALL states. During DISABLE and HIBERNATE states M ‐TX drives High‐Z while M- RX terminates the lane by a 'Dif ‐Z keeper'. Dif‐Z keeper means M‐RX drives a weak differential zero on the lane.

![Figure 8.1 — Simplified Example for I/O Termination](images/fig-8-1.png)

**Figure 8.1 — Simplified Example for I/O Termination**

M‐RX of a SUBLINK in a LINK may have different termination settings. The supported termination settings are defined in the Capability Attributes in Table 8.1 and Table 8.2. The termination is controlled via the Configuration Attributes. The receiver termination resistance is defined in the M‐PHY specification. Timings of the termination enable and disable are defined in the M‐PHY specification.

### 8.2 Drive Levels

The M-PHY specification defines two drive amplitudes: the large amplitude (LA) and the small amplitude (SA). The UFS interface utilizes the large amplitude (LA). Every M-TX in every LINK will start communication with LA after power up or reset. SUBLINKS in a LINK shall communicate with same amplitude.

### 8.3 PHY State Machine

The UFS interface shall implement the Type I state machine. The M‐PHY specification defines two different signaling schemes for low‐speed mode (LS-MODE): Non‐ Return-to‐Zero (NRZ) and Pulse ‐Width‐Modulation (PWM). The UFS interface shall utilize the PWM signaling scheme in the LS-MODE as defined by the M ‐PHY specification for the State Machine Type I [MIPI M-PHY].

### 8.4 HS Burst

A UFS device shall support the HS‐GEAR1, HS‐GEAR2, HS-GEAR3, HS‐GEAR4 and HS-GEAR5. The supported gears are indicated in the Capability Attribute Table 8.1 and Table 8.2. SUBLINKS in a LINK may communicate with different HS‐GEAR or with PWM‐GEAR1. HS-GEAR1 is active after power up or reset, when the LSS pin is high.
