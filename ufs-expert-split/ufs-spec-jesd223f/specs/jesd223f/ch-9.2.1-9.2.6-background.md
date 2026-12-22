---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "9.2.1-9.2.6"
title: "9.2.1 Background ... 9.2.6 Encryption / Decryption"
parent_sections: ["9 (Informative) Encryption Engine Details", "9.2 Microsoft BitlockerTM AES-CBC"]
pdf_pages: "116-118"
printed_pages: "106-108"
has_tables: false
figures: ["28", "29"]
---

# 9.2.1 Background

Microsoft BitlockerTM AES-CBC refers to the following encryption algorithms, all developed by Microsoft Corporation:
- 
128-bit AES-CBC
- 
256-bit AES-CBC
- 
128-bit AES-CBC + Elephant diffuser
- 
256-bit AES-CBC + Elephant diffuser Elephant Diffuser algorithms were used in previous versions of Windows OS and may be supported for backward compatibility and decryption of existing volumes. It is recommended that new encryption of an unencrypted volume use the AES-CBC algorithms without Elephant Diffusers. Complete information about the two AES-CBC algorithms is provided in the paper “AES-CBC + Elephant diffuser; A Disk Encryption Algorithm for Windows Vista by Niels Ferguson, August 2006 ” available on http://download.microsoft.com. Information about AES-CBC without Elephant Diffusers is provided in the subsequent sub-clauses.

#### 9.2.2 Overview

The Microsoft BitlockerTM AES-CBC algorithm takes the following inputs:
- 
Key K. This key is always 512 bits long.
- 
Sector size S. Supported sectors sizes are 512, 1024, 2048, and 4096 bytes.1
- 
Sector offset O.
- 
Sector data, containing S bytes. Figure 28 illustrates the encryption process using Microsoft BitlockerTM AES-CBC.

![Figure 28 — Microsoft BitlockerTM AES-CBC Encryption](images/fig-28.png)

**Figure 28 — Microsoft BitlockerTM AES-CBC Encryption**


#### 9.2.3 Sector (Data Unit) Size S

The Microsoft BitlockerTM algorithm refers to data units as sectors, encrypting a sector (data unit) at a time. The sector sizes supported by Microsoft BitlockerTM specification are 512, 1024, 2048, and 4096 bytes. The Supported Data Unit Size Bitmask (SDUSB) field in the Crypto Capability specifies the data unit sizes permitted to be used when performing the encryption. The Data Unit Size (DUSIZE) field in the Crypto Configuration is used for selecting one of the permitted data unit sizes. For example, to select a data unit size of 4096 bytes, bit 3 of DUSIZE field is set, and DUSIZE = 08h.
1 Microsoft BitlockerTM terminology uses the term “sector” where other algorithms use “data unit”. These terms have identical meanings and are used interchangeably

#### 9.2.4 Sector Offset O

The sector offset O is the byte offset of the start of the sector within the volume that is being encrypted. For example, on a disk with 4096-byte sectors, the 3rd sector will have offset 12288. The offset O is a 64-bit number. For the first sector of a transaction, the offset O is initialized with the value of the DUN field of the UTRD. For subsequent sectors, the offset O is recalculated at the start of every sector.

#### 9.2.5 Sector Initialization Vector (IV)

A new IV is computed for every sector. The IV is 16 bytes (128 bits) long. It is constructed by creating a 128-bit value, writing the sector offset O into bits 63:00, and setting bits 127:64 to zeros, as illustrated in Figure 29. The constructed 128-bit value is then encrypted using AES with the key derived from K. The

![Figure 29 — IV Derivation from Sector Offset](images/fig-29.png)

**Figure 29 — IV Derivation from Sector Offset**


#### 9.2.6 Encryption / Decryption

The sector data is then encrypted using AES in CBC mode, with the computed IV. The AES key is the key derived from K. As the sector size is always a multiple of 16, there is no block padding. Decryption is the obvious inverse. The same algorithm is used to compute the IV, and then the encrypted sector data is decrypted with AES-CBC and the computed IV.
