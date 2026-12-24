---
spec: M-PHY
spec_version: "v5.0"
section: "Annex E"
title: "Annex E Guidance for Protocols on Managing LANE-to-LANE Skew (informative)"
parent_sections: []
pdf_pages: "229-233"
printed_pages: "209-213"
has_tables: true
figures: ["67"]
---

# Annex E Guidance for Protocols on Managing LANE-to-LANE Skew (informative)

Annex E Guidance for Protocols on Managing LANE-to-LANE Skew (informative) This annex provides recommendations for skew parameters in a SUB-LINK with multiple LANEs. As shown in Figure 67, a SUB-LINK subsystem consists of a LANE management controller and M-TX on the transmitting side of the SUB-LINK, interconnect, and LANE management controller and M-RX on the receiving side of the SUB-LINK. The interconnect can be only completely galvanic. LANE-to-LANE skew (L2L skew) must be considered in the case where there are multiple LANEs transmitting data, and where it is desired to optimally reuse hardware in the LANE management controller. Architecture decisions for the LANE management controller are based on the use of an optimized clocking mechanism, maximum skew possible between Symbol clocks of data LANEs of multiple RMMIs, shift register depth requirements, and possibly a de-skewing mechanism to be adopted along with throughput desired. M-TX and M-RX skew parameters originate due to clock generation, clock routing skews and analog block skews due to device mismatches. The total skew can be a combination of UIHS lengths and fixed delays in terms of propagation time. Interconnect induced skew parameters are generally independent of GEAR, and are in terms of propagation time. Although this annex does not discuss use-cases involving implementations with a large number of LANEs within a SUB-LINK, a higher number of LANEs tends to correlate with increased skew. Parameters defined in this document pertaining to skew parameters, and the sections where the definitions can be found, are shown in Table 58.
| Parameter | Section | Description |
|---|---|---|
| HS-TX | 5.1.2.4 | M-TX in HS-MODE |
| PWM-TX | 5.1.3.3 | M-TX in PWM-MODE |
| SYS-TX | 5.1.4.2 | M-TX in SYS-MODE |
| HS-RX | 5.2.2.1 | M-RX in HS-MODE |
| PWM-RX | 5.2.3.4 | M-RX in PWM-MODE |
| SYS-RX | 5.2.4.1 | M-RX in SYS-MODE |

A graphical representation of the point of measurement for each parameter is shown in Figure 67. A skew parameter is the aggregate skew possible at the indicated interface in the figure.

| M-TX M-TX RMMI | LANE LINE TXDP RXDP TXDN RXDN | M-RX M-RX RMMI |
|---|---|---|
|  | LANE |  |
| M-TX M-TX RMMI | LINE TXDP RXDP TXDN RXDN | M-RX M-RX RMMI |
|  | LANE |  |
| M-TX M-TX RMMI | LINE TXDP RXDP TXDN RXDN | M-RX M-RX RMMI |


|  |
|---|
| M-TX RMMI |
|  |
| M-TX RMMI |
| M-RX RMMI |
| M-RX RMMI |


![Figure 67 — Measurement Points](images/fig-67.png)

**Figure 67 — Measurement Points**

HS-MODE Skew Equations
M-TX HSSkew = – TL2L_SKEW_HS_TX TL2L_SKEW_TX_RMMI (Equation 45)
Interconnect HS Skew = – TL2L_SKEW_HS_RX TL2L_SKEW_HS_TX (Equation 46)
M-RX HSSkew = – TL2L_SKEW_RX_RMMI TL2L_SKEW_HS_RX (Equation 47)
PWM-MODE Skew Equations
M-TX PWM Skew = – TL2L_SKEW_PWM_TX TL2L_SKEW_TX_RMMI (Equation 48)
Interconnect PWM Skew = – TL2L_SKEW_PWM_RX TL2L_SKEW_PWM_TX (Equation 49)
M-RX PWM Skew = – TL2L_SKEW_RX_RMMI TL2L_SKEW_PWM_RX (Equation 50)
Two new parameters are defined in this annex for discussing the LANE-to-LANE skew. The first parameter, TL2L_SKEW_TX_RMMI, is the LANE-to-LANE skew on the transmitting side of the SUB-LINK, and is defined as the time difference between the TX_SymbolClk at the M-TX RMMIs in a SUB-LINK. For the purposes of this annex, an M-TX RMMI is assumed to be a synchronous interface to the M-TX, and as such is considered the T0 reference plane. Any symbol skew accumulated before TL2L_SKEW_TX_RMMI is not considered. TL2L_SKEW_RX_RMMI is defined as the time difference between two RX_SymbolClk that qualify reference data points, e.g., MARKER0, on M-RX-DATA SAP of the M-RX RMMIs in a SUB-LINK. TL2L_SKEW_RX_RMMI is a design parameter. The LANE management controller needs to respect TL2L_SKEW_RX_RMMI for implementation of adequate LANE recomposition. LANE management controllers at M-RX RMMI and M-TX RMMI have the option to exercise the de-skew mechanism of multiple LANEs in a given SUB-LINK by using training sequences and offsetting the phase of the reference clock either at M-RX or at M-TX. Table 59 shows the L2L skew parameter values for a galvanic-only interconnect,  in a tightly coupled use-case where latency requirements are stringent.


**Table 59 — L2L Skew Parameters for Tightly Coupled Use-case**
| Parameter | Value |  |
|---|---|---|
| TL2L_SKEW_HS_TX | 2 UIHS |  |
| TL2L_SKEW_PWM_TX | 2 * TPWM_TX |  |
| TL2L_SKEW_HS_RX | 2 UIHS + 33 ps |  |
| TL2L_SKEW_PWM_RX | 2 * TPWM_TX + 33 ps |  |
| TL2L_SKEW_RX_RMMI | HS-MODE | 5 UIHS |
|  | PWM-MODE | 5 * TPWM_RX |

In order to ensure interoperability between an M-PORT and a LANE management controller, the LANE management controller should be able to de-skew by at least ±1 SI at the M-RX RMMI. In this first example, a short interconnect (≤ 10 cm) using galvanic LINEs on a FR4-class PCB, travel time is about 6 ps/mm. From Table 59, the skew interconnect margin is 33 ps, which provides about 5 mm of physical length mismatch (33 ps ÷ 6 ps/mm ≈ 5 mm) over 10 cm, or about 5%, for a worst-case interconnect. Interconnect skew parameters are GEAR independent. Note, the UIHS values shown in Table 59 apply for all modes of communication.
Table 60 shows the L2L skew parameter values for another galvanic-only interconnect in a nominally coupled use-case where latency requirements are less stringent than in the previous example.


**Table 60 — L2L Skew Parameters for Nominally Coupled Use-case**
| Parameter | Value |  |
|---|---|---|
| TL2L_SKEW_HS_TX | 10 UIHS |  |
| TL2L_SKEW_HS_G4_TX | 20 UIHS |  |
| TL2L_SKEW_PWM_TX | 10 TPWM_TX |  |
| TL2L_SKEW_HS_RX | 30 UIHS |  |
| TL2L_SKEW_HS_G4_RX | 60 UIHS |  |
| TL2L_SKEW_PWM_RX | 30 TPWM_TX |  |
| TL2L_SKEW_HS_G5_TX | 40 UIHS |  |
| TL2L_SKEW_HS_G5_RX | 120 UIHS |  |
| TL2L_SKEW_RX_RMMI | HS-MODE | 40 UIHS @ HS-G1, HS-G2, HS-G3 |
|  |  | 80 UIHS @ HS-G4 |
|  |  | 160 UIHS @ HS-G5 |
|  | PWM-MODE | 40 TPWM_RX |

Annex F Guidance for Protocols on Managing ADAPT Sub-State and RX Equalization (informative) The purpose of the ADAPT sequence is to train an M-RX equalizer to adapt its filter characteristics to the channel. The properties of a channel depend predominantly on the material characteristics of the printed circuit board, the package and bonding material, the line length, and potential connectors involved. In addition to these mostly time-invariant properties, the channel characteristics may be influenced by temperature and voltage variations. F.1

### F.1 When to Use ADAPT

The specification does not mandate the use of ADAPT sequences. A protocol running on top of M-PHY should implement provisions to initiate the ADAPT sub-state, but should not enforce the use of ADAPT. In general, a long length Initial ADAPT sequence is intended only for the first M-RX calibration after power up, to train the M-RX equalizer onto the channel and M-TX characteristics. The Initial ADAPT sequence can also be used by the protocol when handling fatal LINK error recovery. A Refresh ADAPT sequence is much shorter than an Initial ADAPT sequence. Refresh ADAPT is intended to compensate for temperature and voltage drifts in the channel by incrementally adjusting the equalizer settings. However, a protocol may not always need to do this, particularly under the following conditions:
- 
The M-RX implementation can guarantee signal reception under worst-case channel conditions, specifically when an application uses a low-loss channel.
- 
Temperature and voltage drifts are compensated sufficiently by the implementation. An embedded application may not require an Initial ADAPT training sequence. For example, if the optimal equalizer settings are determined during laboratory bring-up and restored using vendor-specific sideband programming any time the LINK enters operation in HS-G4 and HS-G5. At the expense of additional power consumption, an M-RX may not need Refresh ADAPT training. It may continuously or periodically re-adapt its equalizer using information from toggling activities during an HS- BURST. There is no requirement to initiate ADAPT after HIBERN8 exit, as the equalizer settings are retained during HIBERN8. However, a Refresh ADAPT can be required after a lengthy HIBERN8 due to temperature and voltage drift. A protocol should initiate ADAPT after a change, which affects the signal waveform, e.g., the M-TX equalizer settings, the M-TX amplitude setting, or a HS RATE series change. F.2

### F.2 Detecting the Need for ADAPT

The M-PHY ADAPT sequence is an open-loop training. This specification does not define a means for an M-TX to detect if the M-RX equalizer training is successful. It is assumed that an M-RX receives data with the defined BER at the end of an ADAPT sequence. However, the protocol needs to ensure that channel degradations are monitored at the M-RX and that this information may be used by the peer M-TX to trigger an ADAPT sequence. F.3

### F.3 ADAPT Sequences in Lower HS-GEARS

This specification defines ADAPT for use in the HS-G4 and HS-G5 RATE series A and B only.
