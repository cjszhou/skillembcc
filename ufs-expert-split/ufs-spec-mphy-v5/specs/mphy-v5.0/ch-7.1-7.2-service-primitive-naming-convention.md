---
spec: M-PHY
spec_version: "v5.0"
section: "7.1-7.2"
title: "7.1 Service Primitive Naming Convention ... 7.2 M-TX-DATA and M-RX-DATA SAP"
parent_sections: ["7 The Protocol Interface"]
pdf_pages: "140-143"
printed_pages: "120-123"
has_tables: true
figures: []
---

# 7.1 Service Primitive Naming Convention

This document uses an OSI-conforming naming convention for service primitives. Service primitive names are structured as follows: <service-primitive>::= <name-of-service-primitive> ( {<parameter>, }*) <name-of-service-primitive> ::= <layer-identifier> - <service-primitive-name> . <primitive> <parameter> ::= <service control information> | <service user data> <layer-identifier> ::= M (or M-LANE or M-CTRL) <service-primitive-name> ::= e.g. SYMBOL | PREPARE | CFGGET | CFGSET | … <primitive> ::= request | indication | response | confirm Services are specified by describing the service primitives and parameters that characterize them. A service may have one or more related primitives that constitute the activity that is related to that particular service. Each service primitive may have zero or more parameters that convey the information required to provide the service. A primitive can be one of four generic types:
- 
Request: The request primitive is passed from the Protocol Layer to a MODULE to request that a service is initiated by the MODULE.
- 
Indication: The indication primitive is passed from a MODULE to the Protocol Layer to indicate an event that is significant to the Protocol Layer. This event may be logically related to a remote service request, or it may be caused by a LANE event.
- 
Response: The response primitive is passed from Protocol Layer to a MODULE to complete a procedure previously invoked by an indication primitive.
- 
Confirm: The confirm primitive is passed from a MODULE to the Protocol Layer to convey the results of one or more associated previous service requests.

### 7.2 M-TX-DATA and M-RX-DATA SAP

The M-TX-DATA SAP and M-RX-DATA SAP contain service primitives for data transfer between the Protocol Layer and the MODULEs of an M-PORT. More specifically, M-TX-DATA SAP provides service primitives for sending data, FILLER symbols, changing the LINE state between BURST-SAVE loop, and sending programmable synchronization pattern during SYNC period of HS-BURST. M-RX-DATA SAP provides service primitives to transfer received data, indicate LINE state change between BURST-SAVE loop and reception of FILLER symbols to the Protocol Layer. Each MODULE (M-TX or M-RX) shall have its own SAP (M-TX-DATA SAP or M-RX-DATA SAP, respectively). Table 26 and
Table 27 give an overview of the service primitives provided by the M-TX-DATA SAP and the M-RX-DATA SAP, respectively, and displays the respective section numbers.


**Table 26 — M-TX-DATA SAP Service Primitives**
| Name | Request | Indication | Response | Confirm |
|---|---|---|---|---|
| M-LANE-SYMBOL | 7.2.1 | n/a | n/a | 7.2.3 |
| M-LANE-PREPARE | 7.2.4 | n/a | n/a | 7.2.6 |
| M-LANE-SYNC | 7.2.7 | n/a | n/a | 7.2.8 |
| M-LANE-BurstEnd | 7.2.9 | n/a | n/a | 7.2.11 |
| M-LANE-SaveState | n/a | 7.2.13 | n/a | n/a |
| M-LANE-AdaptStart | 7.2.15 | n/a | n/a | 7.2.16 |
| M-LANE-AdaptComplete | n/a | 7.2.17 | n/a | n/a |



**Table 27 — M-RX-DATA SAP Service Primitives**
| Name | Request | Indication | Response | Confirm |
|---|---|---|---|---|
| M-LANE-SYMBOL | n/a | 7.2.2 | n/a | n/a |
| M-LANE-PREPARE | n/a | 7.2.5 | n/a | n/a |
| M-LANE-BurstEnd | n/a | 7.2.10 | n/a | n/a |
| M-LANE-HIBERN8Exit | n/a | 7.2.12 | n/a | n/a |
| M-LANE-MRXSaveState | n/a | 7.2.14 | n/a | n/a |
| M-LANE-AdaptComplete | n/a | 7.2.17 | n/a | n/a |

There are parameters associated with some of these primitives. Table 28 defines the names, types and valid ranges of these parameters.


**Table 28 — Parameters of M-TX-DATA SAP and M-RX-DATA Service Primitives**
| Name | Type | Valid Range | Description |
|---|---|---|---|
| DataN_Ctrl | Boolean | FALSE, TRUE | Data symbol or control symbol selector |
| DataValue | Integer | 0 to 1023 | Normal PAYLOAD data. When 8b10b coding is enabled, the valid range is 0 to 255. |
| MarkerN_Filler | Boolean | FALSE, TRUE | MARKER or FILLER control symbol selection |
| MarkerNumber | Integer | 0 to 6 | Type of MARKER symbol selector |
| 3b4b_Error | Boolean | FALSE, TRUE | 3b4b Sub-block coding error |
| 5b6b_Error | Boolean | FALSE, TRUE | 5b6b Sub-block coding error |
| Res_Error | Boolean | FALSE, TRUE | Reserved symbol error |
| RD_Error | Boolean | FALSE, TRUE | Running Disparity error |
| State | Enum | SLEEP, STALL | Entering SAVE state |
| Status | Boolean |  | ACCEPTED, BUSY Indicates acceptance of symbol |
| SyncData | Integer | 0 to 1023 | Data for programmable synchronization sequence |
| WaitType | Enum | NoConfig, Config | Indicates minimum waiting time in SAVE state |

The following sections define the meaning of M-TX-DATA SAP and M-RX-DATA SAP service primitives and their associated parameters.
