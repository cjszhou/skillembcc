---
spec: UniPro
spec_version: "v1.8"
section: "9.9-9.10"
title: "9.9 UniPro Versioning ... 9.10 UniPro States"
parent_sections: ["9 Device Management Entity (DME)"]
pdf_pages: "314-317"
printed_pages: "292-295"
has_tables: true
figures: ["105"]
---

# 9.9 UniPro Versioning

The DME shall keep the version information of the UniPro stack. The version information is passed to the local PA Layer version Attribute by the DME using the PA_LM_SET.req primitive before the Link startup operation. The version information mapping to a 16-bit Attribute field shall be as defined in Table 104.


**Table 104 — UniPro Version Information Mapping**
| Field | Bits | Values | Description |
|---|---|---|---|
| Unused | [15:10] | 0 | N/A |
| Connection Management Protocol Present | 9 | 1 | Connection Management Protocol present. |
|  |  | 0 | No Connection Management Protocol present. |
| Config Protocol Present | 8 | 1 | Config Protocol present. |
|  |  | 0 | No Config Protocol present. |
| Device Type | [7:4] | 0 | Endpoint |
| UniPro Version | [3:0] | 6 to 15 | Above version 1.8 |
|  |  | 5 | UniPro version 1.8 |
|  |  | 4 | UniPro version 1.61 |
|  |  | 3 | UniPro version 1.6 |
|  |  | 2 | UniPro version 1.41.00 |
|  |  | 1 | UniPro version 1.40.00 |
|  |  | 0 | Reserved value |

The Fields Connection Management Protocol Present and Config Protocol Present shall be set to zero.

### 9.10 UniPro States

Figure 105 shows an abstracted and simplified state diagram of the UniPro stack after power on and DME_RESET.req. After Power On, the stack is in the Disabled state until it gets a local request to start-up the Link (DME_ENABLE.req). It then moves to the LinkDown state and waits until it receives a confirmation of the LinkStartUp procedure (PA_LM_LINKSTARTUP.cnf_L). If the LinkStartUp sequence is successful, the stack moves to the LinkUp state and is ready to send and receive data. The stack can enter hibernate mode from LinkUp state upon receipt of a request from the DME. During Link configuration (such as a power mode change) the stack enters the LinkCfg state temporarily, during which time no data exchange is possible. Once the change in configuration is successfully applied, or it fails, the stack returns to the LinkUp state.

![Figure 105 — UniPro States](images/fig-105.png)

**Figure 105 — UniPro States**

Based on the UniPro state diagram shown in Figure 105, some restrictions are enforced on all DME_<service-primitive-name>.req and DME_<service-primitive-name>.ind primitives (see Section 9.8). These restrictions specify when a primitive is going to be executed, or when it shall be ignored by an implementation (see Table 105).


**Table 105 — DME_SAP Restrictions**
| Primitive | When Restricted (request ignored, indication not generated) |
|---|---|
| DME_SET.req | Restricted in the OFF and Disabled states. The Application or the implementation may additionally restrict use of DME_SET.req and DME_GET.req during Hibernate state. |
| DME_GET.req |  |
| DME_PEER_SET.req | In the OFF, Disabled, LinkDown, Hibernate and LinkLost states |
| DME_PEER_GET.req |  |
| DME_POWERON.req | In all states except the OFF state |
| DME_POWEROFF.req | In all states except the Disabled state |
| DME_ENABLE.req | In all states except the Disabled state |
| DME_ENDPOINTRESET.ind | In all states except the LinkUp state |
| DME_ENDPOINTRESET.req | In all states except the LinkUp state |
| DME_LINKLOST.ind | In all states except the LinkUp and Hibernate states |
| DME_LINKSTARTUP.ind | In all states except the LinkDown state |
| DME_LINKSTARTUP.req | In all states except the LinkDown state |
| DME_HIBERNATE_ENTER.ind | In all states except the LinkUp states |
| DME_HIBERNATE_ENTER.req | In all states except the LinkUp states |
| DME_HIBERNATE_EXIT.ind | In all states except the Hibernate state |
| DME_HIBERNATE_EXIT.req | In all states except the Hibernate state |
| DME_POWERMODE.ind | In all states except the LinkUp and LinkCfg states |
| DME_POWERMODE.req | In all states except the LinkUp state |
| DME_TEST_MODE.ind | In all states except the LinkDown state |
| DME_TEST_MODE.req | In all states except the LinkDown state |
| DME_QoS.ind | In all states except the LinkUp and LinkCfg state |

If a DME_SAP request control primitive is issued in a restricted state, the DME shall set the GenericErrorCode field in the local confirmation primitive to FAILURE. If a DME_SAP configuration primitive is issued in a restricted state, the DME shall set the ConfigResultCode field in the confirmation primitive to DME_FAILURE.
