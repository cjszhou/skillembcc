---
spec: UniPro
spec_version: "v1.8"
section: "8"
title: "8 Transport Layer (L4)"
parent_sections: []
pdf_pages: "233-233"
printed_pages: "211-211"
has_tables: false
figures: ["80"]
---

# 8 Transport Layer (L4)

This section defines the service provided by the Transport Layer, its protocol behavior and the Transport Protocol Data Units (T_PDUs) used by the Transport Layer (TL). It aims to provide as much implementation flexibility as possible given the restrictions needed to achieve a high degree of interoperability. Figure 80 shows the SAP model used for the Transport Layer. The Transport service to the Application Layer is provided by means of the Transport Layer Connection-oriented Service Access Point (T_CO_SAP). The Transport Layer in turn relies on the service provided by the N_TCx_SAP. The Transport Layer Management SAP (T_LM_SAP) is provided to the Device Management Entity (DME) for configuration and control

![Figure 80 — Transport Layer SAP Model](images/fig-80.png)

**Figure 80 — Transport Layer SAP Model**

