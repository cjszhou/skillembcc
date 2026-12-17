---
spec: M-PHY
spec_version: "v5.0"
section: "5.2.1"
title: "5.2.1 Common M-RX Characteristics"
parent_sections: ["5 Electrical Characteristics", "5.2 M-RX Characteristics"]
pdf_pages: "107-115"
printed_pages: "87-95"
has_tables: true
figures: ["36", "37", "38", "39", "40", "41"]
---

# 5.2.1 Common M-RX Characteristics

The common electrical and timing characteristics of an M-RX are defined in this section, which also contains the PIN and signal definitions. The common M-RX characteristics apply to the HS-RX, PWM-RX, and SYS-RX FUNCTIONs.

##### 5.2.1.1 PIN, Signal, and Reference Characteristic Definitions

RXDP and RXDN are the input PINs of the M-RX. RXDP is defined as the positive input PIN and RXDN as the negative input PIN. VRXDP(t) and VRXDN(t) are defined as the voltage signals at these PINs with respect to ground. VRXDP and VRXDN are defined as the voltage amplitudes of the VRXDP(t) and VRXDN(t) signals, respectively. IRXDP(t) and IRXDN(t) are defined as the input currents flowing into RXDP and RXDN, respectively. IRXDP and IRXDN are defined as the current amplitudes of the IRXDP(t) and IRXDN(t) signals, respectively. IRXPN(t) is defined as the current, which flows from RXDP to RXDN, in case the termination resistor is enabled. IRXPN is defined as the current amplitude of IRXPN(t). The PIN voltages and currents are shown in Figure 36.

![Figure 36 — PIN Voltages and PIN Currents of an M-RX](images/fig-36.png)

**Figure 36 — PIN Voltages and PIN Currents of an M-RX**

The M-RX contains a differential line receiver that supports the detection of M-TX signals having Large Amplitude as well as Small Amplitude. An M-RX has to support only FUNCTIONs required for the targeted application. An M-RX may contain a switchable differential termination resistor RDIF_RX between its input PINs RXDP and RXDN for improving the signal integrity. Section 4.7.2 defines when RDIF_RX shall be enabled or disabled. When RDIF_RX is enabled, the M-RX is terminated, otherwise it is unterminated.

![Figure 37 — M-RX Implementation Example](images/fig-37.png)

**Figure 37 — M-RX Implementation Example**

A simplified diagram of an example implementation using a PMOS input stage is shown in Figure 37. The common-mode voltage of the LINE has to remain in the common-mode voltage limits upon switching of the termination resistor. This is achievable through an AC ground at the center tap of the termination resistor, for example, by use of a capacitor. To mitigate additional channel induced ISI at HS-G4 and HS-G5 data rates, an HS-RX can utilize reference equalization in the form of a first-order continuous-time linear equalizer (CTLE) followed by a 1-tap decision feedback equalizer (DFE). The CTLE characteristics are defined by the following transfer function: + ADCwP1wP2 s wz = ------------------------------ ---------------------------------------------- H s( ) + + wz s wP1 ) s wP2 ( ( ) (Equation 23) where ADC is the DC gain, ω = 2πf, fz, is the zero, fP1 is the first pole, and fP2 is the second pole. Figure 38 shows various valid CTLE transfer function curves. Figure 38 shows examples of CTLE frequency responses, when the CTLE parameters are chosen within the limits defined in Table 19.
Frequency (Hz)

![Figure 38 — Examples of CTLE Frequency Responses](images/fig-38.png)

**Figure 38 — Examples of CTLE Frequency Responses**

The DFE characteristics are defined by the following equation:
yk = xk + VDFE_RX yk = xk – d1sgn(yk-1) (Equation 24)
where yk is the output voltage signal of the DFE, xk is the input voltage signal to the DFE, VDFE_RX is the DFE feedback voltage signal, k is the sample index of a data bit and d1 is the DFE feedback coefficient. Figure 39 illustrates the Reference DFE diagram.
-d1

![Figure 39 — Reference DFE Diagram](images/fig-39.png)

**Figure 39 — Reference DFE Diagram**

The sinusoidal jitter tolerance of an M-RX in HS-MODE is specified by means of a sinusoidal jitter tolerance mask with a corner frequency fC_HS_RX. Jitter is integrated up to the upper RX cut-off frequency fU_RX. The lower cut-off frequency fSJ4_RX is defined for the short term jitter of an M-RX. fC_HS_RX is also the corner frequency of the receiver jitter tolerance. Discrete test frequencies fC_HS_RX, fSJ2_RX, fSJ3_RX and fSJ4_RX are defined for the sinusoidal jitter tolerance. fSJ3_RX is the system clock frequency of the chip, which in case of a Type-II M-PORT may be different than fSYS_REF. The jitter is defined for a BER of 10-12 according to [INC01]. The mean (µ) of the distribution function is located at 0. Note: The BER is changed from 10-10 to 10-12 in M-PHY v4.1. Other jitter definitions remain unchanged. The change in BER is tightening the M-TX jitter requirements. The reference parameters for the M-RX are summarized in Table 19.


**Table 19 — M-RX Reference Parameters**
| Symbol | Values |  |  | Unit | Description |
|---|---|---|---|---|---|
|  | Min. | Nom. | Max. |  |  |
| Frequency |  |  |  |  |  |
| fU_RX | – | 1 ---------------- 2UIHS | – | Hz | Upper frequency for jitter tolerance. |
| fC_HS_G1_RX | – | 2.0 | – | MHz | Corner frequency of sinusoidal jitter tolerance mask in HS-G1. |
| fC_HS_G2_RX | – | 4.0 | – | MHz | Corner frequency of sinusoidal jitter tolerance mask in HS-G2. |
| fC_HS_G3_RX | – | 8.0 | – | MHz | Corner frequency of sinusoidal jitter tolerance mask in HS-G3. |
| fC_HS_G4_RX | – | 8.0 | – | MHz | Corner frequency of sinusoidal jitter tolerance mask in HS-G4. |
| fC_HS_G5_RX | – | 16.0 | – | MHz | Corner frequency of sinusoidal jitter tolerance mask in HS-G5. |
| fSJ0_RX | – | 10 | – | MHz | Lower test frequency for sinusoidal tolerance. |
| fSJ2_RX | – | 10 | – | MHz | Test frequency for sinusoidal jitter. |
| fSJ3_RX | – | fSYSTEM | – | Hz | Test frequency for sinusoidal jitter. Frequency of system clock. |
| fSJ4_RX | – | 1 ------------------- 30UIHS | – | Hz | Test frequency for sinusoidal jitter. |
| Limit for BER |  |  |  |  |  |
| QBER | – | 7.0345 | – | – | Q-factor for a BER of 10-12 |
| BER | – | – | 10-12 | – | Target BER |
| HS-RX Reference Equalizer for HS-G4 |  |  |  |  |  |
| AAC | – | – | 6 | dB | CTLE AC gain |
| ADC | -4 | – | 6 | dB | CTLE DC gain |
| fZ1 | 0.4 | – | 1.2 | GHz | CTLE zero frequency |
| fP2 | – | – | 10 | GHz | CTLE second pole frequency |
| VDFE_RX | -60 | – | 60 | mV | DFE feedback voltage signal |
| HS-RX Reference Equalizer for HS-G5 |  |  |  |  |  |
| AAC | – | – | 12 | dB | CTLE AC gain |
| ADC | -6 | – | 6 | dB | CTLE DC gain |
| fZ1 | 0.4 | – | 2.5 | GHz | CTLE zero frequency |
| fP2 | – | – | 20 | GHz | CTLE second pole frequency |
| VDFE_RX | -60 | – | 60 | mV | DFE feedback voltage signal |

See Errata 01, Item 5 See Errata 01, Item 7 See Errata 01, Item 6
See Errata 01, Item 9 See Errata 01, Item 8
Note: 1. fP1 is determined by other parameters: fP1 = fZ * 10((AAC - ADC)/20)

##### 5.2.1.2 Differential and Common-mode Voltage

The differential input voltage signal VDIF_RX(t) is defined as the difference of the voltage signals VRXDP(t) and VRXDN(t) at the M-RX PINs. VDIF_RX is defined as the amplitude of VDIF_RX(t). VDIF_RX(t) can be calculated from the following equation:
VDIF_RX t( ) = VRXDP t( ) – VRXDN t( ) (Equation 25)
The minimum value of VDIF_RX defines the minimum differential voltage amplitude of a test pattern an M-RX has to receive while the maximum value of VDIF_RX defines the maximum differential voltage amplitude of a test pattern an M-RX has to receive. The receiver common-mode voltage signal VCM_RX(t) is defined as the arithmetic mean value of the voltage signals VRXDP(t) and VRXDN(t) when a test pattern is applied at the M-RX input PINs. VCM_RX is defined as the amplitude of VCM_RX(t). VCM_RX(t) can be calculated from the following equation:
+ VRXDP t( ) VRXDN t( ) = ---------------------------------------------------- VCM_RX t( ) 2 (Equation 26)
The VCM_RX parameter values are defined such that they cover DC deviations, which can, e.g., be caused by a ground shift between an M-TX and an M-RX or by an output signal mismatch of the M-TX. An M-RX shall detect a differential input signal at its RXDP and RXDN PINs with a differential voltage amplitude in the range of VDIF_RX and with common-mode voltage in the range of VCM_RX.

##### 5.2.1.3 Termination Resistance

An M-RX may contain a switchable differential termination resistor RDIF_RX. RDIF_RX is defined by the ratio of the difference of the PIN voltage amplitudes VRXDP and VRXDN and the current amplitude IRXPN, which flows from RXDP to RXDN, when the differential input voltage amplitude and the receiver common-mode voltage are both in the range of VDIF_RX and VCM_RX, respectively. RDIF_RX can be calculated from the following equation:
– VRXDP VRXDN = -------------------------------------- RDIF_RX IRXPN (Equation 27)
The termination resistance shall conform with the limits of RDIF_RX.

##### 5.2.1.4 Differential Termination Switching Time

If an M-RX contains a differential termination resistor, it detects from the LINE state, when RDIF_RX has to be enabled or disabled, as defined in Section 4.7.2. The differential termination enable time, TTERM_ON_HS_RX, TTERM_ON_PWM_RX or TTERM_ON_SYS_RX (see Figure 15 for HS example), is defined as the time from the zero crossing of the triggering DIF-N to DIF-P transition until the time when the differential input voltage reaches the evaluation level VTERM_ON_EVAL, where VTERM_ON_EVAL is defined as the 20% level of the voltage difference when the M-RX is not terminated and when the M-RX is terminated, as shown by the following equation:
= + 0.2 VDIF_NT_RX – VTERM_ON_EVAL VDIF_RT_RX VDIF_RT_RX ( ) (Equation 28)
The differential termination enable time shall conform with the limit of the appropriate PREPARE time in Table 8. RDIF_RX is disabled through different triggering events for the HS-MODE, the PWM-MODE, and the SYS-MODE. This results in three different definitions of the differential termination disabled time. All termination disable times are defined using an evaluation level VTERM_OFF_EVAL, which is defined as the 80% level of the voltage difference when the M-RX is not terminated and when the M-RX is terminated, as shown by the following equation:
= + 0.8 VDIF_NT_RX – VTERM_OFF_EVAL VDIF_RT_RX VDIF_RT_RX ( ) (Equation 29)
In HS-MODE, the differential termination disable time, TTERM_OFF_HS_RX, is defined as the time starting after TOB until the time when the differential input voltage reaches VTERM_OFF_EVAL. The differential termination disable time shall conform with the limit defined by RX_Min_STALL_NoConfig_Time_Capability in HS- MODE. In PWM-MODE, the differential termination disable time, TTERM_OFF_PWM_RX, is defined as the time starting after TOB until the time when the differential input voltage reaches VTERM_OFF_EVAL. The differential termination disable time shall conform with the limit defined by RX_Min_SLEEP_NoConfig_Time_Capability in PWM-MODE. In SYS-MODE, the differential termination disable time, TTERM_OFF_SYS_RX, is defined as the time starting after TOB until the time when the differential input voltage reaches VTERM_OFF_EVAL. The differential termination disable time shall conform with the limit defined by RX_Min_SLEEP_NoConfig_Time_Capability in SYS-MODE.

##### 5.2.1.5 Return Loss

The receiver return loss parameter is based on a mixed-mode S-parameter matrix. The single ended S-parameters are characterized using the reference impedance RREF_RT/2. The characterization can be done with a setup, illustrated in Figure 40. VC denotes the common-mode voltage whereas VD denotes the differential voltage.

![Figure 40 — Measurement Setup for M-RX Return Loss](images/fig-40.png)

**Figure 40 — Measurement Setup for M-RX Return Loss**

The differential receiver return loss, SDDRX, is defined for an M-RX with the termination resistor enabled. SDDRX is defined at the PINs such that it includes contributions from the on-chip circuitry as well as from the package. When the M-RX is not terminated, the PIN capacitance should be limited by CPIN_RX. The SDDRX is considered to be informative. The SDDRX template is shown in Figure 41 along with the return loss values at certain corner frequencies fHS_MIN, fHS and fHS_MAX, which are defined in Section 5.1.1.1. The

| Frequency | 0 | fHS_MIN | fHS | fHS_MAX |
|---|---|---|---|---|
| HS-G1 | -17 | -17 | -10 | -7 |
| HS-G2 | -17 | -17 | -4.8 | -3 |
| HS-G3 | -13 | -13 | -3.8 | -2 |
| HS-G4 | -11 | -11 | -2.2 | -1 |
| HS-G5 | -7.2 | -7.2 | -2.2 | -1 |


![Figure 41 — Template for Differential Receiver Return Loss SDDRX](images/fig-41.png)

**Figure 41 — Template for Differential Receiver Return Loss SDDRX**


##### 5.2.1.6 Common M-RX Parameters

The common electrical and timing parameters of an M-RX are summarized in Table 20.


**Table 20 — Common M-RX Parameters**
| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| M-RX Electrical |  |  |  |  |
| VDIF_RT_RX | 60 | 310 | mV | Differential RX voltage amplitude in terminated state. Defined for CJTPAT1. See Section 5.2.1.2. |
| VDIF_NT_RX | 120 | 620 | mV | Differential RX voltage amplitude when the M-RX is not terminated Defined for CJTPAT1. See Section 5.2.1.2. |
| VCM_RX | 25 | 330 | mV | RX common-mode voltage2. Defined for CJTPAT1. See Section 5.2.1.2. |
| M-RX Resistance |  |  |  |  |
| RDIF_RX | 80 | 110 | Ω | Differential input resistance3. Defined over VDIF_RX range. See Section 5.2.1.3. |

Note: 1. Measurement based on accumulative eye diagram. Measurements are accomplished using the Compliant Jitter Tolerance Pattern (CJTPAT). 2. The values include a ground shift of ±50 mV between the M-TX and M-RX. 3. The tolerance for the minimum and the maximum of RDIF_RX is different when a nominal resistance of 100 Ω is assumed. The reason for the 20 Ω decrease of the minimum is to cope with interconnect resistances below 50 Ω. However, for the maximum only an increase of 10 Ω is specified to limit the voltage drop over RDIF_RX.
