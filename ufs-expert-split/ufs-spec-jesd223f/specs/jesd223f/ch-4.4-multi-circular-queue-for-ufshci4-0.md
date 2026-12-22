---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "4.4"
title: "4.4 Multi-Circular Queue for UFSHCI4.0"
parent_sections: ["4  Architectural Overview"]
pdf_pages: "19-20"
printed_pages: "9-10"
has_tables: false
figures: ["4"]
---

# 4.4 Multi-Circular Queue for UFSHCI4.0

To improve performance, UFS4.0 HCI introduce the option to use Multi-Circular Queue. With the availability of this option, HCI can operate in legacy queue mode and be backward compatible with older UFS device. Or the HCI can enable MCQ for improve performance with UFS4.0 device or later. The Host Controller Capabilities register, bit 29, indicate if legacy queue is supported. And MCQueue Config Register, bit 0, will allow SW to select the appropriate Queue mode, legacy queue or MCQ. MCQ register set includes MCQ capabilities register, MCQ configuration register, and MCQ definition. Overview of the MCQ includes:
- 
Queues are core agnostic
- 
Submission & completion queue definition include the base address & doorbell registers
- 
Submission queue to include a Completion queue mapping. Mapping can be 1:1 or N:1

![Figure 4 — Host Controller Multi-Circular Queue Example](images/fig-4.png)

**Figure 4 — Host Controller Multi-Circular Queue Example**

(Head/Tail pointers of enabled queues are shown in bold box)
