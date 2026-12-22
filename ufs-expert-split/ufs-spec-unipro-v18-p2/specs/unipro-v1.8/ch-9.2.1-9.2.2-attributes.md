---
spec: UniPro
spec_version: "v1.8"
section: "9.2.1-9.2.2"
title: "9.2.1 Attributes ... 9.2.2 Attribute Routing"
parent_sections: ["9 Device Management Entity (DME)", "9.2 DME Configuration"]
pdf_pages: "286-287"
printed_pages: "264-265"
has_tables: true
figures: ["98"]
---

# 9.2.1 Attributes

The DME Configuration uses Attributes to access configurable parameters in various UniPro protocol layers. Figure 98 provides the format of the Attribute address. The Attribute address is a 16-bit MIBAttributeID that has three sub-fields: an implementation-specific bit (denoted as "I"), a 3-bit layer identifier (denoted "LayerID", see Table 95) and a 12-bit layer-specific Offset (per layer). When Bit 15 of the MIBAttributeID, the implementation-specific bit, is set to '0', the layer-specific Offset is defined in the relevant section of the appropriate specification, either this document or [MIPI02]. When bit 15 is set to ‘1’, the layer-specific Attribute ID is implementation-specific.

![Figure 98 — Attribute Address Format](images/fig-98.png)

**Figure 98 — Attribute Address Format**


#### 9.2.2 Attribute Routing

The DME Configuration entity shall route requests based on the Attribute ID to UniPro stack layers as shown in Table 95. If the destination layer does not have an Attribute corresponding to Attribute ID, it shall respond with the INVALID_MIB_ATTRIBUTE error code (ConfigResultCode, see Table 98).


**Table 95 — DME Attributes Routing Rules**
| Destination Layer | LayerID (Bits 14:12) | DME Action |
|---|---|---|
| PHY (L1) | 000 | Route to PHY via PA (L1.5) |
| PA (L1.5) | 001 | Route to PA (L1.5) |
| DL (L2) | 010 | Route to DL (L2) |
| N (L3) | 011 | Route to N (L3) |
| T (L4) | 100 | Route to T (L4) |
| DME | 101 | Access local DME Attributes |
| – | 110 and 111 | DME shall respond with INVALID_MIB_ATTRIBUTE |

