---
spec: UniPro
spec_version: "v1.8"
section: "1.1-1.2"
title: "1.1 Scope ... 1.2 Purpose"
parent_sections: ["1 Introduction"]
pdf_pages: "23-25"
printed_pages: "1-3"
has_tables: false
figures: ["1"]
---

# 1.1 Scope

This document defines the protocol used to transfer data between Devices that implement the UniPro Specification. This includes definitions of data structures, such as Packets and Frames, used to convey information across the Network. In addition, flow control, error handling, power and state management, and connection services are also within the scope of this document. The PHY Adapter, Data Link, Network and Transport layer protocols, and the Device Management Entity (DME) are described in Section 5, Section 6, Section 7, Section 8, and Section 9, respectively. The electrical interface, physical layer timing and encoding, Application-specific protocols and command sets are out of scope for this document. Figure 1 shows the scope of this document as it relates to the OSI/RM. Throughout this document, layer

![Figure 1 — Scope of the UniPro Specification](images/fig-1.png)

**Figure 1 — Scope of the UniPro Specification**


### 1.2 Purpose

This Specification can be used by manufacturers to design products that adhere to MIPI Alliance Specifications for host processor and peripheral interfaces. Implementing the UniPro Specification reduces the time-to-market and design cost of mobile Devices by simplifying the interconnection of products from different manufacturers. In addition, implementing new features is simplified due to the extensible nature of the UniPro Specification.
