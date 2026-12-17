---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "6.4.4"
title: "6.4.4 ESSIV-AES-CBC"
parent_sections: ["6 Data Structures", "6.4 Key Organization for Cryptographic Algorithms"]
pdf_pages: "95-95"
printed_pages: "85-85"
has_tables: false
figures: []
---

# 6.4.4 ESSIV-AES-CBC

ESSIV-AES-CBC key infrastructure provides a 512-bit key K. For 128-bit AES-CBC, bits 0 through 127 of key K are used as the AES key (same as shown in Figure 19). For 256-bit AES-CBC, bits 0 through 255 of K are used as the AES key (same as shown in Figure 20). The unused bits are ignored.
