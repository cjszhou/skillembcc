---
spec: M-PHY
spec_version: "v5.0"
section: "5.1.3-5.1.4"
title: "5.1.3 PWM-TX Characteristics ... 5.1.4 SYS-TX Characteristics"
parent_sections: ["5 Electrical Characteristics", "5.1 M-TX Characteristics"]
pdf_pages: "102-107"
printed_pages: "82-87"
has_tables: true
figures: ["35"]
---

# 5.1.3 PWM-TX Characteristics

This section contains timing characteristics specific to a PWM-TX which are not covered by the common M-TX characteristics in Section 5.1.1. The PWM signaling scheme is defined in Section 4.3.2.

##### 5.1.3.1 PWM Bit Duration, Bit Duration Tolerance, and Ratio

A PWM bit consists out of a DIF-N LINE state followed by a DIF-P LINE state, which are either signaled for the minor duration TPWM_MINOR_TX or for the major duration TPWM_MAJOR_TX. The durations TPWM_MINOR_TX and TPWM_MAJOR_TX are defined as the time between the zero crossings of the differential output signal. The PWM transmit bit duration TPWM_TX is defined as the duration between zero crossings of two consecutive falling edges of a differential signal at the PWM-TX output. TPWM_MINOR_TX, TPWM_MAJOR_TX, and TPWM_TX are shown in Figure 35. The PWM transmit bit duration TPWM_TX is for all PWM GEARs the sum of its durations TPWM_MINOR_TX and TPWM_MAJOR_TX, as shown in the following equation:
= + TPWM_TX TPWM_MINOR_TX TPWM_MAJOR_TX (Equation 20)

![Figure 35 — TX Minor and Major Duration in a PWM Signal](images/fig-35.png)

**Figure 35 — TX Minor and Major Duration in a PWM Signal**

TPWM_MINOR_TX and TPWM_MAJOR_TX are determined by TPWM_TX and the PWM transmit ratio kPWM_TX for PWM-G1. kPWM_TX is defined as the ratio of TPWM_MAJOR_TX and TPWM_MINOR_TX of one PWM bit, as shown in the following equation: TPWM_MAJOR_TX = ---------------------------------------- kPWM_TX TPWM_MINOR_TX (Equation 21)
The PWM transmit bit duration tolerance, TOLPWM_TX, is the allowed tolerance of an instantaneous PWM bit duration, TPWM_TX(i), in PWM-MODE. TOLPWM_TX is defined as the ratio of TPWM_TX(i) and the average of N PWM transmit bit durations in PWM-MODE, as shown in the following equation: TPWM_TX i( ) = ------------------------------------------- TOLPWM_TX N 1 ∑ N--- TPWM_TX j( ) = 1 j (Equation 22) where N is a defined number of PWM bits, and i is in the range of 1 to N.
While the TPWM_TX range is wide for a PWM GEAR, TOLPWM_TX limits the variation of TPWM_TX(i). A PWM-TX shall output a PWM signal with PWM transmit bit duration, TPWM_TX, in the specified range of the operational PWM-GEAR during a PWM-BURST. For PWM-G1 the PWM transmit ratio kPWM_TX shall be in the specified range for each PWM bit. A PWM-TX shall output a PWM signal with PWM transmit bit duration tolerance in the limits of TOLPWM_TX.

##### 5.1.3.2 Rise and Fall Time

The PWM-TX rise and fall times, TR_PWM_TX and TF_PWM_TX, respectively, are defined as transition times between the 20% and 80% signal levels of the differential PWM-TX output signal with an amplitude of VDIF_DC_TX, when driving a reference load RREF_NT. The rise and fall times of a PWM-TX shall comply with the limits of TR_PWM_TX and TF_PWM_TX.

##### 5.1.3.3 LANE-to-LANE Skew

The PWM-TX LANE-to-LANE skew TL2L_SKEW_PWM_TX is defined as the time between the zero crossings of the falling edges of the differential output signals VDIF_TX(t) of any two PWM-TXs in one SUB-LINK, when both PWM-TX drive a test pattern into identical reference loads RREF_RT or RREF_NT. The value of TL2L_SKEW_PWM_TX is outside the scope of this document. If required, it shall be defined in the protocol specification.

##### 5.1.3.4 PWM-TX Parameters

The timing parameters specific to a PWM-TX are summarized in Table 17.


**Table 17 — PWM-TX Parameters**
| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| TPWM_G1_TX | 1 9-- | 1 3-- | µs | PWM transmit bit duration in PWM-G1. Defined for RREF_NT1 and CRPAT. See Section 5.1.3.1. |
| TOLPWM_TX | 0.90 | 1.10 | – | PWM transmit bit duration tolerance. Defined for RREF_NT1 and CRPAT in PWM-MODE. See Section 5.1.3.1. |
| N | 50 | 50 | – | Number of PWM bits. Sequence length for TOLPWM_TX and TOLPWM_G1_LR_TX. See Section 5.1.3.1. |
| kPWM_TX | 0.63 --------- 0.37 | 0.72 --------- 0.28 | – | PWM transmit ratio for PWM-G1. Defined for RREF_NT1 and CRPAT. See Section 5.1.3.1. |
| TR_PWM_TX | – | 0.070 |  | TPWM_TX Rise time. Defined for RREF_NT1 and CRPAT. See Section 5.1.3.2. |
| TF_PWM_TX | – | 0.070 |  | TPWM_TX Fall time. Defined for RREF_NT1 and CRPAT. See Section 5.1.3.2. |

Note: 1. External reference load RREF_NT and capacitances at TXDP and at TXDN within the limit of CPIN_RX. If terminated state is supported external reference load RREF_RT and a reference impedance ZREF_RT which conforms to SRLREF_RT has to be verified additionally.

#### 5.1.4 SYS-TX Characteristics

This section contains timing characteristics specific to a SYS-TX which are not covered by the common M-TX characteristics in Section 5.1.1.

##### 5.1.4.1 Rise and Fall Times

The SYS-TX rise and fall times, TR_SYS_TX and TF_SYS_TX, respectively, are defined as transition times between the 20% and 80% signal levels of the differential SYS-TX output signal, with an amplitude of VDIF_DC_TX, when driving a repetitive D.30.3 symbol sequence into reference load RREF_NT. The rise and fall times of a SYS-TX shall comply with the limits of TR_SYS_TX and TF_SYS_TX.

##### 5.1.4.2 LANE-to-LANE Skew

The SYS-TX LANE-to-LANE skew TL2L_SKEW_SYS_TX is defined as the time between the zero crossings of the differential output signals VDIF_TX(t) of any two SYS-TXs in one SUB-LINK, when both SYS-TX drive a test pattern into identical reference loads RREF_RT or RREF_NT. The value of TL2L_SKEW_SYS_TX is outside the scope of this document. If required, it shall be defined in the protocol specification.

##### 5.1.4.3 Data-to-Clock Skew

A system synchronous clocking scheme is used in the SYS-BURST mode, an example of which is shown in Figure 16. Since the reference clock is not considered to be a part of an M-PORT, definition of the clock characteristics is outside the scope of this specification. Parameters like the reference clock frequency, the duty cycle distortion of the reference clock signal, or the rise and fall times of the reference clock signal have to be covered in the protocol specification utilizing the M-PHY technology. The data-to-clock skew between the data signals of a SYS-TX and the reference clock signal has also to be defined in the protocol specification, such that no unnecessary limitations for the clocking scheme or system timing are put forth by this specification. This leaves maximum flexibility to the protocol specification, which only has to adhere to the zero crossing of the SYS-TX output signal, when it is driving a reference load RREF_RT or RREF_NT, as reference timing point for such a definition. The data-to-clock skew has to be defined for both SUB-LINKs. Interoperability in SYS-BURST mode thus has partly to be ensured by the protocol specification. There might be applications for which a data-to-clock skew cannot be defined, e.g. in case of an external reference clock signal. In such a case, the propagation delay between the external reference clock signal and the SYS-TX data signals has to be defined in the protocol specification.

##### 5.1.4.4 SYS-TX Parameters

The timing parameters specific to a SYS-TX are summarized in Table 18.


**Table 18 — SYS-TX Parameters**
| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| TR_SYS_TX | – | 0.20 | UISYS | Rise time. Defined for RREF_NT1 and test pattern2. See Section 5.1.4.1. |
| TF_SYS_TX | – | 0.20 | UISYS | Fall time. Defined for RREF_NT1 and test pattern2. See Section 5.1.4.1. |

Note: 1. External reference load RREF_NT and capacitances at TXDP and at TXDN within the limit of CPIN_RX. If terminated state is supported external reference load RREF_RT and a reference impedance ZREF_RT which conforms to SRLREF_RT has to be verified additionally. 2. Repetitive sequence of D.30.3 symbols to be used for test. Such a sequence is part of CJTPAT.
