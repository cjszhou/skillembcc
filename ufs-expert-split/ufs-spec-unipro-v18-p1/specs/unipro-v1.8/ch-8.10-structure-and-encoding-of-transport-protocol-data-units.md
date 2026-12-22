---
spec: UniPro
spec_version: "v1.8"
section: "8.10"
title: "8.10 Structure and Encoding of Transport Protocol Data Units"
parent_sections: ["8 Transport Layer (L4)"]
pdf_pages: "253-253"
printed_pages: "231-231"
has_tables: false
figures: []
---

# 8.10 Structure and Encoding of Transport Protocol Data Units

This section defines the Transport Layer Protocol Data Units (usually referred to as Segments) and shows the header fields and their meaning. A Segment (T_PDU) shall contain an integral number of bytes greater than zero and shall be limited to T_MaxSegmentSize. This guarantees that any Segment shall always fit in exactly one Packet (N_PDU).
