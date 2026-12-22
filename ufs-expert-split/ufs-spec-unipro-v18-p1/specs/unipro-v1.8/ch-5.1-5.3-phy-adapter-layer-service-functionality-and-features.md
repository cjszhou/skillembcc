---
spec: UniPro
spec_version: "v1.8"
section: "5.1-5.3"
title: "5.1 PHY Adapter Layer Service Functionality and Features ... 5.3 PA_SAP"
parent_sections: ["5 PHY Adapter Layer (L1.5)"]
pdf_pages: "55-56"
printed_pages: "33-34"
has_tables: false
figures: []
---

# 5.1 PHY Adapter Layer Service Functionality and Features

The PA Layer service defined in this Specification provides:
- Transmission and reception of Data Link Layer control symbols and data symbols via underlying
PHY
- Lane distribution and merging in multi-Lane ports
- Provision of UniPro power management operating modes
- (Re-)Initialization of the PHY TX path
- Access to all PHY Attributes of all available Lanes
- Mandatory implementation of skip symbol insertion at PA-TX
- Optional exploitation in a PA-RX of skip symbol insertion at the peer PA-TX
These services are offered independently from the PHY technology. Just a basic set of features is required from the PHY, as described in Section 5.2.

### 5.2 Features Assumed from the PHY Layer

A PA Layer is associated with each PHY entity via its PHY_SAP. The PHY_SAP is defined by the relevant MIPI PHY Specification. The PA Layer requires the following features provided by the PHY:
- Transmission and reception of encoded PHY symbols, including access to PHY escape symbols
- Transmission of PHY IDLE symbol sequences when no data is supplied.
- Indication that PHY IDLE symbol sequences were received.
- A method to re-initialize the forward Link to overcome error situations.
- Provision of different Power Modes and a method to signal them from transmitter to receiver.
When a PHY provides these basic features, the PHY Adapter will be able to implement the required PA Layer services for the Data Link Layer.

### 5.3 PA_SAP

The PA_SAP offers three groups of Service Primitives: Data Transfer primitives, Control primitives and Status primitives. The Data Transfer primitives enable data transmission and reception, while the Control primitives are needed for (re-)initialization of the Link. Status primitives are used to indicate PA Layer status information, such as identified errors, to the Data Link Layer. The primitives on this SAP are used by the Data Link (DL) Layer.
