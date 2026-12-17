---
spec: UniPro
spec_version: "v1.8"
section: "9.6"
title: "9.6 DME Power Mode Change"
parent_sections: ["9 Device Management Entity (DME)"]
pdf_pages: "293-293"
printed_pages: "271-271"
has_tables: false
figures: ["104"]
---

# 9.6 DME Power Mode Change

The power mode change from the local PA Layer’s perspective is depicted in Figure 46. Detailed description



![Figure 104 — Power Mode Change (DME Perspective)](images/fig-104.png)

**Figure 104 — Power Mode Change (DME Perspective)**

The power mode change in the DME level may be split into the following three distinctive phases:
- Issue a request to the local PA Layer
- Update the local L2 timer values
- Wait until the request (to the local PA Layer) has been completed
Note: The first phase is skipped when the request is made by the peer DME. The second phase is missing if the power mode change request fails. The local PA Layer provides a method to transmit data between two peer DME entities. The local data is sent to the peer DME and the peer DME’s response is reported back. The payload is twenty-four bytes of data (see Table 8) to fit all L2 timer values for all TCs.
