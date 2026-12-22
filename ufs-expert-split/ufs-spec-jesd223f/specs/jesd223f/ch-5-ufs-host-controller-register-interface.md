---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5"
title: "5 UFS Host Controller Register Interface"
parent_sections: []
pdf_pages: "28-28"
printed_pages: "18-18"
has_tables: false
figures: []
---

# 5 UFS Host Controller Register Interface

The host controller registers are memory mapped and exist in MMIO space.  Registers access shall have a maximum size of 64-bits; 64-bit access shall not cross an 8-byte alignment boundary. UFSHCI registers are used to control the operation of the Host Controller and also to read the status and interrupt information from the Host controller.
