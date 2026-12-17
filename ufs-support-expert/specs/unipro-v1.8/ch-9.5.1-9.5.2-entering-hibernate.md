---
spec: UniPro
spec_version: "v1.8"
section: "9.5.1-9.5.2"
title: "9.5.1 Entering Hibernate ... 9.5.2 Exiting Hibernate (Un-hibernate)"
parent_sections: ["9 Device Management Entity (DME)", "9.5 Hibernate"]
pdf_pages: "289-292"
printed_pages: "267-270"
has_tables: true
figures: ["100", "101", "102", "103"]
---

# 9.5.1 Entering Hibernate

Figure 100 shows a high level MSC flow for entering hibernate. A detailed flow showing SAP primitives is described in the following sections. The color coding in Figure 100 divides the hibernate entry flow down into steps that require exchanging data at the Application Layer, PA Layer and DME. The Hibernate Entry Flow is explained in two key phases:
- Phase 1, which describes the entry flow up until the Application is ready to start the enter
hibernation procedure.
- Phase 2, which describes the entry flow after the Application has instructed the UniPro stack to
enter hibernation.

|  |
|---|
| PACP_PWR to Hibernate |
|  |
| Hibernate L4 |
| Hibernate L3 |
| Hibernate L2 |


![Figure 100 — Hibernate High Level Entry Flow](images/fig-100.png)

**Figure 100 — Hibernate High Level Entry Flow**


##### 9.5.1.1 Hibernate Entry Phase 1 Flow for Peer-to-Peer (P2P) Devices

Figure 101 depicts the Hibernate Entry Phase 1 MSC flow for a peer Device. The Application shall exchange pre-condition Messages for hibernate entry at the Application level before a UniPro stack can enter hibernate. Annex F provides an informative description of these pre-condition Messages. These recommended pre- conditions guarantee that there is no outstanding data in the UniPro stack. Once the Application level pre-

![Figure 101 — Hibernate Entry Flow Phase 1](images/fig-101.png)

**Figure 101 — Hibernate Entry Flow Phase 1**


##### 9.5.1.2 Hibernate Entry Phase 2 Flow

Figure 102 depicts the Hibernate Entry Phase 2 flow in UniPro. Once the Application level pre-condition is completed, the Application shall initiate phase 2 sending a DME_HIBERNATE_ENTER.req to the DME. The DME in turn initiates UniPro stack hibernate by sending PA_LM_HIBERNATE_ENTER.req SAP primitive to the local PA Layer. The local PA Layer receives this request and places the M-PHY Link into hibernate using the PACP protocol (detailed description of PACP protocol can be found in Section 5.7.7). Once the PA Layer has successfully hibernated the M-PHY Link, subsequent layers of the local and peer UniPro stack (L4 to L2) shall be hibernated by the DME by sending a

|  |  |
|---|---|
| T_LM_HIBERNATE_ENTER.req | T_LM_HIBERNATE_ENTER.req |
| T_LM_HIBERNATE_ENTER.cnf_L | T_LM_HIBERNATE_ENTER.cnf_L |
|  |  |
| N_LM_HIBERNATE_ENTER.req | N_LM_HIBERNATE_ENTER.req |
| N_LM_HIBERNATE_ENTER.cnf_L | N_LM_HIBERNATE_ENTER.cnf_L |
|  |  |
| DL_LM_HIBERNATE_ENTER.req | DL_LM_HIBERNATE_ENTER.req |
| DL_LM_HIBERNATE_ENTER.cnf_L | DL_LM_HIBERNATE_ENTER.cnf_L |
|  |  |


![Figure 102 — Hibernate Entry Flow Phase 2](images/fig-102.png)

**Figure 102 — Hibernate Entry Flow Phase 2**


#### 9.5.2 Exiting Hibernate (Un-hibernate)

Figure 103 shows the hibernate exit flow. The Application shall be responsible for un-hibernating a UniPro Link. The Application shall initiate hibernate exit by sending DME_HIBERNATE_EXIT.req to the DME. The DME in turn initiates UniPro stack un-hibernate by sending PA_LM_HIBERNATE_EXIT.req SAP primitive to the local PA Layer. The local PA Layer receives this request and un-hibernates the M-PHY Link using the PACP protocol (detailed description of PACP protocol can be found in Section 5). Once the PA Layer has successfully un-hibernated the M-PHY Link, the DME shall un-hibernate subsequent layers of the local and peer UniPro stacks (L4 to L2) by sending a <layer-identifier>_LM_HIBERNATE_EXIT.req primitive to the respective layers. Hibernate PRE-exit Service Primitives, <layer-identifier>_LM_PRE_HIBERNATE_EXIT, may be added from the DME to the appropriate layers in order to allow the layers more time to wake-up from Hibernate
state (see Figure 103). In general, <layer-identifier>_LM_PRE_HIBERNATE_EXIT primitives should be used for waking up the layers (receive path) from the Hibernate state and <layer- identifier>_LM_HIBERNATE_EXIT primitives for activating the layers (transmit path) after wake-up. PA_LM_PRE_HIBERNATE_EXIT.ind primitive is sent from the PA Layer to the DME, and is used to indicate to the DME the correct time to perform <layer-identifier>_LM_PRE_HIBERNATE_EXIT during a peer Device initiated Hibernate Exit Procedure. The layers might receive data between PA_LM_PRE_HIBERNATE_EXIT.rsp_L and <layer-identifier>_LM_HIBERNATE_EXIT requests, and they shall be able to handle that data correctly, independent of the implementation of <layer-

| DME_HIBERNATE_EXIT.cnf_L | WaitTActive WaitRxWake Idle PA_LM_HIBERNATE_EXIT.ind (PWR_LOCAL) |
|---|---|
|  |  |
| DL_LM_HIBERNATE_EXIT |  |
| N_LM_HIBERNATE_EXIT |  |
| T_LM_HIBERNATE_EXIT |  |


|  |  |
|---|---|
| WaitTActive Idle | PA_LM_HIBERNATE_EXIT.ind (PWR_REMOTE) |
|  |  |
|  | DL_LM_HIBERNATE_EXIT |
|  | N_LM_HIBERNATE_EXIT |
|  | T_LM_HIBERNATE_EXIT |


![Figure 103 — Hibernate Exit Flow](images/fig-103.png)

**Figure 103 — Hibernate Exit Flow**

