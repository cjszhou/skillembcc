---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "6.2"
title: "6.2   Multi Queue (MCQ) Mode – Submission Queue (SQ) & Completion Queue (CQ)"
parent_sections: ["6 Data Structures"]
pdf_pages: "87-87"
printed_pages: "77-77"
has_tables: false
figures: []
---

# 6.2   Multi Queue (MCQ) Mode – Submission Queue (SQ) & Completion Queue (CQ)

In Multi Queue (MCQ) mode, UTRL is not used. Instead, the Submission Queue & Completion Queue are constructed in system memory by Host Driver SW, with Head and Tail doorbell pointers stored in the Host HW controller. Submission Queue [y]’s base address is referenced by a 64-bit pointer found in its corresponding SQLBAy/SQUBAy registers. Completion Queue [y]’s base address is referenced by a 64- bit pointer found in its corresponding CQLBAy/CQUBAy registers.
