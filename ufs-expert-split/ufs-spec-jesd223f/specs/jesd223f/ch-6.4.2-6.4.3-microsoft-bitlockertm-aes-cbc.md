---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "6.4.2-6.4.3"
title: "6.4.2 Microsoft BitlockerTM AES-CBC ... 6.4.3 AES-ECB"
parent_sections: ["6 Data Structures", "6.4 Key Organization for Cryptographic Algorithms"]
pdf_pages: "93-95"
printed_pages: "83-85"
has_tables: true
figures: ["19", "20", "21", "22"]
---

# 6.4.2 Microsoft BitlockerTM AES-CBC

Microsoft BitLockerTM key infrastructure provides a 512-bit key K. For 128-bit AES-CBC, bits 0 through

|  | 31 24 | 23 16 | 15 | 8 7 0 |
|---|---|---|---|---|
| DW0 |  |  | AES Key (128b) |  |
| DW1 |  |  |  |  |
| DW2 |  |  |  |  |
| DW3 |  |  |  |  |
| DW4 |  |  | Unused (384b) |  |
| DW5 |  |  |  |  |
| DW6 |  |  |  |  |
| DW7 |  |  |  |  |
| DW8 |  |  |  |  |
| DW9 |  |  |  |  |
| DW10 |  |  |  |  |
| DW11 |  |  |  |  |
| DW12 |  |  |  |  |
| DW13 |  |  |  |  |
| DW14 |  |  |  |  |
| DW15 |  |  |  |  |


![Figure 19 — AES128-CBC Key Layout](images/fig-19.png)

**Figure 19 — AES128-CBC Key Layout**


|  | 31 24 | 23 16 | 15 AES Key (256b) | 8 7 0 |
|---|---|---|---|---|
| DW0 |  |  |  |  |
| DW1 |  |  |  |  |
| DW2 |  |  |  |  |
| DW3 |  |  |  |  |
| DW4 |  |  |  |  |
| DW5 |  |  |  |  |
| DW6 |  |  |  |  |
| DW7 |  |  |  |  |
| DW8 |  |  | Unused (256b) |  |
| DW9 |  |  |  |  |
| DW10 |  |  |  |  |
| DW11 |  |  |  |  |
| DW12 |  |  |  |  |
| DW13 |  |  |  |  |
| DW14 |  |  |  |  |
| DW15 |  |  |  |  |


![Figure 20 — AES256-CBC Key Layout](images/fig-20.png)

**Figure 20 — AES256-CBC Key Layout**


#### 6.4.3 AES-ECB

The AES-ECB algorithm allows two possible key sizes: 128 bits, and 256 bits, corresponding to the key

|  | 31 24 | 23 16 | 15 | 8 7 0 |
|---|---|---|---|---|
| DW0 |  |  | AES Key (128b) |  |
| DW1 |  |  |  |  |
| DW2 |  |  |  |  |
| DW3 |  |  |  |  |
| DW4 |  |  | Unused (384b) |  |
| DW5 |  |  |  |  |
| DW6 |  |  |  |  |
| DW7 |  |  |  |  |
| DW8 |  |  |  |  |
| DW9 |  |  |  |  |
| DW10 |  |  |  |  |
| DW11 |  |  |  |  |
| DW12 |  |  |  |  |
| DW13 |  |  |  |  |
| DW14 |  |  |  |  |
| DW15 |  |  |  |  |


![Figure 21 — AES128-ECB Key Layout](images/fig-21.png)

**Figure 21 — AES128-ECB Key Layout**


|  | 31 24 | 23 16 | 15 | 8 7 0 |
|---|---|---|---|---|
| DW0 |  |  | AES Key (256b) |  |
| DW1 |  |  |  |  |
| DW2 |  |  |  |  |
| DW3 |  |  |  |  |
| DW4 |  |  |  |  |
| DW5 |  |  |  |  |
| DW6 |  |  |  |  |
| DW7 |  |  |  |  |
| DW8 |  |  | Unused (256b) |  |
| DW9 |  |  |  |  |
| DW10 |  |  |  |  |
| DW11 |  |  |  |  |
| DW12 |  |  |  |  |
| DW13 |  |  |  |  |
| DW14 |  |  |  |  |
| DW15 |  |  |  |  |


![Figure 22 — AES256-ECB Key Layout](images/fig-22.png)

**Figure 22 — AES256-ECB Key Layout**

