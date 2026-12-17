---
spec: M-PHY
spec_version: "v5.0"
section: "7"
title: "7 The Protocol Interface"
parent_sections: []
pdf_pages: "139-140"
printed_pages: "119-120"
has_tables: false
figures: ["52"]
---

# 7 The Protocol Interface

This section defines the Protocol Interface of M-PORTs. This interface connects an M-PORT with the Protocol Layer that utilize M-PHY for the Physical Layer. Protocols applying M-PHY technology include UniProSM and DigRFSM v4. The M-PORT Protocol Interface is represented in Figure 52.

![Figure 52 — M-PORT Protocol Interface](images/fig-52.png)

**Figure 52 — M-PORT Protocol Interface**

The normative interface specification is based on service access points (SAPs) and service primitives. M-TX-DATA SAP (M-TX Data Service Access Point) and M-RX-DATA SAP (M-RX Data Service Access Point) provide access to the data services of an M-TX and an M-RX, respectively. M-TX-CTRL SAP (M-TX Control Service Access Point) and M-RX-CTRL SAP (M-RX Control Service Access Point) provide access to configuration and reset services of an M-TX and M-RX, respectively. All data transported across LANEs goes through, and is controlled by, the M-TX-DATA and M-RX-DATA SAPs, while the M-TX and M-RX local RESET, LINE-RESET, mode and parameter settings (configuration) are controlled through the M-TX-CTRL and M-RX-CTRL SAPs. An M-PORT may consist of one or more M-TXs and one or more M-RXs. All individual M-TXs and M-RXs in an M-PORT are independent from the Protocol Interface perspective and each MODULE has its own DATA and CTRL SAP. Constraints on supported MODULE functionality of multi-LANE SUB-LINKS are specified in Section 4.9. LINK composition and usage of LANEs shall be defined by protocols that utilize M-PHY technology for the Physical Layer.
