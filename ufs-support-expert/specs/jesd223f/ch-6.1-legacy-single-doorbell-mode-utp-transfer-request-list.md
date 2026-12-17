---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "6.1"
title: "6.1 Legacy Single Doorbell Mode - UTP Transfer Request List"
parent_sections: ["6 Data Structures"]
pdf_pages: "79-79"
printed_pages: "69-69"
has_tables: false
figures: []
---

# 6.1 Legacy Single Doorbell Mode - UTP Transfer Request List

The interface consists of UFS Transfer Request Descriptors that are managed in a list. The list is an array that consists of up to 32 UFS Transfer Request Descriptors ( UTRD). The base of the List structure is pointed by a 64-bit pointer specified in the UTRLBA/ UTRLBAU registers. Except UTP Task Management, all UTP command types (SCSI/UFS commands and Device Management) utilize the same UTRD structure.
