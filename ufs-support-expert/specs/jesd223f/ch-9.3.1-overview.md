---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "9.3.1"
title: "9.3.1 Overview"
parent_sections: ["9 (Informative) Encryption Engine Details", "9.3 AES-ECB"]
pdf_pages: "118-119"
printed_pages: "108-109"
has_tables: false
figures: ["30"]
---

# 9.3.1 Overview

In AES-ECB mode, the plaintext is divided into a number of 128-bit blocks. Each block is then encrypted or decrypted in the AES encryption/decryption module. In AES-ECB mode, the only inputs to the encryption/decryption module are the plaintext data and the key, as shown in Figure 30. The data unit number is not used.
Plain Text Text

![Figure 30 — AES-ECB Encryption](images/fig-30.png)

**Figure 30 — AES-ECB Encryption**

