---
spec: M-PHY
spec_version: "v5.0"
section: "5.2.5"
title: "5.2.5 SQ-RX Characteristics"
parent_sections: ["5 Electrical Characteristics", "5.2 M-RX Characteristics"]
pdf_pages: "129-133"
printed_pages: "109-113"
has_tables: true
figures: ["48"]
---

# 5.2.5 SQ-RX Characteristics

This section contains the electrical and timing characteristics specific to a SQ-RX which are not covered by the common M-RX characteristics in Section 5.2.1. The SQ-RX drives a DIF-Z LINE state in certain states. Additionally, the SQ-RX can monitor the LINE state to detect a non-squelch state. The operation of the SQ-RX is described in Section 4.6.

##### 5.2.5.1 Squelch Common-mode Voltage and Squelch Differential Voltage

The squelch common-mode voltage signal VCM_SQ(t) is defined as the arithmetic mean value of the voltage signals VRXDP(t) and VRXDN(t) when the SQ-RX drives a DIF-Z at RXDP and RXDN while the LINE is not driven from the M-TX. VCM_SQ is defined as the amplitude of VCM_SQ(t). VCM_SQ(t) can be calculated from following equation:
+ VRXDP t( ) VRXDN t( ) = ----------------------------------------------------- VCM_SQ t( ) 2 (Equation 41)
A SQ-RX shall keep the squelch common-mode voltage at the M-RX PINs within the limits of VCM_SQ, while driving a DIF-Z and the LINE is not driven from the M-TX. The squelch differential voltage signal VDIF_SQ(t) is defined as the difference of the signal voltages VRXDP(t) and VRXDN(t) at the M-RX PINs when the SQ-RX drives a DIF-Z at RXDP and RXDN while the LINE is not driven from the M-TX. VDIF_SQ is defined as the amplitude of VDIF_SQ(t). VDIF_SQ(t) can be calculated from following equation:
= – VDIF_SQ t( ) VRXDP t( ) VRXDN t( ) (Equation 42)
The SQ-RX shall control the signal voltages at the M-RX PINs such that the squelch differential voltage is below the limit of VDIF_SQ, while the SQ-RX drives a DIF-Z and the LINE is not driven from the M-TX. The limits of VCM_SQ and of VDIF_SQ can be achieved by use of a differential resistor or two single-ended resistors, for instance. VCM_SQ and of VDIF_SQ impose limits on the M-RX input resistances at RXDP and RXDN. The lower value of the M-RX input resistances at RXDP and RXDN has to be such that an M-TX with Small Amplitude can drive the LINE from the squelch state to the non-squelch state while the SQ-RX is driving DIF-Z. The upper value of the M-RX input resistances is limited by the PIN leakage currents of the M-TX, the PIN leakage currents of the M-RX, and the mismatch of the M-TX PIN leakage currents. The M-RX input resistances has to be such that the limits of VCM_SQ and of VDIF_SQ are met for the specified M-RX and M-TX PIN leakage currents while the SQ-RX is driving DIF-Z.

##### 5.2.5.2 Squelch Exit Voltage

The squelch exit voltage VSQ is the threshold voltage of the SQ-RX, which shall operate when the common-mode voltage is in the VCM_SQ range. When enabled the SQ-RX shall indicate a squelch state of the LINE, as long as the voltage difference of VRXDN and VRXDP is smaller than the minimum squelch exit voltage VSQ, i.e., squelch shall be indicated when the following relation holds:
– VRXDN t( ) VRXDP t( ) VSQ MIN < , (Equation 43)
When enabled the SQ-RX shall indicate a non-squelch state of the LINE, as long as the voltage difference of VRXDN and VRXDP is larger than the maximum squelch exit voltage VSQ, i.e., non-squelch shall be indicated when the following relation holds:
– VRXDN t( ) VRXDP t( ) VSQ MAX > , (Equation 44)
The SQ-RX does not need to detect if VRXDP is by more than VSQ larger than VRXDN, because it is only required to detect the transition of the LINE state from DIF-Z to DIF-N.

##### 5.2.5.3 Squelch Exit Time

The squelch exit time TSQ is the duration from non-squelch detection until the M-RX enters the SLEEP state. TSQ is defined from the crossing of the differential signal VRXDN – VRXDP with VSQ,MAX until the M-RX enters the SLEEP state. No value is defined for TSQ, which is an M-RX internal characteristic. However the DIF-N, which is signaled by the M-TX upon exit of the HIBERN8 state for the period TACTIVATE, is an upper bound for TSQ. A lower bound is the pulse width of a DIF-N pulse, which is detected as a non-squelch state by the SQ-RX. This pulse width is not specified, but bounded by the squelch pulse rejection.

##### 5.2.5.4 Squelch Pulse and RF Rejection

The squelch noise pulse width TPULSE_SQ is defined as the time the M-RX input signal VRXDN(t) – VRXDP(t) is larger than VSQ,MAX. TPULSE_SQ is shown in Figure 48. The SQ-RX shall reject single input noise pulses with an amplitude beyond VSQ,MAX and shorter than the squelch noise pulse width TPULSE_SQ, where the pulse is of a rectangular shape. The noise pulse spacing TSPACE_SQ is defined as the time between the crossings of two adjacent pulse edges of two different, but adjacent, noise pulses with VSQ,MAX. Multiple pulses shall be rejected by the SQ-RX when the duration between adjacent pulses is larger than TSPACE_SQ. An example is shown in Figure 48. Furthermore, the SQ-RX has to be tolerant to superimposed RF interferences onto the VRXDP(t) and VRXDN(t) signals. This implies an input signal filter. The RF interference is modelled by a sinusoidal signal with a peak interference amplitude VINT_SQ and an interference frequency fINT_SQ. The RF interference is superimposed on the M-RX input signal. The SQ-RX shall meet all specifications in presence of RF interferences with a peak interference amplitude VINT_SQ and frequencies higher than the interference frequency fINT_SQ. The interference shall not cause glitches or incorrect operation during signal transitions.
VRXDP (t) – VRXDN(t)

![Figure 48 — Pulse Rejection and Non squelch State Detection](images/fig-48.png)

**Figure 48 — Pulse Rejection and Non squelch State Detection**


##### 5.2.5.5 SQ-RX Parameters

The electrical and timing parameters of the SQ-RX are summarized in Table 23.


**Table 23 — SQ-RX Parameters**
| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| SQ-RX Electrical |  |  |  |  |
| VSQ | 50 | 140 | mV | Squelch exit voltage. Defined for test pattern. See Section 5.2.5.2. |
| VDIF_SQ | – | 20 | mV | Squelch differential voltage amplitude. Defined for test pattern. See Section 5.2.5.1. |
| VCM_SQ | 0 | 330 | mV | Squelch common-mode voltage. Defined for test pattern. See Section 5.2.5.1. |
| VINT_SQ | – | 200 | mV | Peak interference amplitude. Defined for test pattern. See Section 5.2.5.4. |
| fINT_SQ | 500 | – | MHz | Interference frequency. Defined for test pattern. See Section 5.2.5.4. |
| SQ-RX Timing |  |  |  |  |
| TPULSE_SQ | – | 20 | ns | Noise pulse width. Defined for test pattern. See Section 5.2.5.4. |
| TSPACE_SQ | 500 | – | ns | Noise pulse spacing. Defined for test pattern. See Section 5.2.5.4. |

