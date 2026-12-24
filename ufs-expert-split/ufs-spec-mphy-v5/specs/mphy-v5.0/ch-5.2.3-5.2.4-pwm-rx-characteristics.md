---
spec: M-PHY
spec_version: "v5.0"
section: "5.2.3-5.2.4"
title: "5.2.3 PWM-RX Characteristics ... 5.2.4 SYS-RX Characteristics"
parent_sections: ["5 Electrical Characteristics", "5.2 M-RX Characteristics"]
pdf_pages: "126-129"
printed_pages: "106-109"
has_tables: true
figures: ["47"]
---

# 5.2.3 PWM-RX Characteristics

This section contains the timing characteristics specific to a PWM-RX which are not covered by the common M-RX characteristics in Section 5.2.1. The PWM signaling scheme is defined in Section 4.3.2.

##### 5.2.3.1 Differential Receiver Input Voltage

The minimum value of VDIF_RX, as described in Section 5.2.1.2, defines the minimum instantaneous differential input voltage amplitude at the M-RX PINs.

##### 5.2.3.2 PWM Bit Duration, Bit Duration Tolerance, and Ratio

The PWM receive bit duration TPWM_RX is defined as the duration between zero crossings of two consecutive falling edges of a differential signal at the PWM-RX input. TPWM_MINOR_RX, TPWM_MAJOR_RX, and TPWM_RX are shown in Figure 47. The PWM receive bit duration TPWM_RX is, for all PWM GEARs, the sum of its durations TPWM_MINOR_RX and TPWM_MAJOR_RX, as shown in the following equation:
= + TPWM_RX TPWM_MINOR_RX TPWM_MAJOR_RX (Equation 38)
The limits of TPWM_RX are, for all PWM GEARs, identical to the limits of TPWM_TX.

![Figure 47 — RX Minor and Major Duration in a PWM Signal](images/fig-47.png)

**Figure 47 — RX Minor and Major Duration in a PWM Signal**

TPWM_MINOR_RX and TPWM_MAJOR_RX are determined by TPWM_RX and the PWM receive ratio kPWM_RX for PWM-G1. kPWM_RX is defined as the ratio of TPWM_MAJOR_RX and TPWM_MINOR_RX of one PWM bit, as shown in following equation:
TPWM_MAJOR_RX = ----------------------------------------- kPWM_RX TPWM_MINOR_RX (Equation 40)
The PWM receive bit duration tolerance, TOLPWM_RX, is the allowed tolerance of an instantaneous PWM bit duration, TPWM_RX(i), in PWM-MODE. TOLPWM_RX is defined as the ratio of TPWM_RX(i) and the average of N PWM receive bit durations in PWM-MODE, as shown in the following equation:
TPWM_RX i( ) = ------------------------------------------- TOLPWM_RX N 1 ∑ N--- TPWM_RX j( ) = 1 j (Equation 41)
where N is a defined number of PWM bits, and i is in the range of 1 to N. While the TPWM_RX range is wide for a PWM GEAR, TOLPWM_RX limits the variation of TPWM_RX(i) during PWM-MODE. A PWM-RX shall detect a PWM input signal with a PWM receive bit duration, TPWM_RX, in the specified range of the operational PWM GEAR during a PWM-BURST. For PWM-G1, the PWM receive ratio kPWM_RX shall be in the specified range for each PWM bit. A PWM-RX shall detect a PWM input signal with PWM receive bit duration tolerance in the limits of TOLPWM_RX.

##### 5.2.3.3 Rise and Fall Time

The PWM-RX rise and fall times, TR_PWM_RX and TF_PWM_RX, respectively, are defined as transition times between the 20% and 80% signal levels of the differential PWM-RX input signal with an amplitude of VDIF_RX. A PWM-RX shall detect a PWM input signal with rise and fall times that comply with the limits of TR_PWM_RX and TF_PWM_RX.

##### 5.2.3.4 LANE-to-LANE Skew

The PWM-RX LANE-to-LANE skew TL2L_SKEW_PWM_RX is defined as the time between the zero crossings of the falling edges of the differential input signal VDIF_RX(t) at any two PWM-RXs in one SUB-LINK when test patterns are applied at both PWM-RX PINs. The value of TL2L_SKEW_PWM_RX is outside the scope of this document. If required, it shall be defined in the protocol specification.

##### 5.2.3.5 PWM-RX Parameters

The timing parameters of the PWM-RX are shown in Table 22.


**Table 22 — PWM-RX Parameters**
| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| PWM-RX Timing |  |  |  |  |
| TPWM_G1_RX | 1 9-- | 1 3-- | µs | PWM receive bit duration in PWM-G1. Defined for CJTPAT. See Section 5.2.3.2. |
| TOLPWM_RX | 0.82 | 1.18 | – | PWM receive bit duration tolerance. Defined for CJTPAT in PWM-MODE. See Section 5.2.3.2. |
| N | 50 | 50 | – | Number of PWM bits. Sequence length for TOLPWM_RX and TOLPWM_G1_LR_RX. See Section 5.2.3.2. |
| kPWM_RX | 0.60 --------- 0.40 | 0.75 --------- 0.25 | – | PWM receive ratio for PWM-G1. Defined for CJTPAT. See Section 5.2.3.2. |
| TR_PWM_RX | – | 0.14 | TPWM_RX | Rise time defined for CJTPAT. |
| TF_PWM_RX | – | 0.14 | TPWM_RX | Fall time defined for CJTPAT. |

Note: 1. Measurements based on accumulative eye diagram.

#### 5.2.4 SYS-RX Characteristics

This section contains the timing characteristics specific to a SYS-RX which are not covered by the common M-RX characteristics in Section 5.2.1.

##### 5.2.4.1 LANE-to-LANE Skew

The SYS-RX LANE-to-LANE skew TL2L_SKEW_SYS_RX is defined as the time between the zero crossings of the differential input signal VDIF_RX(t) at any two SYS-RXs in one SUB-LINK when test patterns are applied at both SYS-RX pins. The value of TL2L_SKEW_SYS_RX is outside the scope of this document. If required, it shall be defined in the protocol specification.

##### 5.2.4.2 Setup and Hold Times

Some parameters of the SYS-BURST mode have to be defined by the protocol specification, as described in Section 5.1.4.3. The setup and hold times of the data signal at the SYS-RX input with respect to the reference clock signal belong to the parameters which are defined in the protocol specification. The zero crossing of the differential signal at the SYS-RX input is used as reference timing point for such a definition. Thus, Interoperability in SYS-BURST mode is partly ensured by the protocol specification.
