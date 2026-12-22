---
spec: UniPro
spec_version: "v1.8"
section: "9.7-9.8"
title: "9.7 Features Assumed From Other Layers ... 9.8 DME_SAP"
parent_sections: ["9 Device Management Entity (DME)"]
pdf_pages: "294-295"
printed_pages: "272-273"
has_tables: false
figures: []
---

# 9.7 Features Assumed From Other Layers

The DME is associated with:
- the local Transport layer via the layer’s T_LM_SAP as defined in Section 8.9
- the local Network layer via the layer’s N_LM_SAP as defined in Section 7.7
- the local Data Link layer via the layer’s DL_LM_SAP as defined in Section 6.4
- the local PHY Adapter layer via the layer’s PA_LM_SAP as defined in Section 5.4
The DME requires each associated layer to support the following features:
- The GET, SET, RESET (COLD, WARM), ENABLE and HIBERNATE (ENTER, EXIT)
primitives The DME further requires the PHY Adapter layer to support the following features:
- Methods to send and receive the Link Startup Sequence
- Methods to send and receive the EndPointReset trigger

### 9.8 DME_SAP

The primitives on this Service Access Point are intended to be used by an Application Layer, that is, a component that is higher in the reset hierarchy than the UniPro stack.
