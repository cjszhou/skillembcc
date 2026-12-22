---
spec: UniPro
spec_version: "v1.8"
section: "9.11.1-9.11.3"
title: "9.11.1 Reset Procedure ... 9.11.3 Boot Procedure Example (informative)"
parent_sections: ["9 Device Management Entity (DME)", "9.11 Reset and Boot Procedures"]
pdf_pages: "317-321"
printed_pages: "295-299"
has_tables: true
figures: ["106", "107", "108"]
---

# 9.11.1 Reset Procedure

The reset procedure is described in Section 9.3.

#### 9.11.2 Boot Procedure

The UniPro boot procedure follows a Cold Reset, including a power-on reset, or a Warm Reset. The boot procedure is invoked by the DME User using the DME_ENABLE.req primitive. The UniPro boot procedure is controlled by the DME, which ensures that the UniPro layers are initialized in order, beginning with L1.5 up to L4. Thus, the DME enables a layer only after the layer below it has reported that it is enabled. For example, the UniPro boot procedure ensures that L2 does not start its AFC exchange until the L1.5 exercises the Link Startup Sequence and reports that the PHY is operational. Upon receiving the DME_ENABLE.req primitive, each UniPro layer shall be enabled by the DME using the <layer-identifier>_LM_ENABLE_LAYER.req primitive. After being enabled, each layer shall perform its own initialization. Each layer shall use the <layer-identifier>_LM_ENABLE_LAYER.cnf_L primitive to indicate to the DME that the layer has completed initialization. At the end of this phase the Link reached the LinkDown state and the DME shall report this condition to the DME User using the DME_ENABLE.cnf_L primitive. The DME User shall proceed with the boot sequence and instruct the DME to transition the Link to the LinkUp state using the DME_LINKSTARTUP.req primitive. Upon receiving the DME_LINKSTARTUP.req primitive the DME shall startup L1.5 followed by L2 using the <layer-identifier>_LM_LINKSTARTUP.req primitive. Each layer shall use the <layer- identifier>_LM_STARTUP.cnf_L primitive to indicate to the DME that the layer has completed the respective layer startup procedure. The UniPro boot procedure ensures that L2 does not start its AFC exchange until the L1.5 exercises the Link Startup Sequence and reports that the PHY is operational. At the end of this phase, the Link reaches the LinkUp state and the DME shall report this condition to the DME User using the DME_LINKSTARTUP.cnf_L primitive. To be able to communicate through a UniPro stack, Network and Transport Layers also need to be configured. In particular, N_DeviceID and N_DeviceID_valid need to be configured in the Network Layer, and the Attributes for connection setup need to be set in the Transport Layer as described in Section 8.10.3. These Attributes are either automatically set to the defined reset values, or set by the Application before the Link is used. In the latter case, these Attributes should be set immediately after receiving the DME_LINKSTARTUP.cnf_L. After receiving the DME_LINKSTARTUP.cnf_L and configuring the Network Layer and Transport Layer Attributes, the boot process is complete and the Link is ready for data transfers. After reception of a failure confirmation DME_LINKSTARTUP.cnf_L(FAILURE), the Link is typically left in an unknown state with set-up inconsistencies between the local Device M-PHY and the peer Device M- PHY. Before a new Link start-up is attempted, the DME User should consider resetting and re-enabling the stack using the primitive DME_RESET.req followed by the primitive DME_ENABLE.req, to enable a LinkStartup re-attempt.

#### 9.11.3 Boot Procedure Example (informative)

The following three types of boot sequence are provided for reference:
- Default, which is shown in Figure 106.
- Peer initiated, which is shown in Figure 107.
- Figure 108 describes a special case where a peer Device-initiated sequence resulted in a Link
reaching LinkUp state, while receiving a DME_LINKLOST.ind primitive.

| LinkDown DME_LINKSTARTUP.req | PA_LM_LINKSTARTUP.req | DL_LM_LINKSTARTUP.req |
|---|---|---|
| DME_LINKSTARTUP.cnf_L(SUCCESS) |  |  |
|  | PA_LM_LINKSTARTUP.cnf_L(SUCCESS) |  |
|  |  |  |
|  |  | DL_LM_LINKSTARTUP.cnf_L |


![Figure 106 — Default Boot Procedure](images/fig-106.png)

**Figure 106 — Default Boot Procedure**


| LinkDown PA_LM_LINKSTARTUP.req | DL_LM_LINKSTARTUP.req |
|---|---|
| PA_LM_LINKSTARTUP.cnf_L(FAILURE) |  |
| DME_LINKSTARTUP.cnf_L(FAILURE) LinkDown PA_LM_LINKSTARTUP.ind |  |
| PA_LM_LINKSTARTUP.req |  |
| PA_LM_LINKSTARTUP.cnf_L(SUCCESS) |  |
|  |  |
|  | DL_LM_LINKSTARTUP.cnf_L |


![Figure 107 — Peer Initiated Boot Procedure](images/fig-107.png)

**Figure 107 — Peer Initiated Boot Procedure**



| Disabled PA_LM_ENABLE_LAYER.req |  | T_LM_ENABLE_LAYER.req |
|---|---|---|
| PA_LM_ENABLE_LAYER.cnf_L |  |  |
| ... |  |  |
|  |  | T_LM_ENABLE_LAYER.cnf_L |
| LinkDown PA_LM_LINKSTARTUP.req | DL_LM_LINKSTARTUP.req |  |
| PA_LM_LINKSTARTUP.cnf_L(SUCCESS) |  |  |
|  |  |  |
|  | DL_LM_LINKSTARTUP.cnf_L |  |


![Figure 108 — Link Lost Triggered Boot Procedure](images/fig-108.png)

**Figure 108 — Link Lost Triggered Boot Procedure**

