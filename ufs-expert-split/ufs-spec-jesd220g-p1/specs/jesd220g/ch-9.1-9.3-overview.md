---
spec: JESD220G
spec_version: "UFS 4.1"
section: "9.1-9.3"
title: "9.1 Overview ... 9.3 UniPro/UFS Transport Protocol Interface (Data Plane)"
parent_sections: ["9 UFS UIC Layer: MIPI Unipro"]
pdf_pages: "81-82"
printed_pages: "61-62"
has_tables: true
figures: ["9.1"]
---

# 9.1 Overview

UFS builds on the MIPI Unified Protocol (UniPro) as its Interconnect (Service Delivery Subsystem) to provide basic transfer capabilities to the UFS Transport Protocol (UTP) Layer. On the data plane UTP and UniPro communicate via the Service Primitives of the UniPro Transport Layer CPorts (T_CO_SAPs). Control plane interaction (e.g., discovery, enumeration and configuration of the Link) between higher layer protocol functions of UFS and UniPro are accomplished using the Device Management Entity Service Primitives as defined by the UniPro specification.

### 9.2 Architectural Model

UniPro is internally composed of several sub-layers which are all well defined by the MIPI UniPro specification [MIPI-UniPro]. In the context of UFS the entire UniPro protocol stack shall be viewed as a black box model (see Figure 9) to the greatest extent possible. The following sub-clauses therefore only:
- 
Specify number and type of the required interfaces between UFS and UniPro
- 
Specify the mapping between UFS and UniPro addressing scheme
- 
Select optional features and definable attributes of the UniPro specification

|  | LM | Transport (L4) |
|---|---|---|
|  | LM | Network (L3) |
|  | LM | Data Link (L2) |
|  | LM | PHY Adapter (L1.5) |
| PHY Tx PHY Rx |  |  |
|  |  |  |



![Figure 9.1 — UniPro Internal Layering View (a) and UniPro Black Box View (b)](images/fig-9-1.png)

**Figure 9.1 — UniPro Internal Layering View (a) and UniPro Black Box View (b)**


### 9.3 UniPro/UFS Transport Protocol Interface (Data Plane)

UniPro provides CPorts as conceptual interfaces to applications or protocol layers on top of UniPro. CPorts can be viewed as instantiations of the T_CO_SAPs as specified in 8.8 of the UniPro specification. The physical implementation of a T_CO_SAP was deliberately not defined in MIPI as implementers should be free to choose, e.g., a SW implementations of higher UniPro layers, HW implementations based on buffering per CPort or DMA channels per CPort, etc. A Service Access Point (SAP) provides Service Primitives (SP) which can be used by specifications of applications or protocols as UFS on top of UniPro to define their interactions. For more information on the concept of SAP/SP in protocol specifications please refer to Annex C of the UniPro specification. The T_CO_SAP provides the following core data transfer service primitives (see UniPro specification 8.8.1):
- 
T_CO_DATA.req( MessageFragment, EOM) o Issued by service user of UniPro to send a message (Fragment) NOTE Whenever a UFS layer requests the UIC layer to transfer data that UFS layer shall ensure that the last fragment of said data will be transmitted with the EOM flag set. One way to ensure such a behavior is for the UFS layer to invoke this UIC data transfer service primitive only once per atomic protocol data unit (e.g., once per UFS Transport Layer ‘UPIU’) with the EOM flag set to ‘true’ always.
- 
T_CO_DATA.cnf_L( L4CPortResultCode ) o Issued by UniPro to report the result of a Message (Fragment) transfer request
- 
T_CO_DATA.ind( MessageFragment, EOM, SOM, MsgStatus ) o Issued by UniPro to deliver a received Message (Fragment) towards the service user o EOM informs the service user that this is the last Message Fragment (EndOfMessage) o SOM informs the service user that this is the first Message Fragment (StartOfMessage)
- 
T_CO_DATA.rsp_L( ) o Issued by a service user of UniPro to report readiness to receive the next Message (Fragment)
