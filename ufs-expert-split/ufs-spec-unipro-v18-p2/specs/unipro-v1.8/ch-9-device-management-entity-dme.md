---
spec: UniPro
spec_version: "v1.8"
section: "9"
title: "9 Device Management Entity (DME)"
parent_sections: []
pdf_pages: "285-286"
printed_pages: "263-264"
has_tables: false
figures: ["97"]
---

# 9 Device Management Entity (DME)

This section defines the services provided by the DME. It aims to provide as much implementation flexibility as possible given the restrictions needed to achieve a high degree of interoperability. The DME is the Service Provider with respect to Control (see Section 9.1) and Configuration (see Section 9.2) services described below. In turn, in order to fulfill the service provision, the DME assumes certain services from the Transport, Network, Data Link and PHY Adapter Layers. The DME service usage in relation to these layer services is explained in more detail in this section.

![Figure 97 — Device Management Entity SAP Model](images/fig-97.png)

**Figure 97 — Device Management Entity SAP Model**

The functionality of the DME can be divided into two entities, Control and Configuration.
