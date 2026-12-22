---
spec: UniPro
spec_version: "v1.8"
section: "7.8"
title: "7.8 Structure and Encoding of Network Protocol Data Units"
parent_sections: ["7 Network Layer (L3)"]
pdf_pages: "226-226"
printed_pages: "204-204"
has_tables: false
figures: []
---

# 7.8 Structure and Encoding of Network Protocol Data Units

This section defines the Network Layer Protocol Data Units (usually referred to as Packets) and shows the header fields and their meaning. A Packet (N_PDU) shall contain an integral number of bytes greater than zero and shall be limited to N_MaxPacketSize. This restriction forces the Packet to always fit entirely into a DL Frame.
