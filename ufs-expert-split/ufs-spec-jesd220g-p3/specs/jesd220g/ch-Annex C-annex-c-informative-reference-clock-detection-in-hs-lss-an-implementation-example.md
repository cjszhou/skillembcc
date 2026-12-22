---
spec: JESD220G
spec_version: "UFS 4.1"
section: "Annex C"
title: "Annex C (Informative) Reference Clock Detection in HS-LSS : An Implementation Example"
parent_sections: []
pdf_pages: "524-524"
printed_pages: "504-504"
has_tables: false
figures: []
---

# Annex C (Informative) Reference Clock Detection in HS-LSS : An Implementation Example

Annex C (Informative) Reference Clock Detection in HS-LSS : An Implementation Example
C.1

### C.1 Overview

This standard defines HS-LSS for faster initialization. In HS-LSS, the reference clock should be identified by device automatically. This application note outlines a method for the UFS device to easily identify the current reference clock frequency given by the host at M-PHY layer initialization stage. C.2

### C.2 Method Outline

1. The device has two counters, called SYS_CNT and REF_CNT, and reset those counters at the same time. 2. The SYS_CNT counter is clocked by the UFS device internal system clock SYS_CLK. 3. The REF_CNT counter is clocked by Reference Clock REF_CLK provided by the host. 4. Since the UFS device knows its internal system clock frequency, the UFS device can identify the reference clock frequency given by the host, based on the ratio of the counter value of SYS_CNT and REF_CNT.
Figure C.1 — REF CLK Frequency Detection in HS-LSS
