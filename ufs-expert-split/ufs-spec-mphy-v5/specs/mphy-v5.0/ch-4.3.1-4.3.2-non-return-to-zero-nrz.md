---
spec: M-PHY
spec_version: "v5.0"
section: "4.3.1-4.3.2"
title: "4.3.1 Non-Return-to-Zero (NRZ) ... 4.3.2 Pulse Width Modulation"
parent_sections: ["4 Architecture and Operation", "4.3 Signaling Schemes"]
pdf_pages: "32-33"
printed_pages: "12-13"
has_tables: false
figures: ["3"]
---

# 4.3.1 Non-Return-to-Zero (NRZ)

For NRZ, each bit is represented by a period of either DIF-P or DIF-N, corresponding to a binary one or a binary zero, respectively. All bits are directly concatenated and have equal length.

#### 4.3.2 Pulse Width Modulation

The Pulse Width Modulation (PWM) scheme has self-clocking properties. Each bit consists of a combination of two sub-phases, a DIF-N followed by a DIF-P. One of the two sub-phases is longer than the other: TPWM_MAJOR > TPWM_MINOR, depending upon whether a binary one, or binary zero is being sent. The binary information is in the ratio of the duration of the DIF-N and DIF-P states. If the LINE state is DIF-P for the majority of the bit period, the bit is a binary one (PWM-b1). If the LINE state is DIF-N for the majority of the bit period, the bit is a binary zero (PWM-b0). Each bit period contains two edges, where the falling edge is at a fixed position and the rising edge position is modulated. This means that the PWM bit stream explicitly contains a bit clock with period TPWM, which equals the duration of one bit. TPWM may vary from bit to bit during a transmission within the limits specified in Section 5. The bit waveforms for this signaling technique are shown in Figure 3.

![Figure 3 — PWM Bit Waveforms and Bit Stream Example](images/fig-3.png)

**Figure 3 — PWM Bit Waveforms and Bit Stream Example**

M-PHY technology utilizes PWM signaling with FIXED-RATIO and FIXED-MINOR format. For the FIXED-RATIO format, the durations of TPWM_MAJOR and TPWM_MINOR are ideally two-thirds and one-third of the bit period, respectively. For the FIXED-MINOR format, the duration of TPWM_MINOR is specified as an absolute time duration, while TPWM_MAJOR scales with the bit period.
