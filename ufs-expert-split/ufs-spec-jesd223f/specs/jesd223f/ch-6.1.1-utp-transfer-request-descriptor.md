---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "6.1.1"
title: "6.1.1 UTP Transfer Request Descriptor"
parent_sections: ["6 Data Structures", "6.1 Legacy Single Doorbell Mode - UTP Transfer Request List"]
pdf_pages: "79-84"
printed_pages: "69-74"
has_tables: true
figures: ["10"]
---

# 6.1.1 UTP Transfer Request Descriptor

This table defines Transfer Request Descriptor for UTP commands. The data structure supports a 32-bit or 64-bit memory buffer address space.

|  | 3 1 | 3 0 | 2 9 | 2 8 | 2 7 | 2 6 | 2 5 | 2 4 | 2 3 | 2 2 | 2 1 | 2 0 | 1 9 | 1 8 | 1 7 | 1 6 | 1 5 | 1 4 | 1 3 | 1 2 | 1 1 | 1 0 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DW 0 | Command Type |  |  |  |  | R DD |  | I | C E | Reserved |  |  |  |  |  |  | Total EHS Length |  |  |  |  |  |  |  | Crypto Config. Index (CCI) |  |  |  |  |  |  |  |
| DW 1 | Data Unit Number Lower 32 bits (DUNL) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DW 2 | Last DATA Byte Count (LDBC) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Common Data Size (CDS) |  |  |  |  |  |  |  | Overall Command Status |  |  |  |  |  |  |  |
| DW 3 | Data Unit Number Upper 32 bits (DUNU) |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DW 4 | UTP Command Descriptor Base Address |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Reserved |  |  |  |  |  |  |
| DW 5 | UTP Command Descriptor Base Address Upper 32 bits |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DW 6 | Response UPIU Offset |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | Response UPIU Length |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| DW 7 | PRDT Offset |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  | PRDT Length |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 10 — UTP Transfer Request Descriptor](images/fig-10.png)

**Figure 10 — UTP Transfer Request Descriptor**

The following tables provide the description of the data structure.

| DW0 | Bit | Description |
|---|---|---|
|  | 31:28 | Command Type (CT): CT = 1h. Type of the command to be transferred. Bits Definition 0h Reserved 1h UFS Storage 2h-Eh Reserved Nullified UTRD (valid only in MCQ Mode): Host controller skips this transfer request, reply CQ entry to Host SW with OCS = ABORTED Fh NOTE This value is valid only when Config.QT is 01h – Select Multi-Circular Queue Mode |
|  | 27 | Reserved |
|  | 26:25 | Data Direction (DD): This field indicates the direction of a data transfer as part of this command. When set to ‘01b’, indicates that the transfer is from system memory to the target device. The PRDT is used as the memory block descriptions for the source. When set to ‘10b’, indicates that the transfer is from the target device to system memory. The PRDT is used the memory block descriptions for the destination. This field is cleared to ‘00b’ when there is no data transfer. Bits Definition No data transfer. PRDT shall have 0 00b entry. 01b From system memory to target device 10b From target device to system memory 11b Reserved |
|  | 24 | Interrupt (I): This field indicates the type of command with regard to interrupt generation. Bit Definition Description Hardware shall count the completion of this command Regular 0b towards interrupt aggregation. Impact on IS.UTRCS isCommanddescribed in Interrupt Aggregation 5.9.6.12. Hardware shall set IS.UTRCS to ‘1’ on completion ofInterrupt1bthis command. The completion is not counted towards Command interrupt aggregation. NOTE 1 QUERY RESPONSE UPIUs and NOP IN UPIUs are not counted towards interrupt aggregation by the host controller hardware. If an interrupt is required upon the completion of a Query Request or NOP transaction, UTRD.I bit shall be set. NOTE 2 For MCQ mode, see CQISy.TEPS. |


| Bits | Definition |
|---|---|
| 0h | Reserved |
| 1h | UFS Storage |
| 2h-Eh | Reserved |
| Fh | Nullified UTRD (valid only in MCQ Mode): Host controller skips this transfer request, reply CQ entry to Host SW with OCS = ABORTED NOTE This value is valid only when Config.QT is 01h – Select Multi-Circular Queue Mode |
| 00b | No data transfer. PRDT shall have 0 entry. |
| 01b | From system memory to target device |
| 10b | From target device to system memory |
| 11b | Reserved |


| Bit | Definition | Description |
|---|---|---|
| 0b | Regular Command | Hardware shall count the completion of this command towards interrupt aggregation. Impact on IS.UTRCS is described in Interrupt Aggregation 5.9.6.12. |
| 1b | Interrupt Command | Hardware shall set IS.UTRCS to ‘1’ on completion of this command. The completion is not counted towards interrupt aggregation. |


|  | Bit | Description |
|---|---|---|
| DW0 | 23 | Crypto Enable (CE): Bit Definition Disable cryptographic operations for this transaction. 0b Enable cryptographic operations for this transaction. Incoming payload is decrypted if the command is SCSI READ operation; 1b Outgoing payload is encrypted if the command is SCSI WRITE operation. UFS host controller takes no action for all other commands. NOTE This field is valid only in controllers supporting cryptographic operations (CAP.CS = 1). If CAP.CS = 0, this field is reserved. |
|  | 22:16 | Reserved |
|  | 15:08 | Total EHS Length (TEL): This field represents the size in 32‐bytes units of all Extra Header Segments contained within the UPIU. Total EHS length align with Device spec, the valid value of this field should be one of the following, 0,1,2,3. NOTE This field is valid when CAP.EHSLUTRDS is 1. |
|  | 07:00 | Crypto Configuration Index (CCI): The index of Crypto Configuration to be used with this transaction. The values allowed are between 0 and CCAP.CFGC When UTRD.CE is 0, this field is reserved. NOTE This field is valid only in controllers supporting cryptographic operations (CAP.CS = 1). If CAP.CS = 0, this field is reserved. |


| Bit | Crypto Enable (CE): Definition |
|---|---|
| 0b | Disable cryptographic operations for this transaction. |
| 1b | Enable cryptographic operations for this transaction. Incoming payload is decrypted if the command is SCSI READ operation; Outgoing payload is encrypted if the command is SCSI WRITE operation. UFS host controller takes no action for all other commands. NOTE This field is valid only in controllers supporting cryptographic |


| DW1 | Bit | Description |
|---|---|---|
|  | 31:00 | : Contains bits [31:00] of the 64-bit DUN Data Unit Number Lower 32 bits (DUNL) cryptographic parameter which is used by some algorithms for key generation. NOTE This field is valid only in controllers supporting cryptographic operations (CAP.CS = 1). If CAP.CS = 0, this field is reserved. |


| DW2 | Bit | Initialization Value | Description |
|---|---|---|---|
|  | 31:16 |  | Last Data Byte Count (LDBC): Indicates the size of the data block of the last PRDT Entry. A maximum of length of 256KB may exist for this entry. Dword granularity. A value of ‘0’ indicates 4B, a value of ‘1’ indicates 8B, etc. |
|  | 15:08 |  | Common Data Size (CDS): This value indicates the PRDT Entry size for all PRDT Entries, except for the last PRDT entry. A maximum length of 256KB may exist for any entry. Granularity of this field is 4096 Bytes. Only values in range of 1-64 are valid. A value of ‘3’ indicates that a Data Buffer Pointed by a single PRDT entry is 12KB. |
|  | 07:00 | 0Fh | Contains the command status of the Overall Command Status (OCS): associated command. The command status field is valid after host controller has cleared the corresponding UTRLDBR bit to zero. Value Description<br>00h SUCCESS<br>01h INVALID_COMMAND_TABLE_ATTRIBUTES<br>02h INVALID_PRDT_ATTRIBUTES<br>03h MISMATCH_DATA_BUFFER_SIZE<br>04h MISMATCH_RESPONSE_UPIU_SIZE<br>05h COMMUNICATION_FAILURE within UIC layers<br>06h ABORTED FATAL ERROR within host controller that is not covered<br>07h by the error conditions described above in this table.<br>08h DEVICE FATAL ERROR: A fatal error within the device<br>09h INVALID_CRYPTO_CONFIGURATION<br>0Ah GENERAL_CRYPTO_ERROR<br>0Bh-0Eh Reserved<br>0Fh INVALID_OCS_VALUE<br>10h-FFh Reserved |


| Value | Description |
|---|---|
| 00h | SUCCESS |
| 01h | INVALID_COMMAND_TABLE_ATTRIBUTES |
| 02h | INVALID_PRDT_ATTRIBUTES |
| 03h | MISMATCH_DATA_BUFFER_SIZE |
| 04h | MISMATCH_RESPONSE_UPIU_SIZE |
| 05h | COMMUNICATION_FAILURE within UIC layers |
| 06h | ABORTED |
| 07h | FATAL ERROR within host controller that is not covered by the error conditions described above in this table. |
| 08h | DEVICE FATAL ERROR: A fatal error within the device |
| 09h | INVALID_CRYPTO_CONFIGURATION |
| 0Ah | GENERAL_CRYPTO_ERROR |
| 0Bh-0Eh | Reserved |
| 0Fh | INVALID_OCS_VALUE |
| 10h-FFh | Reserved |


| DW3 | Bit | Description |
|---|---|---|
|  | 31:00 | : Contains bits [63:32] of the 64-bit DUN Data Unit Number Upper 32 bits (DUNU) cryptographic parameter which is used by some algorithms for key generation. NOTE This field is valid only in controllers supporting cryptographic operations (CAP.CS = 1). If CAP.CS = 0, this field is reserved. |


| DW4 | Bit | Description |
|---|---|---|
|  | 31:07 | UTP Command Descriptor Base Address (UCDBA): Indicates the lower 32-bits of the physical address of the command descriptor, which contains the Command, Status, and PRD Table. This address shall be aligned to a 128-byte address, indicated by bits 06:00 being reserved. |
|  | 06:00 | Reserved |


| DW5 | Bit | Description |
|---|---|---|
|  | 31:00 | UTP Command Descriptor Base Address Upper 32-bits (UCDBAU): This is the upper 32-bits of the Command Descriptor Base. |


| DW6 | Bit | Description |
|---|---|---|
|  | 31:16 | Response UPIU Offset (RUO): This field contains the Dword offset of the Response UPIU within the Command Descriptor. The Response UPIU may be located at a 64-bit aligned boundary right after Command UPIU in the Command Descriptor (Bit 16 is always 0). |
|  | 15:00 | Response UPIU Length (RUL): This field contains the length of the Response UPIU in Dword. The use and format of the Response UPIU depends on command type for this command. |


| DW7 | Bit | Description |
|---|---|---|
|  | 31:16 | PRDT Offset (PRDTO): This field contains the Dword offset for the Physical Region Description Table within the Command Descriptor. The Physical Region Description Table may be located at a 64-bit aligned boundary right after Response UPIU in the Command Descriptor (Bit 16 is always 0). This field is valid only when field PRDTL > 0. |
|  | 15:00 | PRDT Length (PRDTL): This field contains the count of the entries in PRDT. A ‘0’ means that PRDT is empty. If this field is ‘0’, then no data transfer shall occur with the command. The use and format of the PRDT depends on command type for this command. For non-data transfer requests and Device Management function, this field must set to ‘0’. Only the commands that require data transfer operation could have non-zero value. The rule is that if a command requires at least one Data-in UPIU or Data-Out UPIU in its sequence, then non-empty PRDT is required. |

