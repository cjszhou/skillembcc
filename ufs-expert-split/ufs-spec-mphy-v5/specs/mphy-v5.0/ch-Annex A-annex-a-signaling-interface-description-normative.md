---
spec: M-PHY
spec_version: "v5.0"
section: "Annex A"
title: "Annex A Signaling Interface Description (normative)"
parent_sections: []
pdf_pages: "189-189"
printed_pages: "169-169"
has_tables: true
figures: []
---

# Annex A Signaling Interface Description (normative)

The signaling interface described in this annex, the Reference M-PHY MODULE Interface (RMMI), is optional. However, if a MODULE includes the RMMI it shall implement it as described in this annex. The RMMI signaling interface for a MODULE (M-TX or M-RX) consists of two independent interfaces for control service primitives (M-TX-CTRL SAP and M-RX-CTRL SAP) and for data transfer service primitives (M-TX-DATA SAP and M-RX-DATA SAP). An M-PORT with multiple M-TXs or M-RXs uses a set of signals defined for M-TX or M-RX for each MODULE. To keep the same structure used for SAP definitions, the signaling interface of a MODULE is divided into DATA and CTRL signaling interfaces. A shadow memory bank inside the MODULE implements the INLINE-CR registry as defined in Section 4.8.1, and a separate effective configuration bank implements the INLINE-SET and OFFLINE-SET registries. Both the shadow memory and the effective configuration banks are written sequentially. However, the entire contents of the shadow memory bank can be uploaded to the effective configuration bank in a single, Protocol Layer-requested operation. Due to the high data rates supported in M-PHY implementations, the width of the data buses conveying data to and from the Physical Layer can be increased, and different parallelization options are provided. Finally, testability extensions to the CTRL signal interface are also included in this specification. However, the definition of the internal M-RX and M-TX structures controlled by these extensions is out of scope for this document. Section A.2 and Section A.3 define the signals used in the signaling interface of an M-TX, and M-RX, respectively. While the CTRL signaling interfaces for M-TXs and M-RXs cannot be identical, this annex provides a common signal definition for M-TX-CTRL SAP and M-RX-CTRL SAP to the furthest extent possible. M-TX-DATA SAP and M-RX-DATA SAP signaling interfaces are, by their nature, substantially different. A.1

### A.1 One Hot Coding of Control Symbols

Table 48 defines the One-Hot coding of control symbols.


**Table 48 — One-Hot Coding of Control Symbols**
| One-Hot Code | Type of Control Symbol at TX | Type of Control Symbol at RX |
|---|---|---|
| 0000 0000 | Reserved | Reserved |
| 0000 0001 | MARKER0 | MARKER0 |
| 0000 0010 | MARKER1 | MARKER1 |
| 0000 0100 | MARKER2 | MARKER2 |
| 0000 1000 | MARKER3 | MARKER3 |
| 0001 0000 | MARKER4 | MARKER4 |
| 0010 0000 | MARKER5 | MARKER5 |
| 0100 0000 | MARKER6 | MARKER6 |
| 1000 0000 | FILLER | FILLER |

