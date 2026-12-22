---
spec: UniPro
spec_version: "v1.8"
section: "9.3"
title: "9.3 DME Service Functionality and Features"
parent_sections: ["9 Device Management Entity (DME)"]
pdf_pages: "287-287"
printed_pages: "265-265"
has_tables: true
figures: []
---

# 9.3 DME Service Functionality and Features

Three types of reset are defined in this section, UniPro Cold Reset, UniPro Warm Reset and EndPointReset. The provision of these resets is mandatory for a UniPro implementation. Cold Reset and Warm Reset affect the entire UniPro stack, Transport Layer (L4) through PHY Adapter Layer (L1.5), and the respective Attributes, on the local side of a Link. The difference between Warm Reset and Cold Reset is that Cold Reset clears statistics, while Warm Reset does not. EndPointReset is a method to trigger a reset of the peer Device Application over the Link. The effect of the EndPointReset trigger on the Application, if any, is endpoint-specific and out of scope for this document. The different types of reset are summarized in Table 96.


**Table 96 — Reset Scope and Triggers**
| Reset Type | Reset Scope |  |  | Local Trigger | Remote Trigger | Results in Boot Procedure |
|---|---|---|---|---|---|---|
|  | UniPro Stack, including Attributes | UniPro Statistics | Endpoint Application |  |  |  |
| UniPro Cold Reset | YES | YES | NO | POR, Application | – | YES |
| UniPro Warm Reset | YES | NO | NO | Application | – | YES |
| EndPointReset | NO | NO | YES | – | TRG_EPR | NO |

At the end of a UniPro Cold Reset or UniPro Warm Reset procedure, the UniPro Link is disabled and it can either be instructed to enter the Off State (DME_POWEROFF.req), or a Boot process shall be initiated (DME_ENABLE.req). For further information see Figure 105 and Section 9.11.2. The three types of reset are described in Section 9.3.1, Section 9.3.2 and Section 9.3.3. The assumed features of other layers are defined in Section 9.7.
