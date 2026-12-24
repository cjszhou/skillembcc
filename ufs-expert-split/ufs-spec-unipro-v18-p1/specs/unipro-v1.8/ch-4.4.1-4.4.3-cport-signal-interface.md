---
spec: UniPro
spec_version: "v1.8"
section: "4.4.1-4.4.3"
title: "4.4.1 CPort Signal Interface ... 4.4.3 T-MPI Interface for Testing (M-PHY Oriented)"
parent_sections: ["4 Architecture Overview (informative)", "4.4 Signal Interfaces"]
pdf_pages: "38-38"
printed_pages: "16-16"
has_tables: false
figures: []
---

# 4.4.1 CPort Signal Interface

Annex D provides a description of an informative signal-level interface called the CPort Signal Interface. The interface provides one concrete approach to implementing the more abstract, normative T_SAP interface. The annex illustrates how the data sent and received by multiple CPorts can be multiplexed and how buffer overflow is prevented via a handshake. Applications defined on top of UniPro cannot generally assume that the informative CPort Signal Interface is available in actual UniPro implementations. Application-level specifications should instead reference the normative T_SAP interface.

#### 4.4.2 Interface to the Physical Layer

As explained in the previous section, [MIPI02] provides signal level-interfaces in annexes defining external interfaces of the Physical Layer technology. An actual implementation is not mandated to provide these interfaces. This leeway allows a combined implementation of a UniPro stack and a Physical Layer to regard the PHY interface as an internal interface that can be optimized without being constrained by the interface described in an annex.

#### 4.4.3 T-MPI Interface for Testing (M-PHY Oriented)

Starting from UniPro version 1.8, the FPGA SERDES M-PHY emulation technology is no longer supported by the Specification.
