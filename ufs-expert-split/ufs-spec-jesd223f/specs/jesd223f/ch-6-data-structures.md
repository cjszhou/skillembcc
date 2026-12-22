---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "6"
title: "6 Data Structures"
parent_sections: []
pdf_pages: "79-79"
printed_pages: "69-69"
has_tables: false
figures: []
---

# 6 Data Structures

Most communications between host software and the UFS subsystems are via system memory descriptors. These descriptors describe commands to be executed, and data transfer operations that are part of those commands. This clause defines these descriptors. The data structure definitions in this clause support a 32- bit or 64-bit memory buffer address space.  They are all in little endian format except as noted.
