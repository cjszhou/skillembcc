---
spec: UniPro
spec_version: "v1.8"
section: "4.3.1-4.3.3"
title: "4.3.1 Service Primitives ... 4.3.3 Data Flow Through the Stack"
parent_sections: ["4 Architecture Overview (informative)", "4.3 Service Access Points (SAP)"]
pdf_pages: "36-38"
printed_pages: "14-16"
has_tables: false
figures: ["3"]
---

# 4.3.1 Service Primitives

SAPs consist of multiple Service Primitives that resemble function calls in software. However, unlike function calls, Service Primitives abstract fully from the employed implementation choices, e.g. hardware versus software. Furthermore, Service Primitive are actually typed messages, with an optional parameter list, that are exchanged between state machines. Thus, unlike function calls, their invocation does not return a value or cause the transmitting state machine to block, waiting for a return value; instead of waiting, a Device might, or might not, get an asynchronous message back, depending on specification details.
This document uses particular conventions for naming Service Primitives that are intended to highlight the direction in which the message is sent (transmit or receive) and whether the message initiates a transaction or is the consequence of a transaction requested elsewhere. These naming conventions for Service Primitive suffixes are explained in detail in Annex C.

#### 4.3.2 SAP Significance

SAPs defined in this document serve to modularize the Specification in a well-defined manner as shown in Figure 3. SAPs at the top of the UniPro stack have special significance for users because they constitute the only external interfaces to services provided by the UniPro stack. Currently, two external interfaces for Application use are defined, CPorts (T_SAP) and DME_SAP. Additional interfaces for specialized purposes, such as security protocols, might be added in future versions of this Specification.

![Figure 3 — Simplified Model of a Single UniPro Link Connecting Two Devices](images/fig-3.png)

**Figure 3 — Simplified Model of a Single UniPro Link Connecting Two Devices**

If the Application at Device A needs to send data to the Application at Device B, the data will pass via the T_SAP to the Transport Layer (L4), which passes the data via the N_SAP to the Network Layer (L3), which passes the data via the DL_SAP to the Data Link Layer (L2), which passes the data via the PA_SAP to the PHY Adapter Layer (L1.5), which passes the data via an interface belonging to the PHY to the PHY Layer (L1). The PHY communicates to the other PHY via the wiring (“medium”). At Device B, the data passes up the corresponding stack layers in reverse order. Note that [MIPI02] defines an optional normative signal-level interface in its Annex A that corresponds to the PHY_SAP in Figure 3.
