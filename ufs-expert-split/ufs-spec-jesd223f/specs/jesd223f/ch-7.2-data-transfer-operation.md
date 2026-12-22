---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "7.2"
title: "7.2 Data Transfer Operation"
parent_sections: ["7 Theory of Operation"]
pdf_pages: "99-99"
printed_pages: "89-89"
has_tables: false
figures: []
---

# 7.2 Data Transfer Operation

After the host controller reset and configuration is completed, software can utilize the UTP Transfer Request List (UTRL) to pass UTP commands to the UFS device connected to the link. The UTRL is a list buffer located in system memory that is used to pass commands from software to the device. Software is responsible for choosing a UTRL size based on the value of CAP.NUTRS. In general, the software should choose the 32 entries option unless the system capabilities dictate a smaller memory footprint.
