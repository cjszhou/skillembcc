---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "4"
title: "4  Architectural Overview"
parent_sections: []
pdf_pages: "15-15"
printed_pages: "5-5"
has_tables: false
figures: ["1"]
---

# 4  Architectural Overview

UFS is a simple, high performance, serial interface. It is primarily for use in mobile systems, between host processing and NVM mass storage devices.

![Figure 1 — UFS Architecture Overview](images/fig-1.png)

**Figure 1 — UFS Architecture Overview**

This standard defines the register-level host controller interface for [UFS], Universal Flash Storage (UFS). The UFS Host Controller is responsible for managing the interface between host SW and UFS device and the data transfer. This includes interface management, power management, and control. Also included in this standard is the data transfer & programming model.
