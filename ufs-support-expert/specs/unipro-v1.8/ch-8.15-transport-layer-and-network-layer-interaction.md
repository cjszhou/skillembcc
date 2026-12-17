---
spec: UniPro
spec_version: "v1.8"
section: "8.15"
title: "8.15 Transport Layer and Network Layer Interaction"
parent_sections: ["8 Transport Layer (L4)"]
pdf_pages: "280-281"
printed_pages: "258-259"
has_tables: false
figures: ["96"]
---

# 8.15 Transport Layer and Network Layer Interaction

The generation of a T_CO_DATA.req results in the generation of one or multiple Network Layer-specific N_DATA_SHDR.req Service Primitives by the Transport Layer, in case:
- The Segment processing for transmission has been performed successfully
- The Service Primitives are called correctly, i.e. the parameters are in the defined valid range
The receipt of one or multiple Network Layer-specific N_DATA_SHDR.ind Service Primitives associated with delivery of a data unit causes the Transport Layer to generate a T_CO_DATA.ind, in case:
- The Segment processing for reception has been performed successfully (even with a potentially incomplete Message)
The Message Sequence Chart in Figure 96 illustrates a possible interaction scenario between a Transport Layer and a Network Layer. For simplicity, certain parameters, e.g. DestDeviceID_Enc), are left out. When appropriate, settings of header fields are embedded for a better understanding.

![Figure 96 — MSC of Network Layer and Transport Layer Interaction](images/fig-96.png)

**Figure 96 — MSC of Network Layer and Transport Layer Interaction**

258
