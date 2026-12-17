---
spec: UniPro
spec_version: "v1.8"
section: "D.1"
title: "D.1 Multiplexed CPort Signal Interface"
parent_sections: ["Annex D CPort Signal Interface (informative)"]
pdf_pages: "360-361"
printed_pages: "338-339"
has_tables: false
figures: ["142", "143"]
---

# D.1 Multiplexed CPort Signal Interface

A multiplexed CPort signal interface is presented in Figure 142. If only a single multiplexed CPort interface is implemented, the UniPro L4 arbitration scheme collapses and a UniPro L4 arbiter is no longer required. However, the multiplexed CPort interface requires arbitration in the Application Layer. All CPort streams from the Application are multiplexed into a single physical CPort signal interface at the UniPro boundary. An arbiter is used to select the active CPort stream and CPort ID based on the selected arbitration policy favored by the Application.

![Figure 142 — Top Level Multiplexed CPort Signal Interface Diagram](images/fig-142.png)

**Figure 142 — Top Level Multiplexed CPort Signal Interface Diagram**

CPort arbitration is Segment based. An Application controls which Message Fragment should be sent first, and therefore there is only one set of data lines. The arbiter selects the priority and order of Segments of different CPorts, and can implement any kind of priority scheme such as round-robin or priority encoded.
D.1.1

#### D.1.1 Signal Definition

The multiplexed CPort signal interface, depicted in Figure 143, consists of five signal groups:
- Global, which includes the clock
- T_CO_DATA.req, which includes the short-header data transmission signals
- T_CO_DATA.ind, which includes the short-header data reception signals
- T_CO_FLOWCONTROL.req, which includes the flow-control transmission signals
- TX Status and Arbitration, which includes optional signals for external TX CPort arbitration

![Figure 143 — Multiplexed CPort Signal Interface Example](images/fig-143.png)

**Figure 143 — Multiplexed CPort Signal Interface Example**

All signals of the CPort signal interface are synchronous to the rising edge of t_clk. The T_CO_DATA.req, T_CO_DATA.ind and T_CO_FLOWCONTROL.req reflect the UniPro T_CO_SAP. The Application has a TX CPort arbiter that controls which Fragment is sent to which CPort, and at what time. If the interface consists of multiple CPorts, this Application controlled arbitration cannot control nor effect the UniPro Transport Layer CPort arbitration between multiple physically implemented multiplexed CPorts. For example, if there are a few Fragments queued at more than one UniPro CPort, only the Application layer defines the order of transmission of these Fragments. The CPort signal interface multiplexes CPort data transfers in order to limit the number of signals, and because data is serialized by the UniPro stack. The UniPro stack can assist the arbitration through the Status and Arbitration signal group. There is no need for similar arbitration signals at the RX side, as the data is serialized before being transferred over the UniPro Link. A detailed description of the CPort interface signals is shown in Table 108.
