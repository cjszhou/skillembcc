---
spec: M-PHY
spec_version: "v5.0"
section: "5.1.2"
title: "5.1.2 HS-TX Characteristics"
parent_sections: ["5 Electrical Characteristics", "5.1 M-TX Characteristics"]
pdf_pages: "89-102"
printed_pages: "69-82"
has_tables: true
figures: ["28", "29", "30", "31", "32", "33", "34"]
---

# 5.1.2 HS-TX Characteristics

This section contains the electrical and timing characteristics specific to an HS-TX which are not covered by the common M-TX parameters in Section 5.1.1.

##### 5.1.2.1 Rise and Fall Times

The HS-TX rise and fall times, TR_HS_TX and TF_HS_TX, respectively, are defined as transition times between the 20% and 80% signal levels of the differential HS-TX output signal with an amplitude of VDIF_DC_TX, when driving a pattern into a reference load, RREF_RT. The HS-TX rise and fall times are considered to be informative. The pattern used for measurement is a minimum of two UIHS of DIF-P followed by a minimum of two UIHS of DIF-N for TF_HS_TX, and a minimum of two UIHS of DIF-N, followed by a minimum of two UIHS of DIF-P for TR_HS_TX.

##### 5.1.2.2 Slew Rate

The slew rate SRDIF_TX is defined as the ratio ∆V/∆T, where ∆V is the absolute value of the voltage difference of the differential HS-TX output signal voltage measured at the 20% and 80% levels of VDIF_DC_SA_RT_TX and ∆T is the corresponding time difference when the HS-TX drives a reference load RREF_RT with Small Amplitude. The specification limits of SRDIF_TX shall be met by an HS-TX that supports slew rate control and which is operated in HS-G1. The slew rate of the HS-TX should be controllable to allow for N different slew rate states. SRDIF_TX[1] and SRDIF_TX[N] denominate the slew rate for the fastest and for the slowest slew rate states, respectively. The number N is implementation-specific and is out of scope for this document. The slew rate states should cover a range defined by the maximum slew rate SRDIF_TX[MAX] and the minimum slew rate SRDIF_TX[MIN]. For at least one state the slew rate should be larger than SRDIF_TX[MAX]. For at least one state it should be smaller than SRDIF_TX[MIN]. The slew rate shall be monotonically decreasing when stepping from faster to slower slew rate states, i.e., SRDIF_TX[i] is larger than SRDIF_TX[i+1], where i is in the range of 1 to N-1. It shall be monotonically increasing when stepping from slower to faster slew rate states. A given slew rate correspondence between setting and value is not intended to be specified, rather range and granularity are provided. The range of slew rate settings is intended to exceed the range of conformant slew rate values to allow control over common mode noise and EMI (see Section 5.1.2.10.1). The resolution of the slew rate states ∆SRDIF_TX is defined as the difference of the slew rates of two adjacent slew rate states divided by the slew rate of the slower state. ∆SRDIF_TX can be calculated using the following equation:
– + 1 SRDIF_TX i[ ] SRDIF_TX i [ ] = --------------------------------------------------------------------------- DSRDIF_TX + 1 SRDIF_TX i [ ] (Equation 11)
where SRDIF_TX[i+1] is the slew rate of the slower slew rate state and SRDIF_TX[i] is the slew rate of the adjacent faster slew rate state. ∆SRDIF_TX shall be met between SRDIF_TX[1] and SRDIF_TX[N] (see Table 16).

##### 5.1.2.3 Intra-LANE Output Skew

The transmitter intra-LANE output skew, TINTRA_SKEW_TX, is defined as the time between the intersections of the single-ended output signals VTXDP(t) and VTXDN(t) with the averaged common-mode voltage VCM_TX, when the HS-TX drives a test pattern into a reference load RREF_RT or RREF_NT. The transmitter intra-lane output skew shall be in the specification limits of TINTRA_SKEW_TX. A skew of the single-ended output signals results in a common-mode voltage ripple as illustrated in Figure 28.

![Figure 28 — Impact of Signal Skew on Common Mode](images/fig-28.png)

**Figure 28 — Impact of Signal Skew on Common Mode**


##### 5.1.2.4 LANE-to-LANE Skew

The HS-TX LANE-to-LANE skew TL2L_SKEW_HS_TX is defined as the time between the zero crossings of the differential output signals VDIF_TX(t) of any two HS-TXs in one SUB-LINK, when both HS-TX drive a test pattern into identical reference load RREF_RT. The value of TL2L_SKEW_HS_TX is outside the scope of this document. If required, it shall be defined in the protocol specification.

##### 5.1.2.5 Output Resistance Mismatch

The HS-TX output resistance mismatch, ∆RSE_TX, is defined as the difference of the single-ended output resistances, RSE_TX, at the TXDP and TXDN PINs, when the HS-TX drives CRPAT test pattern into a reference load, RREF_RT. RSE_TX is defined in Section 5.1.1.3. ∆RSE_TX can be calculated from the following equation:
= RSE_TX TXDP – RSE_TX TXDN DRSE_TX ( ) ( ) (Equation 12)
where RSE_TX(TXDP) is the output resistance driving either a DIF-N or a DIF-P and RSE_TX(TXDN) is the output resistance driving either a DIF-N or a DIF-P such that Equation 12 has to be evaluated for four cases. The HS-TX output resistance mismatch shall be in the limits of ∆RSE_TX for all four cases. Transmitter output signal mismatch, as well as the transmitter output gain mismatch, originates from ∆RSE_TX. The transmitter output gain mismatch definition is out of scope for this document. A transmitter output signal mismatch results in different signal transition times as well as in different differential DC output voltages VDIF_DC_TX when driving a DIF-P or a DIF-N LINE state. Both effects cause a ripple of VCM_TX. An example of a VCM_TX ripple is illustrated in Figure 29.

![Figure 29 — Impact of Output Signal Mismatch on Common Mode Voltage](images/fig-29.png)

**Figure 29 — Impact of Output Signal Mismatch on Common Mode Voltage**


##### 5.1.2.6 Transmitter Pulse Width

The transmitter pulse width TPULSE_TX of an HS-TX differential output signal is defined as the time between the zero crossings of a single bit of the differential output signal VDIF_TX(t) when driving a test pattern into a reference load RREF_RT. The transmitter pulse width of an HS-TX output signal should conform with the lower limit of TPULSE_TX.

##### 5.1.2.7 Transmitter Jitter

To ensure interoperability among the components that comprise an end-to-end LANE, the jitter budget must be adhered to by the HS-TX and the HS-RX. The LINE characteristics are indirectly defined by the HS-TX jitter characteristics and by the HS-RX jitter tolerance. While the jitter budgets for reference clock and PLLs are not explicitly defined, the impact of these circuits is included in the jitter budget. The transmitter total jitter TJTX is a convolution of the deterministic jitter DJTX and the random jitter RJTX of the differential output signal VDIF_TX(t) of the HS-TX. TJTX is the sum of the arithmetic sum of the deterministic jitter contributions DJTX[j], where DJTX[j] are peak-to-peak values, and the square root of the sum of squared random jitter contributions RJTX[i] multiplied by two times the Q-factor QBER, which is a constant depending on the BER. TJTX can be calculated using following equation:
RJTX i[ ]2 j∑ i∑ = + 2QBER TJTX DJTX j[ ] (Equation 13)
Using the dual-Dirac model, TJTX can be expressed by the following equation:
= + 2QBERs TJTX DJTX dd ( ) (Equation 14)
where DJTX(δδ) is the time between two Dirac pulses and σ is the standard deviation of the Gaussian random jitter of the HS-TX. DJTX(δδ) is the dual-Dirac model for the deterministic jitter of the HS-TX and σ is the model for the random jitter of the HS-TX. Further details of the dual-Dirac jitter model are described in [INC01]. This specification defines the TJTX and the DJTX(δδ). In addition, the short term total jitter, STTJTX, and the 30UIHS short term deterministic jitter, STDJTX(δδ), which limit the jitter within a signal sequence, are specified. The short term jitter corresponds to a high frequency jitter in the frequency domain. The HS-TX jitter spectrum spans from very low frequencies up to high frequencies. In the low frequency range, HS-TX jitter can be significant down to a few kHz. An HS-RX at the other end of the LANE tracks the low frequency jitter components and behaves as a high pass jitter filter. Therefore the HS-TX jitter is filtered with a high-pass jitter transfer function HJTF(s), which is defined in the following equation:
s2 = ---------------------------------------------- HJTF s( ) s2 2 + 2ζωms + ωm (Equation 15)
fC_HS_TX = ------------------------------------------------------------------- fm

| 2ζ2 1 + + | ------------------------------------------------------------------- 2 2ζ2 1 + 1 + ( ) |
|---|---|

= 2πfm ωm where and . The clock and data recovery transfer function can be expressed by the following equation:
2 2ζωms + ωm = ---------------------------------------------- HCDR s( ) s2 2 + 2ζωms + ωm (Equation 16)
After HJTF(s) is applied to the jitter, TJTX is determined by integrating over the frequency range from larger than 0 Hz up to fU_TX. Figure 30 shows a plot of HJTF(s) and HCDR(s). A 1st order high-pass filter with the pole at fSTJ_TX is applied to the transmit jitter to determine STTJTX. The transmitter total jitter TJTX and deterministic jitter DJTX(δδ) are defined for the differential output signal VDIF_TX(t) at the zero crossings when the HS-TX is driving a CRPAT test pattern into a reference load RREF_RT or RREF_NT . The transmitter total jitter and deterministic jitter of an HS-TX shall conform with the limits of TJTX and DJTX(δδ),respectively. The transmitter short term total jitter STTJTX and short term deterministic jitter STDJTX(δδ) are defined for the differential output signal VDIF_TX(t) at the zero crossings when the HS-TX is driving a CRPAT test pattern into a reference load RREF_RT. The transmitter short term total jitter and short term deterministic jitter of an HS-TX shall conform with the limits of STTJTX and STDJTX(δδ), respectively. Note that jitter in non- terminated mode cannot be practically measured.

![Figure 30 — Clock and Data Recovery Transfer Function and Jitter Transfer Function](images/fig-30.png)

**Figure 30 — Clock and Data Recovery Transfer Function and Jitter Transfer Function**


##### 5.1.2.8 Transmitter De-emphasis

To mitigate additional channel-induced ISI at HS-G3 data rates or above, an HS-TX can utilize channel equalization in the form of de-emphasis. The transmitter de-emphasis has two taps, where the first tap is the cursor and the second tap is the first post-cursor. The taps are separated by UIHS and the transmitter de- emphasis ratio EQTX determines the de-emphasis level. Two de-emphasis ratios are defined. Figure 31 shows an example transmit waveform with de-emphasis. After a logical bit transition, the amplitude of the differential output voltage signal VDIF_TX(t) conforms to the differential AC output voltage amplitude VDIF_AC_TX. The next bit that retains the same logical state is reduced in amplitude. The differential AC output voltage amplitude with de-emphasis VDIF_AC_EQ_TX is defined as the reduced amplitude. EQTX is defined as the minus 20 log of the ratio of VDIF_AC_EQ_TX and VDIF_AC_TX as shown in the following equation:
VDIF_AC_EQ_TX   = – 20 log ------------------------------------ EQTX   VDIF_AC_TX (Equation 17)
VDIF_AC_TX
VDIF_AC_EQ_TX
-VDIF_AC_EQ_TX
-VDIF_AC_TX

![Figure 31 — Example Transmit Waveform with De-emphasis](images/fig-31.png)

**Figure 31 — Example Transmit Waveform with De-emphasis**

An HS-TX with de-emphasis, when operated in HS-G3 or above, shall conform to the HS-G3 , HS-G4 and HS-G5 transmitter eye diagram mask (see Section 5.1.2.9). The transmitter de-emphasis defined for HS-G3 and above may be implemented in HS-G1 and HS-G2 to facilitate longer channel lengths at lower data rates.

##### 5.1.2.9 Transmitter Eye Opening

The transmitter eye opening, TEYE_TX, is defined as the duration in an eye diagram over which the absolute value of the differential HS-TX output signal has to be larger than the lower limit of VDIF_AC_TX when the HS-TX transmits a test pattern into a reference load RREF_RT. TEYE_TX is defined for HS-G1 and HS-G2. TEYE_TX, VDIF_AC_TX, and TJTX/2 define the eye mask for the accumulated M-TX signal in HS-G1 and HS-G2 as shown in Figure 32. The absolute value of the HS-TX differential output voltage signal shall be larger than the lower limit of VDIF_AC_TX over TEYE_TX. The accumulated eye diagram shall conform to the eye diagram mask. For HS-G1 the position of TEYE_TX is limited by (UIHS - TEYE_TX)/2 to the left and TJTX/2 to the right. For HS-G2 the midpoint of TEYE_TX is located at UIHS/2. For HS-G3 the transmitter eye opening, TEYE_HS_G3_TX is defined as the duration over which no zero crossings of VDIF_TX(t) are allowed in the eye diagram when the HS-TX transmits a test pattern into a reference channel that is terminated with a reference load RREF_RT. Reference Channels CH1 and CH2 are defined in Section 5.1.1.1. For HS-G4 and HS-G5 the transmitter eye openings, TEYE_HS_G4_TX and TEYE_HS_G5_TX, are defined as the duration over which no zero crossings of VDIF_TX(t) are allowed in the eye diagram when the HS-TX transmits a test pattern into a reference channel that is terminated with a reference load RREF_RT and after the reference package and reference channel equalizer. Reference Channels CH1 and CH2 and reference package are defined in Section 5.1.1.1 and the receiver reference equalizers are defined in Section 5.2.1.1. See Errata 01, Item 3 TEYE_HS_G3_TX and VDIF_AC_HS_G3_TX define the eye mask for the accumulated M-TX signal in HS-G3, as shown in Figure 33. TEYE_HS_G4_TX, TEYE_HS_G5_TX, and VDIF_AC_HS_G4_TX, VDIF_AC_HS_G5_TX define similarly the eye masks for the accumulated M-TX signal in HS-G4 and HS-G5. The accumulated M-TX signal in HS-G4 and HS-G5 is defined after the reference package and reference channel equalizer. The midpoints of TEYE_HS_G3_TX, TEYE_HS_G4_TX , and TEYE_HS_G5_TX are located at UIHS/2. The absolute value of the HS-TX differential output voltage signal shall be larger than VDIF_AC_HS_G3_TX or VDIF_AC_HS_G4_TX  or VDIF_AC_HS_G5_TX at the midpoint of TEYE_HS_G3_TX or TEYE_HS_G4_TX or TEYE_HS_G5_TX, respectively. The accumulated eye diagram of an HS-TX in HS-G3 or in HS-G4 or in HS-G5 shall conform to the HS-G3, HS-G4, and HS-G5 eye diagram mask, respectively. The parameters shown in Figure 32 and Figure 33 are based on the accumulated eye for the target BER, where the total transmit jitter TJTX is defined around the mean of the zero crossings of the differential HS-TX output voltage signal.

|  |  |  |
|---|---|---|
|  |  |  |
|  |  | VDIF_AC_TX Maximum VDIF_AC_TX Minimum |
| Shaded areas are keep-out regions |  | VDIF_AC_TX Minimum VDIF_AC_TX Maximum |
|  |  |  |
|  |  |  |
|  | TJTX/2 TEYE_TX TJTX/2 UIHS |  |

0V

![Figure 32 — HS-G1 and HS-G2 Differential Transmit Eye Diagram](images/fig-32.png)

**Figure 32 — HS-G1 and HS-G2 Differential Transmit Eye Diagram**


|  |  |  |
|---|---|---|
|  |  |  |
|  | TEYE_G3/G4/G5_TX/2 0.5UIHS | VDIF_AC_TX Maximum VDIF_AC_HS_G3/G4/G5_TX |
| Shaded areas are keep-out regions |  | VDIF_AC_HS_G3/G4/G5_TX VDIF_AC_TX Maximum |
|  |  |  |
|  |  | See Errata 01, Item 4 |
|  | TEYE_HS_G3/G4/G5_TX UIHS |  |

0V

![Figure 33 — HS-G3 , HS-G4, and HS-G5 Differential Transmitter Eye Diagram](images/fig-33.png)

**Figure 33 — HS-G3 , HS-G4, and HS-G5 Differential Transmitter Eye Diagram**


##### 5.1.2.10 Power Spectral Magnitude Limit

A power spectral magnitude limit is defined for the common-mode interference spectrum. A method of acquiring the common-mode interference spectrum of an HS-TX is also defined.

###### 5.1.2.10.1 Common-mode Power Spectral Magnitude Limit

The common-mode interference spectrum of the HS-TX is impacted by the intra-lane timing skew and gain mismatches of the output signals at the TXDP and TXDN PINs. Slew rate control is an effective means of limiting electromagnetic interference (EMI) of an HS-TX. The level of interference, quantified by the power spectral density measured at TXDP and TXDN, can be controlled by the slew rate of the HS-TX signal waveform. Smaller slew rates result in a significant suppression of high frequency content of the HS-TX output power spectral density. The slew rate limit is application specific and interconnect dependent. The common-mode power spectral magnitude limit is only valid and applicable to Type II and HS-G1. A common-mode power spectral magnitude limit is defined along with a method of generating the spectra of an HS-TX. The common-mode power spectral magnitude limit PSMLCM_TX for HS-G1 is shown in Figure 34 and defined by: 𝑃𝑃𝑃𝑃𝑃𝑃𝐿𝐿𝐶𝐶𝐶𝐶_𝑇𝑇𝑇𝑇= −180 −(14.3 log10(𝑓𝑓× 103) −159) (Equation 18)
where f ranges between fHS_MIN to 4*fHS_MAX in MHz. PSMLCM_TX can be achieved by proper slew-rate control as well as by conforming to the limits of intra-lane timing skew, output resistance mismatch and output signal amplitude. Package isolation and victim-aggressor geometry should be considered in order to minimize interference. An M-TX should conform to PSMLCM_TX when applicable. Spurs may violate PSMLCM_TX outside the radio bands of interest. RATE Series A or B can be selected in order to minimize the interference.
For illustration purposes the common-mode power-spectral density of an 8b10b coded common-mode interference signal (gray curve) is also shown in Figure 34. This curve does not show the spurs at the fundamental frequency nor at the harmonics of the data signal.

![Figure 34 — Common-Mode Power Spectral Magnitude Limit](images/fig-34.png)

**Figure 34 — Common-Mode Power Spectral Magnitude Limit**


###### 5.1.2.10.2 Spectrum Generation Method

The method of acquiring the common-mode interference spectrum of an HS-TX can be applied both in simulation and measurement. The method is described in the following list:
- 
The operating condition of the HS-TX should be chosen such that it results in the maximum amplitude for the selected amplitude setting when the M-TX is terminated with a reference load RREF_RT. In case the HS-TX is operated with Small Amplitude, the temperature, supply voltage, and process should be selected to result in a maximum HS-TX amplitude. This does not imply that the investigation has to be performed with Large Amplitude instead of Small Amplitude.
- 
A continuous CRPAT test pattern should be used, where regular signal sequences may be used.
- 
The HS-TX common-mode signal VCM_TX(t) is calculated from the VTXDP(t) and VTXDN(t) signals.
- 
A load of 50 Ω is assumed for power calculation.
- 
The FFT of the common-mode signal with a Hamming window results in the interference spectrum, which has to be adjusted for the relevant bandwidth, is defined by: abs(FFT(x))2   2 1 R × ⁄   = 10log10 ---------------------------------------- + 10log10 ---------- PSD     fs S × 10 3 –   (Equation 19) where
- 
x = signal to analyze
- 
fs = sampling frequency
- 
S = sum(Hamming window2), is the Hamming window correction factor
- 
R = 50 Ω (assumes an ideal probe antenna placed at the midpoint of the M-TX outputs)

##### 5.1.2.11 Transmitter Frequency Offset

The transmitter frequency offset fOFFSET_TX is defined as the difference of the actual HS-TX frequency from the nominal HS-TX frequency fHS. fOFFSET_TX is defined at the zero crossings of the differential HS-TX output signal when driving a test pattern into a reference load RREF_RT. The transmitter frequency offset of an HS- TX shall conform with the limits of fOFFSET_TX. Modulation of the transmitter frequency (e.g., by spread spectrum clocking) is not intended.

##### 5.1.2.12 HS-TX Parameters

The electrical and timing parameters specific to an HS-TX are summarized in Table 16. Other than parameters VDIF_AC_HS_G3_TX,VDIF_AC_HS_G4_TX,VDIF_AC_HS_G5_TX and TEYE_HS_G3_TX, TEYE_HS_G4_TX, TEYE_HS_G5_TX the HS-TX parameters are defined at the M-TX pins without de-emphasis. A channel with negligible loss or de- embedding method may be used to obtain the measurements of all other timing, slew-rate and jitter parameters.


**Table 16 — HS-TX Parameters**
| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| HS-TX Electrical |  |  |  |  |
| VDIF_AC_HS_G3_TX | 40 | – | mV | Differential TX AC voltage in HS-G3. Defined for a reference channel, RREF_RT and CRPAT. See Section 5.1.2.9. |
| VDIF_AC_HS_G4_TX | 40 | – | mV | Differential TX AC voltage in HS-G4. Defined for a reference channel, RREF_RT and CRPAT. See Section 5.1.2.9. |
| VDIF_AC_HS_G5_TX1 | 30 | – | mV | Differential TX AC voltage in HS-G5. Defined for a reference channel, RREF_RT and CRPAT. See Section 5.1.2.9 |
| HS-TX Timing |  |  |  |  |
| fOFFSET_TX | -150 | 150 | ppm | Transmitter frequency offset. Defined for RREF_ and CRPAT. See Section 5.1.2.11 |
| TF_HS_TX2 | 0.1 | – | UIHS | Fall time. Defined for RREF_RT3 and test pattern5. See Section 5.1.2.1. |
| TR_HS_TX2 | 0.1 | – | UIHS | Rise time. Defined for RREF_RT3 and test pattern4. See Section 5.1.2.1. |
| SRDIF_TX[MAX] | 0.9 | – | V/ns | Maximum slew rate. Defined in HS-G1 for VDIF_DC_SA_RT_TX6, RREF_RT3, and CRPAT. See Section 5.1.2.2. |
| SRDIF_TX[MIN] | – | 0.35 | V/ns | Minimum slew rate. Defined in HS-G1 for VDIF_DC_SA_RT_TX5, RREF_RT3, and CRPAT. See Section 5.1.2.2. |
| ∆SRDIF_TX | 1 | 30 | % | Resolution of slew rate states. Defined in HS-G1 for VDIF_DC_SA_RT_TX5, RREF_RT3, and CRPAT. See Section 5.1.2.2. |
| TINTRA_SKEW_TX | -0.06 | 0.06 | UIHS | Intra-lane output skew. Defined for RREF_RT3 CRPAT. See Section 5.1.2.3. |
| TPULSE_TX | 0.9 | – | UIHS | Transmitter pulse width. Defined for RREF_RT3 and CRPAT. See Section 5.1.2.6. |
| HS-TX Resistance |  |  |  |  |
| ∆RSE_TX | -6 | 6 | Ω | Output resistance mismatch. Defined for RREF_RT3 when driving DIF-N and DIF-P. See Section 5.1.2.5. |


| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| HS-TX Jitter |  |  |  |  |
| TEYE_TX | 0.2 | – | UIHS | Transmitter eye opening in HS-G1 and HS-G28. Defined for RREF_RT3 and CRPAT over a statistical confident record set9. See Section 5.1.2.9. |
| TEYE_HS_G3_TX | 0.55 | – | UIHS | Transmitter eye opening in HS-G3. Defined for a Reference Channel, RREF_RT3 and CRPAT over a statistical confident record set8. See Section 5.1.2.9. |
| TEYE_HS_G4_TX | 0.5 | – | UIHS | Transmitter eye opening in HS-G4. Defined for a Reference Channel, RREF_RT3 and CRPAT over a statistical confident record set8. See Section 5.1.2.9. |
| TEYE_HS_G5_TX | 0.3 | – | UIHS | Transmitter eye opening in HS-G5. Defined for a Reference Channel, RREF_RT3 and CRPAT over a statistical confident record set8. See Section 5.1.2.9. |
| DJTX(δδ) | – | 0.15 | UIHS | Transmitter deterministic jitter10. Defined for RREF_RT3 and CRPAT for a statistical confident record set8,11. See Section 5.1.2.7. |
| TJTX | – | 0.32 | UIHS | Transmitter total jitter9. Defined for RREF_RT3 and CRPAT for a statistical confident record set8,10. See Section 5.1.2.7. |
| STDJTX(δδ) | – | 0.10 | UIHS | Transmitter short term deterministic jitter9. Defined for RREF_RT3 and CRPAT for a statistical confident record set10,11. See Section 5.1.2.7. |
| STTJTX | – | 0.20 | UIHS | Transmitter short term total jitter9. Defined for RREF_RT3 and CRPAT for a statistical confident record set10,11. See Section 5.1.2.7. |
| HS-TX De-emphasis |  |  |  |  |
| EQ1_TX | 0 | 4.5 | dB | De-emphasis ratio defined for Small and Large Amplitude differential TX voltage. See Section 5.1.2.8. |
| EQ2_TX | 5.0 | 8.6 | dB | De-emphasis ratio defined for Large Amplitude differential TX voltage. See Section 5.1.2.8. |

Note: 1. Differential noise margin amplitude of 10mV is included into the Differential TX AC voltage for HS- G5 and above. 2. TR_HS_TX and TF_HS_TX are informative. 3. External reference load RREF_RT and a reference impedance ZREF_RT that conforms to SRLREF_RT. 4. Repetitive sequence of D.30.3 symbols to be used for test. Such a sequence is part of CJTPAT. 5. Values are specified for Small Amplitude. For Large Amplitude the slew rate is a factor of 1.85 larger. 6. External reference load RREF_RT and a reference impedance ZREF_RT that conforms to SRLREF_RT. The slew rate is only specified for when the M TX is terminated. When the M TX is not terminated, slew rate control is not strictly required due to smaller LINE power. However, slew rate control may also be used when the M TX is not terminated, but in this case how the slew rate control performs is not specified. 7. For slower slew rate settings the transmitter eye mask may be violated. 8. Filtered using a high-pass jitter transfer function HJTF(s). 9. Accumulated jitter as defined by the dual-Dirac model. 10. Measured for the target BER. 11. Filtered using a1st order high-pass filter with a pole at fSTJ_TX.
