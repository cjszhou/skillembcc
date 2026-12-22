---
spec: UniPro
spec_version: "v1.8"
section: "7"
title: "7 Network Layer (L3)"
parent_sections: []
pdf_pages: "209-209"
printed_pages: "187-187"
has_tables: false
figures: ["73"]
---

# 7 Network Layer (L3)

This section defines the service provided by the Network Layer, its protocol behavior and the Network Protocol Data Units (N_PDUs) used by the Network Layer. It aims at providing as much implementation flexibility as possible given the restrictions needed to achieve a high degree of interoperability. Figure 73 shows the SAP model used for the Network Layer. The Network service to the Transport Layer is provided through two Traffic Class-specific Service Access Points (N_TCx_SAP). The Network Layer in turn relies on the service provided by the appropriate DL_TCx_SAP. The Network Layer Management SAP (N_LM_SAP) is provided to the Device Management Entity (DME) for configuration and control purposes. The N_TRAPx_SAP is provided as an entry to divert or inject Long Header Packets from or to software such that an existing UniPro implementation can be extended in software to support future UniPro features when

![Figure 73 — Network Layer SAP Model](images/fig-73.png)

**Figure 73 — Network Layer SAP Model**

