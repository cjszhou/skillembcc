---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "6.1.2"
title: "6.1.2 UTP Command Descriptor"
parent_sections: ["6 Data Structures", "6.1 Legacy Single Doorbell Mode - UTP Transfer Request List"]
pdf_pages: "84-87"
printed_pages: "74-77"
has_tables: true
figures: ["11", "12", "13"]
---

# 6.1.2 UTP Command Descriptor

UTRD contains a pointer for a data structure called UTP Command Descriptor (UCD). The data structure consists of the UPIU for the command, the offset and length of the Sense data buffer associated with the command, the offset and length for PRDT (scatter-gather list that is a part of the command).  The format of the UTRD is defined as in 6.2.1.

![Figure 11 — UTP Command Descriptor (UCD)](images/fig-11.png)

**Figure 11 — UTP Command Descriptor (UCD)**

NOTE Both Command UPIU (Transfer Request) and Response UPIU (Transfer Response) are in big endian format and PRDT is in little endian format. The Transfer Request region in the UCD provides the description of the requested command: NOP Out, Command, or Query Request. The Transfer Response region in the UCD will store the content of the incoming UPIU that completes the Transfer Request: NOP In, Response, or Query Response. PRD Table supports scatter/gather operations for the command. PRDT is required only for a subset of SCSI commands that requires data transfer operation.  UFSHCI supports three command types: SCSI, Native UFS Commands, and Device Management Functions.  Refer to [UFS] for the definition of UTP Command UPIU and UTP Response UPIU. To provide description of data buffers that are associated with a UTP Transfer Request, this standard provides a data structure called Physical Region Description Table. For the UTP Transfer Request that does not require data transfer operation, this table is empty. There are 2 different formats for PRDT Entry, refer to 2DWPRDTEN in config register for details.
- 
- 

![Figure 12 — Data Structure for Physical Region Description Table (4DW format)](images/fig-12.png)

**Figure 12 — Data Structure for Physical Region Description Table (4DW format)**


![Figure 13 — Data Structure for Physical Region Description Table (2DW Format)](images/fig-13.png)

**Figure 13 — Data Structure for Physical Region Description Table (2DW Format)**

A breakdown of each field in a PRD table is shown below. Note that DW2 and DW3 are present only in 4DW format.

| DW0 | Bit | Description |
|---|---|---|
|  | 31:02 | Data Base Address (DBA): Indicates the lower 32-bits of the physical address of the data block. The block shall be Dword aligned, indicated by bits 01:00 being reserved. |
|  | 01:00 | Reserved |


| DW1 | Bit | Description |
|---|---|---|
|  | 31:00 | Data Base Address Upper 32-bits (DBAU): This is the upper 32-bits of the data block physical address. |


| DW2 | Bit | Description |
|---|---|---|
|  | 31:00 | Reserved |


| DW3 | Bit | Description |
|---|---|---|
|  | 31:18 | Reserved |
|  | 17:00 | Data Byte Count (DBC): A ‘0’ based value that indicates the length, in bytes, of the data block. A maximum of length of 256KB may exist for any entry. Bits 1:0 of this field shall be 11b to indicate Dword granularity. A value of ‘3’ indicates 4 bytes, ‘7’ indicates 8 bytes, etc. |

