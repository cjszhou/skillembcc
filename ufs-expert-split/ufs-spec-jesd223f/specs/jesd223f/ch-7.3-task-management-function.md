---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "7.3"
title: "7.3 Task Management Function"
parent_sections: ["7 Theory of Operation"]
pdf_pages: "105-105"
printed_pages: "95-95"
has_tables: false
figures: []
---

# 7.3 Task Management Function

UTMRL is used to send a UTP Task Management Function to the attached device. Host controller shall place higher priority on request for task management function over a UTP Transfer Request. When a task management request is submitted, host controller is required to suspend any active UTP transfer requests and switch to dispatch the task management to the attached device. The granularity of the context switching should happen at the transfer of the boundary of UPIU.
