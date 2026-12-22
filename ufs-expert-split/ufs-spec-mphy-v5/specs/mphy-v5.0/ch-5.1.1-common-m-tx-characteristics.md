---
spec: M-PHY
spec_version: "v5.0"
section: "5.1.1"
title: "5.1.1 Common M-TX Characteristics"
parent_sections: ["5 Electrical Characteristics", "5.1 M-TX Characteristics"]
pdf_pages: "76-89"
printed_pages: "56-69"
has_tables: true
figures: ["20", "21", "22", "23", "24", "25", "26", "27"]
---

# 5.1.1 Common M-TX Characteristics

The common electrical and timing characteristics of an M-TX are defined in this section, which also contains the PIN and signal definitions. The common M-TX characteristics apply to the HS-TX, PWM-TX, and SYS-TX FUNCTIONs.

##### 5.1.1.1 PIN, Signal, and Reference Characteristic Definitions

An M-TX drives a low-voltage differential output signal at the PINs TXDP and TXDN either into a terminated, or an unterminated, load. TXDP and TXDN are defined as the positive and negative output PINs, respectively. The PIN voltages and currents, as well as the reference load RREF are shown in Figure 20. RREF_RT and RREF_NT are defined as reference loads for when the M-TX is terminated and not terminated, respectively.

![Figure 20 — M TX PIN Voltages, PIN Currents, and Reference Loads](images/fig-20.png)

**Figure 20 — M TX PIN Voltages, PIN Currents, and Reference Loads**

Reference Channel CH1 is defined for operation in HS-G3, HS-G4 and HS-G5. Reference Channel CH2 is defined for operation in HS-G3 and HS-G4. The reference channels are defined by the channel insertion loss SDDIL_REF_CH, the return loss SDDRL_REF_CH, and the channel differential impedance RDIF_REF_CH when terminated with RREF_RT. The maximum single-ended DC channel resistance is RDC_REF_CH. The SDDIL_REF_CH templates are shown in Figure 21. An M-PHY operating in HS-G3 and HS-G4 shall demonstrate TX eye opening conformance with Reference Channels CH1 or CH2. An M-PHY operating in HS-G5 shall demonstrate TX eye opening conformance only with Reference Channel CH1. The reference channels do not represent an actual LINK channel. The reference channel insertion loss template does not scale for HS-G4 and HS-G5. The reference channel definition is independent of HS-Gear. A reference package model is defined for operation in HS-G4 and HS-G5 to represent an interconnect extension that affects the signal quality beyond the reference channels. The reference package model, with the addition of pad capacitance for HS-G4 or effective pad capacitance network model for HS-G5, shall conform to the HS-TX and HS-RX return loss defined in Section 5.1.1.4 and Section 5.2.1.5.

![Figure 21 — HS-G3, HS-G4, and HS-G5 Reference Channel Insertion Loss SDDIL_REF_CH](images/fig-21.png)

**Figure 21 — HS-G3, HS-G4, and HS-G5 Reference Channel Insertion Loss SDDIL_REF_CH**

Templates VTXDP(t) and VTXDN(t) are defined as the signal voltages at TXDP and TXDN with respect to ground. VTXDP and VTXDN are defined as the voltage amplitudes of the VTXDP(t) and VTXDN(t) signals, respectively. ITXDP(t) and ITXDN(t) are defined as the output currents flowing out of TXDP and TXDN, respectively. ITXDP and ITXDN are defined as the current amplitudes of the ITXDP(t) and ITXDN(t) signals, respectively. ZREF is the impedance of the reference load RREF. which is bounded by the return loss SRLREF. CPAR illustrates parasitic capacitance that contributes to ZREF; CPAR is not specified. ZREF_RT is defined as the complex impedance of RREF_RT and represents the AC reference load limit in the terminated state. SRLREF_RT is defined as the return loss of ZREF_RT and can be calculated using Equation 1.
+ ZREF_RT ZR = – 20 log SRLREF_RT -------------------------------- – ZREF_RT ZR (Equation 1)
where ZR is a defined reference impedance. SRLREF_RT is defined having a minimum value greater than SRLREF_RT[MIN] for all frequencies from 0 Hz up to fHS_MAX (see Figure 22).

| Frequency | 1 kHz | fHS_MAX |
|---|---|---|
| SRLREF for Gears 1, 2, and 3 (dB) | -40 | -20 |
| SRLREF for Gear 4 (dB) | -40 | -17 |
| SRLREF for Gear 5 (dB) | -40 | -14 |


![Figure 22 — Template for Reference Return Loss](images/fig-22.png)

**Figure 22 — Template for Reference Return Loss**

The HS frequency, fHS, is half the HS data rate, DRHS. Other characteristic frequencies during operation in HS-MODE are the maximum and minimum frequencies, fHS_MAX and fHS_MIN, respectively. fHS_MAX and fHS_MIN are used in the S-parameter templates. All these frequencies are defined as fractions of DRHS as shown by the following equations:
DRHS = -------------- fHS 2 (Equation 2)
3 D RHS × = ----------------------- fHS_MAX 4 (Equation 3)
DRHS = -------------- fHS_MIN 10 (Equation 4)
An M-TX drives a differential low-swing signal with either Large Amplitude or Small Amplitude. Small Amplitude should be used only for HS-G4 and below. The amplitude of the differential output signal is doubled when the M-TX drives an unterminated load compared to when it drives a terminated load. Differential output signals with large and small amplitudes for the terminated and unterminated states are shown in Figure 23. All single-ended voltage levels are relative to the ground voltage at the M-TX side. The jitter of an HS-TX in HS-MODE is specified by means of a jitter transfer function with a corner frequency fC_HS_TX. Jitter is integrated up to the upper transmitter cut-off frequency fU_TX. An additional lower cut-off frequency fSTJ_TX is defined for the short term jitter of an HS-TX. The jitter is defined for a BER of 10-12 according to [INC01]. The mean (µ) of the distribution function is located at 0. Note: The BER is changed from 10-10 to 10-12 in M-PHY v4.1. Other jitter definitions remain unchanged. The change in BER is tightening the M-TX jitter requirements.

![Figure 23 — M-TX Signal Levels](images/fig-23.png)

**Figure 23 — M-TX Signal Levels**

The reference parameters for the M-TX are summarized in Table 14.


**Table 14 — M-TX and HS-TX Reference Parameters**
| Symbol | Values |  |  | Unit | Description |
|---|---|---|---|---|---|
|  | Min. | Nom. | Max. |  |  |
| Reference Load |  |  |  |  |  |
| RREF_RT | – | 100 |  | Ω | Reference load for when the M-TX is terminated. |
| RREF_NT | 10 | – | – | kΩ | Reference load for when the M-TX is not terminated. |
| ZR | – | 100 | – | Ω | Reference impedance. |
| Reference Channel |  |  |  |  |  |
| RDC_REF_CH | – | – | 4 | Ω | Reference channel single-ended DC resistance. |
| SDDRL_REF_CH | – | – | -15 | dB | Reference channel return loss limit from DC up to 12 GHz. |
| RDIF_REF_CH | – | 100 | – | Ω | Reference channel differential impedance. |
| Frequency |  |  |  |  |  |
| fC_HS_G1_TX | – | 2.0 | – | MHz | Corner frequency of clock and data recovery transfer function in HS-G1. |
| fC_HS_G2_TX | – | 4.0 | – | MHz | Corner frequency of clock and data recovery transfer function in HS-G2. |
| fC_HS_G3_TX | – | 8.0 | – | MHz | Corner frequency of clock and data recovery transfer function in HS-G3. |
| fC_HS_G4_TX | – | 8.0 | – | MHz | Corner frequency of clock and data recovery transfer function in HS-G4. |
| fC_HS_G5_TX | – | 16.0 | – | MHz | Corner frequency of clock and data recovery transfer function in HS-G5. |
| fU_TX | – | 1 ---------------- 2UIHS | – | Hz | Upper frequency of jitter transfer function. |
| fSTJ_TX | – | 1 ------------------ 30UIHS | – | Hz | Lower bound of short term jitter. |
| ζ | – | 0.707 | – | N.A. | Damping ratio of jitter transfer function. |
| Limit for BER |  |  |  |  |  |
| QBER | – | 7.0345 | – | – | Q-factor for a BER of 10-12 |
| BER | – | – | 10-12 | – | Target BER |


##### 5.1.1.2 Differential and Common-mode Voltage

An M-TX drives a differential signal on the TXDP and TXDN PINs. The differential output voltage signal VDIF_TX(t) is defined as the difference of the voltage signals VTXDP(t) and VTXDN(t). VDIF_TX is defined as the amplitude of VDIF_TX(t). VDIF_TX(t) can be calculated from the following equation:
= VTXDP t( ) – VDIF_TX t( ) VTXDN t( ) (Equation 5)
Separate AC and DC parameters are defined for VDIF_TX. The DC parameter VDIF_DC_TX is defined for an M-TX which drives a steady DIF-N or a steady DIF-P LINE state into a reference load RREF_RT or RREF_NT. An M-TX shall drive a differential DC output voltage amplitude which meets the specified limits of VDIF_DC_TX. When the differential DC output voltage amplitude remains within the specified limits of VDIF_DC_TX, the LINE has settled. The AC parameter VDIF_AC_TX is defined for an M-TX which drives a test pattern into a reference load RREF_RT or RREF_NT. For an HS-TX the lower limit of VDIF_AC_TX is defined over the eye opening TEYE_TX as defined in Section 5.1.2.9. The upper limit of VDIF_AC_TX is defined as the maximum differential output voltage, when the M-TX drives a test pattern into a reference load RREF_RT or RREF_NT. An M-TX shall drive a differential AC output voltage signal which meets the specified limits of VDIF_AC_TX. There is no definition for how long the lower limit of VDIF_AC_TX has to be met for a PWM-TX or a SYS-TX. The common-mode output voltage signal VCM_TX(t) is defined as the arithmetic mean value of the signal voltages VTXDP(t) and VTXDN(t) when the M-TX drives a test pattern into a reference load RREF_RT or RREF_NT. VCM_TX is defined as the amplitude of VCM_TX(t). VCM_TX(t) can be calculated from the following equation:
VTXDP t( ) + VTXDN t( ) VCM_TX t( ) = -------------------------------------------------- 2 (Equation 6)
An M-TX shall drive a common-mode output voltage signal which meets the specified limits of VCM_TX. VDIF_TX(t) and VCM_TX(t) for ideal single-ended output signals VTXDP(t) and VTXDN(t) are shown in Figure 24.

|  |  |
|---|---|
| +VDIF_TX +VDIF_TX | -VDIF_TX |
|  |  |
|  | -VDIF_TX |

Ideal Differential Signal

![Figure 24 — Ideal Single-ended and Differential Signals](images/fig-24.png)

**Figure 24 — Ideal Single-ended and Differential Signals**


##### 5.1.1.3 Single-ended Output Resistance

The resistance RSE_TX is defined as the single-ended output resistance of an M-TX at both its TXDP and TXDN PINs. RSE_TX is defined for the case of a terminated M-TX that drives either a DIF-P or DIF-N LINE state with a reference load RREF_RT and a current source I connected between TXDP and TXDN as shown in Figure 25. A change of the current I results in a change of the PIN signal voltages VTXDP and VTXDN. IREF is defined as the value of the current source I that causes a variation of VTXDP and VTXDN by ±25 mV. The single-ended output resistance shall conform with the specification limits of RSE_TX for both the DIF-N and DIF-P state. An implementation should keep the output resistance during state transitions close to the steady state output resistance.

![Figure 25 — Measurement Setup for Single ended Output Resistance](images/fig-25.png)

**Figure 25 — Measurement Setup for Single ended Output Resistance**

In Equation 7 through Equation 10, ∆VTXDP, ∆VTXDN and ∆VCM_TX are defined as the voltages of the signals at the test points shown in Figure 25 at two distinct times, t1 and t2, where t2 > t1, such that ∆V = V(t1) – V(t2). The current source I sources IREF and -IREF. at t1 and t2, respectively. The single-ended output resistance RSE_TX at TXDP can be calculated using the following equation:
DVTXDP = -------------------------------------------------------------------------- RSE_TX TXDP ( ) – DVTXDP DVCM_TX – 2IREF – ------------------------------------------------- RREF_RT 2 ⁄ (Equation 7)
Similarly, the single-ended output resistance RSE_TX at TXDN can be calculated using the following equation:
DVTXDN = ----------------------------------------------------------------------- RSE_TX TXDN ( ) – DVTXDN DVCM_TX 2IREF – -------------------------------------------------- RREF_RT 2 ⁄ (Equation 8)
RSE_PO_TX is defined as the single-ended output resistance of an M-TX in a STALL or SLEEP state at both the TXDP and TXDN PINs. RSE_PO_TX is defined for a terminated M-TX, which drives either a DIF-N or a DIF-P LINE state, when a reference load RREF_RT is connected between TXDP and TXDN. If the optional RSE_PO_TX is utilized, the single-ended output resistance of an M-TX in the STALL or SLEEP states shall conform with the specified limit of RSE_PO_TX. VCM_TX and VDIF_TX shall stay in their specified limits during switching between RSE_TX and RSE_PO_TX. RSE_PO_TX is an optional feature of an M-TX, which is defined to allow for power optimization in the STALL and SLEEP states.
RSE_PO_TX is defined according to RSE_TX. Using the parameters of the RSE_TX definition, the single-ended output resistance RSE_PO_TX at TXDP can be calculated using the following equation:
DVTXDP = -------------------------------------------------------------------------- RSE_PO_TX TXDP ( ) – DVTXDP DVCM_TX – 2IREF – ------------------------------------------------- RREF_RT 2 ⁄ (Equation 9)
Similarly, the single-ended output resistance RSE_PO_TX at TXDN can be calculated from the following equation:
DVTXDN = ----------------------------------------------------------------------- RSE_PO_TX TXDN ( ) – DVTXDN DVCM_TX 2IREF -------------------------------------------------- – RREF_RT 2 ⁄ (Equation 10)

##### 5.1.1.4 Return Loss

The M-TX return loss parameters are based on a mixed-mode S-parameter matrix. The single ended S-parameters are characterized using the reference impedance RREF_RT/2. The characterization can be done with a setup as illustrated in Figure 26. In the figure, VC denotes the common-mode voltage and VD denotes the differential voltage.

![Figure 26 — Measurement Setup for M-TX Return Loss](images/fig-26.png)

**Figure 26 — Measurement Setup for M-TX Return Loss**

The common-mode transmitter return loss, SCCTX, and the differential transmitter return loss, SDDTX, are defined for an M-TX transmitting a repetitive CRPAT into a reference load RREF_RT/4 for SCCTX, and RREF_RT for SDDTX. SDDTX and SCCTX parameters are considered to be informative.When an M-TX supports Large Amplitude and Small Amplitude its SCCTX and SDDTX should conform with the specification limits for both amplitudes. SCCTX and SDDTX are defined at the PINs such that they include contributions from the on-chip circuitry as well as from the package. The SDDTX template is shown in Figure 27 along with the return loss at corner frequencies fHS_MIN, fHS and fHS_MAX. SCCTX is defined for frequencies up to fHS_MAX. An M-TX should fulfill both the common-mode transmitter return loss SCCTX and the differential transmitter return loss SDDTX specification limits.

| Frequency | fHS_MIN | fHS | fHS_MAX |
|---|---|---|---|
| HS-G1 | -17 | -10 | -7 |
| HS-G2 | -17 | -4.8 | -3 |
| HS-G3 | -13 | -3.8 | -2 |
| HS-G4 | -11 | -2.2 | -1 |
| HS-G5 | -7.2 | -2.2 | -1 |


![Figure 27 — Template for Differential Transmitter Return Loss SDDTX](images/fig-27.png)

**Figure 27 — Template for Differential Transmitter Return Loss SDDTX**


##### 5.1.1.5 LINE Disturbance during M-TX Power-up

An M-TX in a Type-I LINK shall not cause a LINE condition upon the transition from the UNPOWERED to a POWERED state which can be detected as a non-squelch state by the SQ-RX of the LANE. The allowed LINE disturbance upon such a transition of an M-TX is hence restricted by the squelch pulse rejection as defined in Section 5.2.5. Squelch detection is not used in a Type-II LINK. Hence, there is no restriction of the LINE disturbance caused by an M-TX upon the transition from the UNPOWERED state to a POWERED state in such a LINK.

##### 5.1.1.6 Common M-TX Parameters

The common electrical and timing parameters of an M-TX are listed in Table 15.


**Table 15 — Common M-TX Parameters**
| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| M-TX Electrical |  |  |  |  |
| VDIF_DC_LA_RT_TX | 240 | 300 | mV | Large Amplitude differential TX DC voltage when the M-TX is terminated8. Defined for RREF_RT1 and test pattern2. See Section 5.1.1.2. |
| VDIF_AC_LA_RT_TX3 | 220 | 310 | mV | Large Amplitude differential TX AC voltage when the M-TX is terminated8. Defined for RREF_RT1 and CRPAT4. See Section 5.1.1.2. |
| VDIF_DC_LA_NT_TX | 480 | 600 | mV | Large Amplitude differential TX DC voltage when the M-TX is not terminated8. Defined for RREF_NT5 and test pattern2. See Section 5.1.1.2. |
| VDIF_AC_LA_NT_TX3 | 440 | 620 | mV | Large Amplitude differential TX AC voltage when the M-TX is not terminated8. Defined for RREF_NT5 and CRPAT4. See Section 5.1.1.2. |
| VDIF_DC_SA_RT_TX | 100 | 190 | mV | Small Amplitude differential TX DC voltage when the M-TX is terminated8. Defined for RREF_RT1 and test pattern2. See Section 5.1.1.2. |
| VDIF_AC_SA_RT_TX3 | 80 | 200 | mV | Small Amplitude differential TX AC voltage when the M-TX is terminated8. Defined for RREF_RT1 and CRPAT4. See Section 5.1.1.2. |
| VDIF_DC_SA_NT_TX | 200 | 380 | mV | Small Amplitude differential TX DC voltage when the M-TX is not terminated8. Defined for RREF_NT5 and test pattern2. See Section 5.1.1.2. |
| VDIF_AC_SA_NT_TX3 | 160 | 400 | mV | Small Amplitude differential TX AC voltage when the M-TX is not terminated8. Defined for RREF_NT5 and CRPAT4. See Section 5.1.1.2. |
| VCM_LA_TX | 240 | 310 | mV | Large Amplitude common-mode TX voltage8. Defined for RREF_RT1 or RREF_NT5 and CRPAT6. See Section 5.1.1.2. |
| VCM_SA_TX | 80 | 240 | mV | Small Amplitude common-mode TX voltage8. Defined for RREF_RT1 or RREF_NT5 and CRPAT6. See Section 5.1.1.2. |


| Symbol | Values |  | Unit | Description |
|---|---|---|---|---|
|  | Min. | Max. |  |  |
| M-TX Resistance |  |  |  |  |
| RSE_TX | 40 | 60 | Ω | Single-ended output resistance. Defined for RREF_RT1. See Section 5.1.1.3. |
| RSE_PO_TX |  | 10 | kΩ | Single-ended output resistance in STALL or SLEEP states. Defined for RREF_RT1. See Section 5.1.1.3. |
| M-TX Return Loss |  |  |  |  |
| SCCHS_G1_TX |  | -6.0 | dB | Common-mode transmitter return loss. Defined for (RREF_RT/4)1 up to fHS_MAX and test pattern6. See Section 5.1.1.4. |
| SCCHS_G2_TX |  | -4.0 | dB | Common-mode transmitter return loss. Defined for (RREF_RT/4)1 up to fHS_MAX and test pattern6. See Section 5.1.1.4. |
| SCCHS_G3_TX |  | -2.0 | dB | Common-mode transmitter return loss. Defined for (RREF_RT/4)1 up to fHS_MAX and test pattern6. See Section 5.1.1.4. |
| SCCHS_G4_TX |  | -2.0 | dB | Common-mode transmitter return loss. Defined for (RREF_RT/4)1 up to fHS_MAX and test pattern6. See Section 5.1.1.4. |
| SCCHS_G5_TX |  | -2.0 | dB | Common-mode transmitter return loss. Defined for (RREF_RT/4)1 up to fHS_MAX and test pattern6. See Section 5.1.1.4. |

Note: 1. External reference load RREF_RT and a reference impedance ZREF_RT that conform to SRLREF_RT. 2. Defined when driving both a DIF-N and a DIF-P LINE state. 3. The M-TX HS-G3, HS-G4 AC differential amplitude voltages are validated through eye-mask conformance at the end of a reference channel, CH1 or CH2, using a CRPAT test pattern. The M-TX HS-G5 AC differential amplitude voltages are validated through eye-mask conformance at the end of a reference channel, CH1, using a CRPAT test pattern. See Section 5.1.2.9. 4. Measurement based on accumulative eye diagram. Measurements are accomplished using the Compliant Random Pattern (CRPAT). 5. External reference load RREF_NT and capacitances at TXDP and at TXDN within the limit of CPIN_RX. 6. Defined for a repetitive CRPAT. 7. The listed parameters should be measured with de-emphasis turned off. 8. VCM_TX and VDIF_TX min values are increased for HS-G5 performance and are utilized for other HS-Gears to limit complexity of implementations.
