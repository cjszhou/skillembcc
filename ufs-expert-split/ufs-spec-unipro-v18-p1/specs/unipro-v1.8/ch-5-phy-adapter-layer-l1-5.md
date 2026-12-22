---
spec: UniPro
spec_version: "v1.8"
section: "5"
title: "5 PHY Adapter Layer (L1.5)"
parent_sections: []
pdf_pages: "55-55"
printed_pages: "33-33"
has_tables: false
figures: ["14"]
---

# 5 PHY Adapter Layer (L1.5)

The PHY Adapter (PA) Layer is an intermediate layer between L1 and L2 (see Figure 3). Figure 14 shows the SAP model used by the PHY Adapter Layer. Note that this figure only shows PHY Data Lanes; potential PHY Clock Lanes are not shown. The PA Layer service to the Data Link Layer is provided by means of the PHY Adapter Service Access Point (PA_SAP). The PA Layer in turn relies on the service provided by the PHY Service Access Points (PHY_SAPs). The PHY Adapter Layer Management SAP

![Figure 14 — PHY Adapter Layer SAP Model](images/fig-14.png)

**Figure 14 — PHY Adapter Layer SAP Model**

The PHY Adapter ensures that the UniPro protocol is independent of the PHY technology. To do so, it hides internal implementation details of the PHY from the Data Link Layer. The PHY Adapter Layer for M-PHY is called PA M-PHY. For off-chip communication, a UniPro implementation shall use a physical layer compliant with [MIPI02]. Future versions of the UniPro Specification may support and allow alternative physical layers for off-chip usage. Note that an on-chip implementation of UniPro is not restricted to any specific set of physical layer technologies.
