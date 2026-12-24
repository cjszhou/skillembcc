---
spec: M-PHY
spec_version: "v5.0"
section: "5.2.2"
title: "5.2.2 HS-RX Characteristics"
parent_sections: ["5 Electrical Characteristics", "5.2 M-RX Characteristics"]
pdf_pages: "115-126"
printed_pages: "95-106"
has_tables: true
figures: ["42", "43", "44", "45", "46"]
---

# 5.2.2 HS-RX Characteristics

This section contains the electrical and timing characteristics specific to an HS-RX which are not covered by the common M-RX characteristics in Section 5.2.1.

##### 5.2.2.1 LANE-to-LANE Skew

The HS-RX LANE-to-LANE skew TL2L_SKEW_HS_RX is defined as the time between the zero crossings of the differential input signal VDIF_RX(t) at any two HS-RXs in one SUB-LINK when test patterns are applied at both HS-RX PINs. The value of TL2L_SKEW_HS_RX is outside the scope of this document. If required, it shall be defined in the protocol specification.

##### 5.2.2.2 Receiver Jitter Tolerance

The receiver total jitter tolerance, TJRX, is defined similarly to the transmitter total jitter, TJTX. The primary difference between TJTX and TJRX is that TJTX is a jitter characteristic and directly measured while TJRX is a jitter tolerance of HS-RX. TJRX is the sum of the receiver deterministic jitter tolerance, DJRX, and the receiver random jitter tolerance, RJRX, of the differential input signal VDIF_RX(t). TJRX is defined for the required BER and is shown by the following equation:
= + TJRX DJRX RJRX (Equation 30)
TJRX and DJRX are defined relative to UIHS over a frequency range from DC up to fU_RX, whereas RJRX is defined over the frequency from fC_HS_RX to fU_RX The receiver short term total jitter tolerance, STTJRX, and the receiver short term deterministic jitter tolerance, STDJRX, are defined and limit the jitter within a 30UIHS signal sequence. The short term jitter corresponds to high frequency jitter in the frequency domain. In practice, short term deterministic jitter is dominated by data dependent jitter DDJRX and crosstalk originating from the transmitter and the channel. STTJRX is shown by the following equation:
= + STTJRX STDJRX STRJRX (Equation 31)
where STRJRX is defined over the frequency range from fSJ4_RX up to fU_RX. STDJRX can be a combination of DDJRX and short term sinusoidal jitter STSJRX. The frequency of STSJRX is greater than fSJ4_RX. The receiver total short term jitter tolerance, STTJRX is defined for the differential input signal VDIF_RX(t) at the zero crossings and conforms to the accumulated differential input voltage amplitude VDIF_ACC_RX when a CJTPAT test pattern is applied at an HS-RX. The receiver total jitter tolerance TJRX is defined for the differential input signal VDIF_RX(t) at the zero crossings and conforms to the accumulated differential input voltage amplitude VDIF_ACC_RX when a CJTPAT test pattern is applied at an HS-RX. The deterministic jitter tolerance, DJRX, can be expressed by the following equation:
= + DJRX STDJRX SJRX f( ) (Equation 32)
A sinusoidal jitter tolerance mask is given in Figure 42, which defines the sinusoidal jitter tolerance amplitude depending on frequency. The sinusoidal jitter is characterized by its oscillation frequency fSJ_RX and its peak-to-peak amplitude, which is identical to the receiver sinusoidal jitter tolerance SJRX(f). In practice sinusoidal jitter may or may not be present in an M-PHY LINK. However, sinusoidal jitter tolerance is a convenient method for quantifying the HS-RX behavior and its effective minimum jitter tracking bandwidth.
The sinusoidal jitter tolerance SJRX(f) is defined in two frequency regions that range from fSJ0_RX up to fC_HS_RX and from fC_HS_RX up to fSJ4_RX. The low frequency sinusoidal jitter fSJ0_RX is defined by the following equation:
fC_HS_RX = --------------------- fSJ0_RX 10 (Equation 33)
The sinusoidal jitter tolerance mask for shared reference clock topologies continues with -20dB/dec slope below the fC_HS_RX  and does not exceed SJRX(f) at fSJ0_RX for frequencies below fSJ0_RX as shown in Figure 42. Table 19 contains a list of frequencies for conformance testing. fSJ3_RX is included in this list if it is within the range set by fSJ0_RX and fSJ4_RX. The jitter amplitudes are given in Table 21. The reference clock jitter and M-RX PLL jitter are not explicitly defined. However, reference clock and M-RX PLL jitter characteristics are included in the receiver jitter tolerance. An HS-RX shall tolerate a CJTPAT test pattern with a deterministic jitter tolerance DJRX onto which random jitter tolerance RJRX is superpositioned, where the value of RJRX is indirectly specified through Equation 30. An HS-RX shall tolerate a CJTPAT test pattern with short term deterministic jitter tolerance STDJRX onto which short term random jitter tolerance STRJRX is superpositioned, where the value of STRJRX is indirectly specified through Equation 31.

![Figure 42 — Sinusoidal Jitter Tolerance Mask](images/fig-42.png)

**Figure 42 — Sinusoidal Jitter Tolerance Mask**


##### 5.2.2.3 Receiver Eye Opening and Accumulated Differential Receiver Input Voltage

The minimum value of VDIF_RX, as described in Section 5.2.1.2, defines the minimum instantaneous differential input voltage amplitude at the M-RX PINs. In addition, the accumulated differential receiver input voltage VDIF_ACC_RX is defined as the minimum differential voltage amplitude within an accumulated eye diagram generated from a CJTPAT test pattern. VDIF_ACC_HS_G1_RX, VDIF_ACC_HS_G2_RX, VDIF_ACC_HS_G3_RX, , VDIF_ACC_HS_G4_RX and VDIF_ACC_HS_G5_RX are the accumulated differential receiver input voltages for an HS-RX operated in HS-G1, HS-G2, HS-G3, HS-G4,and HS-G5 respectively. VDIF_ACC_HS_G3_RX , VDIF_ACC_HS_G4_RX and VDIF_ACC_HS_G5_RX are defined at the midpoint of the eye, UIHS/2. For HS-G1 and HS-G2, the receiver eye opening, TEYE_RX, is defined as the duration over which the differential voltage amplitude has to be larger than VDIF_ACC_RX in the accumulated eye diagram generated from a CJTPAT test pattern. For HS-G3 ,HS-G4and HS-G5 the receiver eye openings, TEYE_HS_G3_RX , TEYE_HS_G4_RX and TEYE_HS_G5_RX are defined as the duration over which no zero crossings of VDIF_RX(t) are allowed in the eye diagram generated from a CJTPAT test pattern. The total receiver jitter tolerance TJRX is defined as the duration between the earliest and latest zero crossing at one crossing point in the accumulated eye diagram as defined in Section 5.2.1.2. VDIF_ACC_RX, TEYE_RX, and TJRX/2 define the HS-G1 and HS-G2 eye mask for the accumulated M-RX signal as shown in Figure 43. The absolute value of the HS-RX differential input voltage signal shall be larger than the lower limit of VDIF_ACC_RX over the receiver eye opening TEYE_RX and the accumulated eye diagram shall conform with the eye diagram mask. The position of TEYE_RX is centred in the middle of the eye. VDIF_ACC_HS_G3_RX, TEYE_HS_G3_RX and TJRX/2 define the HS-G3 eye mask for the accumulated M-RX signal as See Errata 01, shown inFigure 44. Similarly, VDIF_ACC_HS_G4_RX, TEYE_HS_G4_RX, VDIF_ACC_HS_G5_RX, TEYE_HS_G5_RX and TJRX/2 Item 10 define the HS-G4 and HS-G5 eye masks. The absolute value of the HS-RX differential input voltage signal shall be larger than the lower limit of VDIF_ACC_HS_G3_RX or VDIF_ACC_HS_G4_RX or VDIF_ACC_HS_G5_RX  Additionally, the accumulated eye diagram shall conform to the eye diagram mask. The position of TEYE_HS_G3_RX , TEYE_HS_G4_RX  and TEYE_HS_G5_RX is centered in the middle of the eye. An HS-RX shall receive an input signal at the RXDP and RXDN PINs which conforms to the limits of VDIF_ACC_RX, TEYE_RX, and TJRX for the respective HS-Gear. The accumulated eye diagram in HS-G4 and HS- G5 shall be post-processed with the reference package and receiver reference equalizer. Definitions visualized in Figure 43 and Figure 44 are based on the accumulated eye for the target BER. For conformance test, the accumulated eye diagram should closely meet the keep-out region of the eye mask but the accumulated eye diagram is not required to touch the keep-out region of the eye mask in all points.

|  |  |  |
|---|---|---|
|  |  |  |
|  |  | VDIF_RX Maximum VDIF_ACC_RX Minimum |
| Shaded areas are keep-out regions |  | VDIF_ACC_RX Minimum VDIF_RX Maximum |
|  |  |  |
|  |  |  |
|  | TJRX/2 TJRX/2 TEYE_RX (UIHS -TEYE_RX)/2 UIHS |  |

0V

![Figure 43 — HS-G1 and HS-G2 Differential Receiver Eye Diagram](images/fig-43.png)

**Figure 43 — HS-G1 and HS-G2 Differential Receiver Eye Diagram**


|  |  |  |
|---|---|---|
|  |  |  |
|  | 0.5UIHS | VDIF_RX Maximum VDIF_ACC_HS_G3/G4/G5_RX |
| Shaded areas are keep-out regions |  | VDIF_ACC_HS_G3/G4/G5_RX VDIF_RX Maximum |
|  |  |  |
|  |  | See Errata 01, Item 11 |
|  | TEYE_HS_G3/G4/G5_RX TJRX/2 UIHS |  |

0V

![Figure 44 — HS-G3, HS-G4, HS-G5 Differential Receiver Eye Diagram](images/fig-44.png)

**Figure 44 — HS-G3, HS-G4, HS-G5 Differential Receiver Eye Diagram**


##### 5.2.2.4 Receiver Pulse Width

The receiver pulse width, TPULSE_RX, is defined as the minimum time between the zero crossings of the differential input signal VDIF_RX(t) when a test pattern is applied at the RXDP and RXDN PINs of an HS-RX. TPULSE_RX is shown in Figure 45 for a DIF-P pulse. Each symbol should conform with the receiver pulse width in Figure 45 to ensure reliable reception. An HS-RX shall detect an input signal with a receiver pulse width that conforms with the limit of TPULSE_RX.

![Figure 45 — Receiver Pulse Width](images/fig-45.png)

**Figure 45 — Receiver Pulse Width**


##### 5.2.2.5 Eye Monitor

The Eye Monitor function enables confirmation of the status of the eye after the receiver equalizer. The Eye Monitor test operation shall be done after ADAPT. The system sets a Timing Offset and a Voltage Offset, both relative to the data sampling point. Mismatched data are counted as errors by comparing the sampled data with the data from the selected offset point. The system can use these result comparison errors to confirm the eye margin. Setting resolutions and offsets are detailed in subsections below. The Eye Monitor function is optional. When a PHY receiver supports the Eye Monitor function, EYEMON Capability Attribute RX_EYEMON_Capability (see Table 45) is set to 1. See also: Annex G, Eye Monitor Sequence Examples.

###### 5.2.2.5.1 Voltage and Timing Setting Resolutions

The Voltage and Timing setting resolutions are given by the following equations, based on HS-RX Parameters defined in Table 21: 𝑅𝑅𝑅𝑅𝑆𝑆𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇= 𝑇𝑇𝑀𝑀𝑀𝑀𝑋𝑋_𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂 𝑁𝑁𝑀𝑀𝑀𝑀𝑀𝑀_𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇_𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆 (Equation 34) 𝑅𝑅𝑅𝑅𝑆𝑆𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉= 𝑉𝑉𝑀𝑀𝑀𝑀𝑀𝑀_𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂 𝑁𝑁𝑀𝑀𝑀𝑀𝑀𝑀_𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉_𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆 (Equation 35)

###### 5.2.2.5.2 Voltage and Timing Offsets

Figure 46 illustrates the Eye Monitor offset range, in the voltage dimension (vertical axis) and the timing dimension (horizontal axis). Voltage and timing test measurement offsets relative to the data sampling point are set using the EYEMON Configuration Attributes (see Table 46).

|  |  |  |  |
|---|---|---|---|
| VOFFSET (upper) | Data sampling point | VMAX_OFFSET |  |
|  |  |  |  |
|  |  |  |  |
| VOFFSET (lower) | TOFFSET (left) | TOFFSET (right) | TMAX_OFFSET |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
| TMAX_OFFSET TMAX_OFFSET | TMAX_OFFSET |  | TMAX_OFFSET |


![Figure 46 — Eye Monitor Offset Range](images/fig-46.png)

**Figure 46 — Eye Monitor Offset Range**

Offset Values: Voltage and timing offset values are discrete and are based on the voltage resolution and the timing resolution, respectively. Offset values are given by the following equations (which are based on EYEMON Configuration Attributes specified in Table 46, and on the setting resolutions given by Equation 34 and Equation 35 above): 𝑇𝑇𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂= 𝑅𝑅𝑅𝑅_𝐸𝐸𝐸𝐸𝐸𝐸𝐸𝐸𝐸𝐸𝐸𝐸_𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇_𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆× 𝑅𝑅𝑅𝑅𝑆𝑆𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇𝑇 (Equation 36) 𝑉𝑉𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂𝑂= 𝑅𝑅𝑅𝑅_𝐸𝐸𝐸𝐸𝐸𝐸𝐸𝐸𝐸𝐸𝐸𝐸_𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉_𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆𝑆× 𝑅𝑅𝑅𝑅𝑆𝑆𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉𝑉 (Equation 37) Offset Directions: Voltage and timing offset directions (i.e., positive vs. negative relative to the data sampling point) are indicated via EYEMON Configuration Attributes specified in Table 46:
- 
Timing Offsets: Bit 6 of RX_EYEMON_Timing_Steps indicates right side (0) vs. left side (1)
- 
Voltage Offsets: Bit 6 of RX_EYEMON_Voltage_Steps indicates upper side (0) vs. lower side (1) Maximum Offsets: The maximum Timing and Voltage Offsets are set via HS-RX Parameters TMAX_OFFSET and VMAX_OFFSET.
- 
The Eye Monitor offset configuration value is set within these maximum offset values.
- 
If a receiver has the maximum valid offset, then the maximum offset value applies to both sides:
- 
Timing Offsets: The maximum offset value is applied to both the left side and the right side
- 
Voltage Offsets: The maximum offset value is applied to both the upper side and the lower side
- 
A receiver can support both the Timing Offset and the Voltage Offset, or only one of them.
- 
If only the Voltage Offset is supported, then the Capability Attribute TMAX_OFFSET shall be set to 0.
- 
If only the Timing Offset is supported, then the Capability Attribute VMAX_OFFSET shall be set to 0. Offset Steps: The Timing and Voltage Offset measurements are stepped (quantized). The number of offset steps for each side is set using HS-RX Parameters defined in Table 21:
- 
Parameter NMAX_TIMING_STEPS is the timing step value at HS-RX Parameter TMAX_OFFSET. The maximum value for this parameter is set using Capability Attribute RX_EYEMON_Timing_MAX_Steps_Capability (see Table 45).
- 
Parameter NMAX_VOLTAGE_STEPS is the voltage step value at HS-RX Parameter VMAX_OFFSET. The maximum value for this parameter is set using Capability Attribute RX_EYEMON_Voltage_MAX_Steps_Capability (see Table 45).
- 
Symmetry in the vertical vs. horizontal measurements is achieved when parameters NMAX_TIMING_STEPS and NMAX_VOLTAGE_STEPS are set to the same value.
- 
To determine the device’s offset value per step, read Capability Attributes RX_EYEMON_Timing_MAX_Steps_Capability and RX_EYEMON_Voltage_MAX_Steps_Capability (see Table 45).

##### 5.2.2.6 HS-RX Parameters

The electrical and timing parameters of the HS-RX are summarized in Table 21.


**Table 21 — HS-RX Parameters**
| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| HS-RX Electrical |  |  |  |  |
| VDIF_ACC_RX | 40 | – | mV | Accumulated differential receiver input voltage for HS-G11. Defined for CJTPAT2. See Section 5.2.2.3. |
| VDIF_ACC_HS_G2_RX | 40 | – | mV | Accumulated differential receiver input voltage for HS-G21. Defined for CJTPAT2. See Section 5.2.2.3. |
| VDIF_ACC_HS_G3_RX | 40 | – | mV | Accumulated differential receiver input voltage for HS-G31. Defined for CJTPAT2. See Section 5.2.2.3. |
| VDIF_ACC_HS_G4_RX | 40 | – | mV | Accumulated differential receiver input voltage for HS-G41 Defined for CJTPAT2. See Section 5.2.2.3. |
| VDIF_ACC_HS_G5_RX | 30 | – | mV | Accumulated differential receiver input voltage for HS-G51. Defined for CJTPAT2. See Section 5.2.2.3. |
| HS-RX Timing |  |  |  |  |
| TEYE_RX | 0.20 | – | UIHS | Receiver eye opening. Defined for CJTPAT2 over a statistical confident record set4. See Section 5.2.2.3. |
| TEYE_HS_G3_RX | 1 - TJRX | – | UIHS | Receiver eye opening in HS-G3. Defined for CJTPAT2 over a statistical confident record set6. See Section 5.2.2.3. |
| TEYE_HS_G4_RX | 1 - TJRX | – | UIHS | Receiver eye opening in HS-G4. Defined for CJTPAT2 over a statistical confident record set6. See Section 5.2.2.3. |
| TEYE_HS_G5_RX | 1 - TJRX | – | UIHS | Receiver eye opening in HS-G5. Defined for CJTPAT2 over a statistical confident record set6. See Section 5.2.2.3. |
| TPULSE_RX | 0.80 | – | UIHS | Receiver pulse width. Defined for CJTPAT2. See Section 5.2.2.4. |


| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| HS-RX Jitter for HS-G4 and below |  |  |  |  |
| DJRX | – | 0.35 | UIHS | Receiver deterministic jitter3 over the frequency range from fC_HS_RX to fU_RX which includes STDJRX. Defined for CJTPAT for a statistical confident record set2,4,5. See Section 5.2.2.2. |
| SJRX(f) | – | 0.15 | UIHS | Receiver sinusoidal jitter tolerance3. Defined for CJTPAT and frequency range from fC_HS_RX to fSJ4_RX. See Section 5.2.2.2. |
|  | – | 0.15 f × C_HS_RX -------------------------------------- f | UIHS | Receiver sinusoidal jitter tolerance3. Defined for CJTPAT and frequency range from fSJ0_RX to fC_HS_RX. See Section 5.2.2.2. |
| STDJRX | – | 0.20 | UIHS | Receiver deterministic jitter over the frequency range from fSJ4_RX to fU_RX. Defined for CJTPAT for a statistical confident record set2,5,6. See Section 5.2.2.2. |
| TJRX | – | 0.52 | UIHS | Receiver total jitter tolerance3 for galvanic interconnect. Defined for CJTPAT and a statistical confident record set2,4,5. See Section 5.2.2.2. |
| STTJRX | – | 0.30 | UIHS | Receiver total jitter over the frequency range from fSJ4_RX to fU_RX. Defined for CJTPAT and a statistical confident record set2,5, 6. See Section 5.2.2.2. |
| HS-RX Jitter for HS-G5 |  |  |  |  |
| DJRX | – | 0.53 | UIHS | Receiver deterministic jitter3 over the frequency range from fC_HS_RX to fU_RX which includes STDJRX. Defined for CJTPAT for a statistical confident record set2,4,5. See Section 5.2.2.2. |
| SJRX(f) | – | 0.15 | UIHS | Receiver sinusoidal jitter tolerance3. Defined for CJTPAT and frequency range from fC_HS_RX to fSJ4_RX. See Section 5.2.2.2. |
|  | – | 0.15 f × C_HS_RX -------------------------------------- f | UIHS | Receiver sinusoidal jitter tolerance3. Defined for CJTPAT and frequency range from fSJ0_RX to fC_HS_RX. See Section 5.2.2.2. |
| STDJRX | – | 0.38 | UIHS | Receiver deterministic jitter over the frequency range from fSJ4_RX to fU_RX. Defined for CJTPAT for a statistical confident record set2,5,6. See Section 5.2.2.2. |
| TJRX | – | 0.7 | UIHS | Receiver total jitter tolerance3 for galvanic interconnect. Defined for CJTPAT and a statistical confident record set2,4,5. See Section 5.2.2.2. |
| STTJRX | – | 0.48 | UIHS | Receiver total jitter over the frequency range from fSJ4_RX to fU_RX. Defined for CJTPAT and a statistical confident record set2,5, 6. See Section 5.2.2.2. |
| HS-RX Eye Monitor |  |  |  |  |
| TMAX_OFFSET | 0.15 | 0.50 | UIHS | Maximum timing offset value. Same offset is applied to both right side and left side. See Section 5.2.2.5. |
| VMAX_OFFSET | 30 | 310 | mV | Maximum voltage offset value. Same offset is applied to both upper side and lower side. See Section 5.2.2.5. |
| NMAX_TIMING_STEPS | 3 | 63 | – | Offset step value at TMAX_OFFSET. See Section 5.2.2.5. |
| NMAX_VOLTAGE_STEPS | 6 | 63 | – | Offset step value at VMAX_OFFSET. See Section 5.2.2.5. |
| RESTIMING | 2.3 | 167 |  | mUIHS/step Resolution of eye monitor timing step. See Equation 36. |
| RESVOLTAGE | 0.476 | 51.7 | mV/step | Resolution of eye monitor voltage step. See Equation 37. |

Note: 1. Measurement based on accumulative eye diagram. 2. The test has to be performed at the maximum data rate of the applicable HS-GEAR. 3. Accumulated jitter as defined by the jitter model in Section 5.2.2.2. 4. Filtered using a high-pass jitter transfer function HJTF(s). 5. Measured for the target BER. 6. Filtered using a 1st order high-pass filter with a pole at fSJ4_RX.
