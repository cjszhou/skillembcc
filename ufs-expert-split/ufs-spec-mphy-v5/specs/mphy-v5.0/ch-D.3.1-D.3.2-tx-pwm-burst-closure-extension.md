---
spec: M-PHY
spec_version: "v5.0"
section: "D.3.1-D.3.2"
title: "D.3.1 TX_PWM_BURST_Closure_Extension ... D.3.2 M-TX and M-RX Polarity Control"
parent_sections: ["Annex D Setting of Attributes Values (informative)", "D.3 Interpretation of Certain Attributes"]
pdf_pages: "228-229"
printed_pages: "208-209"
has_tables: true
figures: []
---

# D.3.1 TX_PWM_BURST_Closure_Extension

The protocol above the M-TX determines the value of the PWM BURST Closure length for the M-TX from the RX_PWM_BURST_Closure_Length_Capability value of the M-RX and requirements of the protocols above the M-RX and M-TX. The RX_PWM_BURST_Closure_Length_Capability value of the M-RX communicates to the local protocol any extra cycles needed by the PHY to flush the pipeline. In case the remote protocol requires additional clock cycles for symbol or PAYLOAD processing, the protocol may adopt any of the following methods. In the first method, the local protocol at M-TX lengthens PWM-BURST by setting TX_PWM_BURST_Closure_Extension. The value of TX_PWM_BURST_Closure_Extension should be set to greater than, or equal to, the sum of the value of RX_PWM_BURST_Closure_Length_Capability and the number of additional clock cycles required by the remote protocol. The sum of the additional clock cycles needed by the remote protocol at M-RX and the maximum limit of RX_PWM_BURST_Closure_Length_Capability set by the protocol cannot exceed 255 SI. In addition, the local protocol at M-TX should get the value of RX_PWM_BURST_Closure_Length_Capability of the remote M-RX from the remote protocol. Also, the local protocol at M-TX should get any additional clock cycles required by the remote protocol through protocol level communication. In the second method, the local protocol at M-TX inserts the needed number of FILLERs before requesting a TAIL-OF-BURST sequence, i.e. before issuing M-LANE-BurstEnd.request, at the end of the last PAYLOAD of a PWM-BURST. The local protocol at M-TX should set the value of to greater than, or equal to, the value of RX_PWM_BURST_Closure_Length_Capability. D.3.2

#### D.3.2 M-TX and M-RX Polarity Control

With the TX_DRIVER_POLARITY and RX_RECEIVER_POLARITY attributes, MPHY provides the ability to adapt to any potential MPHY LINE-interface pin-swap at the device level and reduces constraints for routing the high-speed LINE traces on a PCB. Pin swaps and LINE crossing on PCB traces can be compensated by programming TX_DRIVER_POLARITY and/or RX_RECEIVER_POLARITY according to the PCB trace polarity. TX_DRIVER_POLARITY and RX_RECEIVER_POLARITY are system-dependent attributes that are independent of LINE-RESET. If TX_DRIVER_POLARITY or RX_RECEIVER_POLARITY are changed to new values by the Protocol after the initial local RESET, the Protocol should change these attribute values to the new values after a subsequent local RESET is applied and de-asserted, and before M-TX or M-RX is requested to exit HIBERN8 state.
Annex E Guidance for Protocols on Managing LANE-to-LANE Skew (informative) This annex provides recommendations for skew parameters in a SUB-LINK with multiple LANEs. As shown in Figure 67, a SUB-LINK subsystem consists of a LANE management controller and M-TX on the transmitting side of the SUB-LINK, interconnect, and LANE management controller and M-RX on the receiving side of the SUB-LINK. The interconnect can be only completely galvanic. LANE-to-LANE skew (L2L skew) must be considered in the case where there are multiple LANEs transmitting data, and where it is desired to optimally reuse hardware in the LANE management controller. Architecture decisions for the LANE management controller are based on the use of an optimized clocking mechanism, maximum skew possible between Symbol clocks of data LANEs of multiple RMMIs, shift register depth requirements, and possibly a de-skewing mechanism to be adopted along with throughput desired. M-TX and M-RX skew parameters originate due to clock generation, clock routing skews and analog block skews due to device mismatches. The total skew can be a combination of UIHS lengths and fixed delays in terms of propagation time. Interconnect induced skew parameters are generally independent of GEAR, and are in terms of propagation time. Although this annex does not discuss use-cases involving implementations with a large number of LANEs within a SUB-LINK, a higher number of LANEs tends to correlate with increased skew. Parameters defined in this document pertaining to skew parameters, and the sections where the definitions can be found, are shown in Table 58.


**Table 58 — LANE to LANE Skew Parameters**
| Parameter | Section | Description |
|---|---|---|
| HS-TX | 5.1.2.4 | M-TX in HS-MODE |
| PWM-TX | 5.1.3.3 | M-TX in PWM-MODE |
| SYS-TX | 5.1.4.2 | M-TX in SYS-MODE |
| HS-RX | 5.2.2.1 | M-RX in HS-MODE |
| PWM-RX | 5.2.3.4 | M-RX in PWM-MODE |
| SYS-RX | 5.2.4.1 | M-RX in SYS-MODE |

