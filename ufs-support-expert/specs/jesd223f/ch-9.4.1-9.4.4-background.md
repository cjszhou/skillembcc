---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "9.4.1-9.4.4"
title: "9.4.1 Background ... 9.4.4 Initialization Vector (IV)"
parent_sections: ["9 (Informative) Encryption Engine Details", "9.4 ESSIV-AES-CBC"]
pdf_pages: "119-119"
printed_pages: "109-109"
has_tables: false
figures: []
---

# 9.4.1 Background

ESSIV-AES-CBC refers to the following encryption algorithms:
- 
128-bit AES-CBC
- 
256-bit AES-CBC

#### 9.4.2 Data Unit Size

Supported data unit sizes are 512, 1024, 2048, and 4096 bytes.

#### 9.4.3 Sector Number (SN)

In ESSIV-AES-CBC, a 64-bit Sector Number (SN) is generated from the LBA field, extracted from the Command Descriptor Block (CDB) clause of the COMMAND UPIU, as follows:
- 
READ6/WRITE6 (16b LBA): the LBA is written into bits 15:00; bits 63:16 are filled with zeros
- 
READ10/WRITE10 (32b LBA): the LBA is written into bits 31:00; bits 63:32 are filled with zeros
- 
READ16/WRITE16 (64b LBA): the LBA is written into bits 63:00

#### 9.4.4 Initialization Vector (IV)

The IV is computed for every sector. The IV is 16 bytes (128 bits) long. It is constructed by creating a 128- bit value, writing the SN into bits 63:00, and setting bits 127:64 to zeros. The constructed 128-bit value is then encrypted using AES with the key derived from K on which SHA-256 hash is computed. The result of this encryption is the IV for the sector, as follows: (ᵄᵄ) = ᵃᵃᵄ(ᵄᵄ) ᵆℎᵅᵅᵅ ᵆ = ᵄᵃᵃ256(ᵅᵅᵆ)
