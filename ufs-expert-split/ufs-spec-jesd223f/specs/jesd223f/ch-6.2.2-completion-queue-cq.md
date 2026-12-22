---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "6.2.2"
title: "6.2.2 Completion Queue (CQ)"
parent_sections: ["6 Data Structures", "6.2   Multi Queue (MCQ) Mode – Submission Queue (SQ) & Completion Queue (CQ)"]
pdf_pages: "87-89"
printed_pages: "77-79"
has_tables: true
figures: ["14"]
---

# 6.2.2 Completion Queue (CQ)

This table defines Completion Queue within a MCQ definition. The data structure supports a 32-bit or 64- bit memory buffer address space.

| DW0 | UTP Command Descriptor Base Address |  |  |  |  | R R | Submission Queue ID |
|---|---|---|---|---|---|---|---|
| DW1 | UTP Command Descriptor Base Address Upper 32 bits |  |  |  |  |  |  |
| DW2 | Response UPIU Offset |  |  | Response UPIU Length |  |  |  |
| DW3 | PRDT Offset |  |  | PRDT Length |  |  |  |
| DW4 | Reserved |  |  | Extended Error Code | Overall Status |  |  |
| DW5 | Reserved | EXT_IID | IID | LUN | Task Tag |  |  |
| DW6 | Reserved |  |  |  |  |  |  |
| DW7 | Reserved |  |  |  |  |  |  |


![Figure 14 — Completion Queue Entry](images/fig-14.png)

**Figure 14 — Completion Queue Entry**


##### 6.2.2.1 Completion Queue Entry

The following tables provide the description of the data structure.

| DW0 | Bit | Description |
|---|---|---|
|  | 31:07 | UTP Command Descriptor Base Address (UCDLBA): Copied from SQ Entry. |
|  | 06:05 | Reserved |
|  | 04:00 | Submission Queue ID (SQID): ID of the SQ from where the TR request (UTRD) was fetched |


| DW1 | Bit | Description |
|---|---|---|
|  | 31:00 | UTP Command Descriptor Upper Address 32-bits (UCDUBA): Copied from SQ Entry |


| DW2 | Bit | Description |
|---|---|---|
|  | 31:16 | Response UPIU Offset (RUO): Copied from SQ Entry |
|  | 15:00 | Response UPIU Length (RUL): Copied from SQ Entry |


| DW3 | Bit | Description |
|---|---|---|
|  | 31:16 | PRDT Offset (PO): Copied from SQ Entry |
|  | 15:00 | PRDT Length (PL): Copied from SQ Entry |


| DW4 | Bit | Description |
|---|---|---|
|  | 31:16 | Reserved |
|  | 15:08 | Extended Error Code (EEC): For each OCS error value, EEC holds finer granularity error code.<br>00h : No extra information<br>01h : Duplicate Task Others : Reserved |
|  | 07:00 | Overall Status (OCS): In MCQ, controller provides OCS in this field in CQ Entry, and not in UTRD.OCS field. The definition remains same as that of Legacy Single Doorbell mode. |


| DW5 | Bit | Description |
|---|---|---|
|  | 31:24 | Reserved |
|  | 23:20 | EXT_IID: Copied from SQ Entry |
|  | 19:16 | IID: Copied from SQ Entry |
|  | 15:08 | LUN: Copied from SQ Entry |
|  | 07:00 | Task Tag: Copied from SQ Entry |


| DW6-7 | Bit | Description |
|---|---|---|
|  | 31:00 | Reserved |

