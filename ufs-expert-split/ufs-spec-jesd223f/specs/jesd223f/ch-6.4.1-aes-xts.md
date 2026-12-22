---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "6.4.1"
title: "6.4.1 AES-XTS"
parent_sections: ["6 Data Structures", "6.4 Key Organization for Cryptographic Algorithms"]
pdf_pages: "91-93"
printed_pages: "81-83"
has_tables: true
figures: ["16", "17", "18"]
---

# 6.4.1 AES-XTS

The AES-XTS algorithm uses two keys, and allows three possible key sizes: 128 bits, 192 bits and 256 bits, corresponding to the key sizes defined for the AES block cipher. 512 bits of key material shall be supplied

|  | 31 24 | 23 16 | 15 KEY1 (128b) Unused (128b) | 8 7 0 |
|---|---|---|---|---|
| DW0 |  |  |  |  |
| DW1 |  |  |  |  |
| DW2 |  |  |  |  |
| DW3 |  |  |  |  |
| DW4 |  |  |  |  |
| DW5 |  |  |  |  |
| DW6 |  |  |  |  |
| DW7 |  |  |  |  |
| DW8 |  |  | KEY2 (128b) |  |
| DW9 |  |  |  |  |
| DW10 |  |  |  |  |
| DW11 |  |  |  |  |
| DW12 |  |  | Unused (128b) |  |
| DW13 |  |  |  |  |
| DW14 |  |  |  |  |
| DW15 |  |  |  |  |


![Figure 16 — AES128-XTS Key Layout](images/fig-16.png)

**Figure 16 — AES128-XTS Key Layout**


|  | 31 24 | 23 16 | 15 8 | 7 0 |
|---|---|---|---|---|
| DW0 |  |  | KEY1 (192b) |  |
| DW1 |  |  |  |  |
| DW2 |  |  |  |  |
| DW3 |  |  |  |  |
| DW4 |  |  |  |  |
| DW5 |  |  |  |  |
| DW6 |  |  | Unused (64b) |  |
| DW7 |  |  |  |  |
| DW8 |  |  | KEY2 (192b) |  |
| DW9 |  |  |  |  |
| DW10 |  |  |  |  |
| DW11 |  |  |  |  |
| DW12 |  |  |  |  |
| DW13 |  |  |  |  |
| DW14 |  |  | Unused (64b) |  |
| DW15 |  |  |  |  |


![Figure 17 — AES192-XTS Key Layout](images/fig-17.png)

**Figure 17 — AES192-XTS Key Layout**


|  | 31 24 | 23 16 | 15 8 7 | 0 |
|---|---|---|---|---|
| DW0 |  |  | KEY1 (256b) |  |
| DW1 |  |  |  |  |
| DW2 |  |  |  |  |
| DW3 |  |  |  |  |
| DW4 |  |  |  |  |
| DW5 |  |  |  |  |
| DW6 |  |  |  |  |
| DW7 |  |  |  |  |
| DW8 |  |  | KEY2 (256b) |  |
| DW9 |  |  |  |  |
| DW10 |  |  |  |  |
| DW11 |  |  |  |  |
| DW12 |  |  |  |  |
| DW13 |  |  |  |  |
| DW14 |  |  |  |  |
| DW15 |  |  |  |  |


![Figure 18 — AES256-XTS Key Layout](images/fig-18.png)

**Figure 18 — AES256-XTS Key Layout**

