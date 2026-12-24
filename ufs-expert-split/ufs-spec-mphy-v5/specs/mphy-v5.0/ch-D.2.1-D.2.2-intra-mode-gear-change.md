---
spec: M-PHY
spec_version: "v5.0"
section: "D.2.1-D.2.2"
title: "D.2.1 Intra-MODE GEAR Change ... D.2.2 Inter-MODE Gear Change"
parent_sections: ["Annex D Setting of Attributes Values (informative)", "D.2 Attribute Values Changed with LANE Speed Setting"]
pdf_pages: "227-228"
printed_pages: "207-208"
has_tables: false
figures: []
---

# D.2.1 Intra-MODE GEAR Change

The following attribute pairs should be changed when a LANE needs to be switched from one HS_GEAR to another HS_GEAR (Intra-MODE change), while accommodating the restrictions in Table 56:
- 
TX_HSGEAR and RX_HSGEAR – for a different HS-GEAR in the same RATE series
- 
TX_HSRATE_Series and RX_HSRATE_Series – for the same HS-GEAR in a different RATE series
- 
TX_HSGEAR and RX_HSGEAR, TX_HSRATE_Series and RX_HSRATE_Series – for a different HS-GEAR in a different RATE series D.2.2

#### D.2.2 Inter-MODE Gear Change

When LANE settings need to be changed from one MODE to another, the TX_MODE and RX_MODE attribute values should be changed, while accommodating the restrictions in Table 56, along with the attribute pairs listed in Section D.2.1 based on the MODE and GEAR being requested.
D.3

### D.3 Interpretation of Certain Attributes

D.3.1

#### D.3.1 TX_PWM_BURST_Closure_Extension

The protocol above the M-TX determines the value of the PWM BURST Closure length for the M-TX from the RX_PWM_BURST_Closure_Length_Capability value of the M-RX and requirements of the protocols above the M-RX and M-TX. The RX_PWM_BURST_Closure_Length_Capability value of the M-RX communicates to the local protocol any extra cycles needed by the PHY to flush the pipeline. In case the remote protocol requires additional clock cycles for symbol or PAYLOAD processing, the protocol may adopt any of the following methods. In the first method, the local protocol at M-TX lengthens PWM-BURST by setting TX_PWM_BURST_Closure_Extension. The value of TX_PWM_BURST_Closure_Extension should be set to greater than, or equal to, the sum of the value of RX_PWM_BURST_Closure_Length_Capability and the number of additional clock cycles required by the remote protocol. The sum of the additional clock cycles needed by the remote protocol at M-RX and the maximum limit of RX_PWM_BURST_Closure_Length_Capability set by the protocol cannot exceed 255 SI. In addition, the local protocol at M-TX should get the value of RX_PWM_BURST_Closure_Length_Capability of the remote M-RX from the remote protocol. Also, the local protocol at M-TX should get any additional clock cycles required by the remote protocol through protocol level communication. In the second method, the local protocol at M-TX inserts the needed number of FILLERs before requesting a TAIL-OF-BURST sequence, i.e. before issuing M-LANE-BurstEnd.request, at the end of the last PAYLOAD of a PWM-BURST. The local protocol at M-TX should set the value of TX_PWM_BURST_Closure_Extension to greater than, or equal to, the value of RX_PWM_BURST_Closure_Length_Capability. D.3.2

#### D.3.2 M-TX and M-RX Polarity Control

With the TX_DRIVER_POLARITY and RX_RECEIVER_POLARITY attributes, MPHY provides the ability to adapt to any potential MPHY LINE-interface pin-swap at the device level and reduces constraints for routing the high-speed LINE traces on a PCB. Pin swaps and LINE crossing on PCB traces can be compensated by programming TX_DRIVER_POLARITY and/or RX_RECEIVER_POLARITY according to the PCB trace polarity. TX_DRIVER_POLARITY and RX_RECEIVER_POLARITY are system-dependent attributes that are independent of LINE-RESET. If TX_DRIVER_POLARITY or RX_RECEIVER_POLARITY are changed to new values by the Protocol after the initial local RESET, the Protocol should change these attribute values to the new values after a subsequent local RESET is applied and de-asserted, and before M-TX or M-RX is requested to exit HIBERN8 state.
