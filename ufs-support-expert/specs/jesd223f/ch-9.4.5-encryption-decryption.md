---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "9.4.5"
title: "9.4.5 Encryption / Decryption"
parent_sections: ["9 (Informative) Encryption Engine Details", "9.4 ESSIV-AES-CBC"]
pdf_pages: "119-120"
printed_pages: "109-110"
has_tables: false
figures: ["31"]
---

# 9.4.5 Encryption / Decryption

The data unit is encrypted using AES in CBC mode, with the computed IV. The AES key is the key derived from K. As the data unit is always a multiple of 16, there is no block padding. Decryption is the obvious inverse. The same algorithm is used to compute the IV, and then the encrypted data unit is decrypted with

![Figure 31 — ESSIV-AES-CBC Encryption](images/fig-31.png)

**Figure 31 — ESSIV-AES-CBC Encryption**

Annex A (Informative) Differences between Revisions This annex briefly describes most of the changes made to entries that appear in this standard, JESD223F, compared to its predecessor, JESD223E (August 2022). If the change to a concept involves any words added or deleted (excluding deletion of accidentally repeated words), it is included. Some punctuation changes are not included. A.1 Differences between JESD223F and JESD223E (August 2022)
- 
UFS normative reference updated to Version 4.1 (see clause 2)
- 
UniPro 2.0's publication date updated (see clause 2)
- 
JEDEC JEP106 revision and publication date updated (see clause 2)
- 
Completion Queue Entry updated with I_T_L_Q information (see 6.2.2)
- 
Crypto Capability index range reduced to 127 total entries (see 5.8.1)
- 
Interrupt language refined for MCQ mode
- 
MCQ mode register numbers made consistent
- 
Clarification of minimum Submission and Completion Queue sizes (see 5.9.5.1)
- 
EHS length restriction reference to UFS standard's allowed length (see 5.2.1)
- 
Minor editorial clarifications were added, typographic errors were corrected, and minor formatting changes were made to comply with Style Manual for Standards and Other Publications of JEDEC, JM7A, in addition to what is summarized above.
A.2 Differences between JESD223E and JESD223D (January 2022)
- 
Upgraded MIPI Unipro standard [MIPI-UNIPRO] from version 1.8 to 2.0.
- 
Upgraded MIPI M-PHY standard [MIPI-M-PHY] from version 4.0 to 5.0.
- 
Added support of HS-G5 speed
- 
Added Multiple Circular Queue(MCQ) mode and its behavior definition
- 
Added MCQ registers (including MCQ configuration registers, SQ & CQ registers, MCQ operation & Runtime registers )
- 
Added data structures(including CQ entry) for MCQ mode
- 
Added NUTRS register definition for MCQ mode
- 
Revised OODDS register definition for hint information in OOO
- 
Added wHostHintCacheSize register for hint information in OOO
- 
Added AH8ITV register definition for MCQ mode
- 
Added EXT_IID to extend IID
- 
Added ResetMode for UICCMDARG1 to indicate link startup mode
- 
Revised the allowed value for Crypto Capabilities (CC) from 255 to 127
- 
Added Data structure for Physical Region Description Table (2DW Format)
- 
Revised UTP Transfer Request Descriptor format by adding LDBC and CDS field in DW2.
- 
Revised the description for Total EHS Length to allow non-zero value for COMMAND and RESPONSE UPIU in UTP Engine actions.
