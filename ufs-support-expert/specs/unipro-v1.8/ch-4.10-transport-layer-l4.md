---
spec: UniPro
spec_version: "v1.8"
section: "4.10"
title: "4.10 Transport Layer (L4)"
parent_sections: ["4 Architecture Overview (informative)"]
pdf_pages: "49-49"
printed_pages: "27-27"
has_tables: false
figures: []
---

# 4.10 Transport Layer (L4)

The Transport Layer is the highest UniPro protocol layer involved in the transportation of data. It thus provides the data service interface (T_SAP or “CPorts”) that is used by hardware or software using UniPro. Unlike lower protocol layers, the Transport Layer tends to concentrate on relatively abstract mechanisms. These mechanisms allow a single physical Packet stream between two Devices to support multiple, independent, logical Packet streams or “Connections”.
