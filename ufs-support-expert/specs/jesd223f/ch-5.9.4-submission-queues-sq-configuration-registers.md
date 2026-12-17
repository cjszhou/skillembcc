---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.9.4"
title: "5.9.4 Submission Queues (SQ) Configuration Registers"
parent_sections: ["5 UFS Host Controller Register Interface", "5.9 Config Register"]
pdf_pages: "64-68"
printed_pages: "54-58"
has_tables: true
figures: []
---

# 5.9.4 Submission Queues (SQ) Configuration Registers

| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:00 | RW | Impl Spec | Specifies the lower 32-bits of the system address where Event vector shall be written when ESI is enabled. |
| 31:00 | RW | Impl Spec | Specifies the upper 32-bits of the system address where Event vector shall be written when ESI is enabled. |

The following registers are per queue definition, including queue size, priority, completion queue mapping to submission queue, base address, address offset (relative to HCI base address) of head and tail pointer 8DWs are reserved for defining each submission Queue. Hence, a total 1024B address space is reserved for defining 32 submission queues. A controller implements registers for only MCQCap.MAXQ number of Submission Queues. Other addresses will remain reserved and will return value DEADBEEFh when read. The Submission queue number (y) is its own ID.

##### 5.9.4.1 Offset MCQCAP.QCFGPTR*200h+40h*y – Submission Queue y Attributes (SQATTRy)


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:31 | RW | Impl Spec | Submission Queue y Enable (SQEN). Enable/Disable control for Submission Queue y, why y = 0..31. Setting a 1 will enable Submission Queue y for use inMCQ mode, while setting a 0 will disable Submission Queue y for use in MCQ mode. NOTE 1 Host SW is expected to ensure that this SQ is empty before disabling this SQ. Once the Host SW disables this SQ, the host controller will not be responsible for any commands pending in this SQ. NOTE 2 Setting this bit of SQy to 0 may not ensure immediate disabling of SQy fetching. This behavior is implementation specific. If Host HW controller needs time to disable this SQy, it shall ensure that SQEN value becomes 0 only after SQy gets disabled. After setting this bit to 0, Host SW driver shall poll this bit till the value actually reflects value 0. |
| 30:28 | RW | Impl Spec | Priority level for the Queue (SQPL): 0 to 7 is valid priority value, with lower value having higher priority. |
| 27:24 | RW | 0000h | Reserved |
| 23:16 | RW | Impl Spec | Indicates completion Queue ID that is Completion Queue ID (CQID): mapped to this Submission Queue SW shall ensure this CQ ID value is valid, and the CQ is adequately configured and enabled. Otherwise, Host controller’s behavior is undefined. |
| 15:0 | RW | Impl Spec | Submission Queue Size (SIZE): Specifies the depth of this submission queue in terms of DWords Each SQ entry is 8 Dwords in size. Each SQ is composed of slots which may each contain a queue entry. SIZE is a zero-based value constructed to create a count of slots. Therefore, SIZE shall indicate a multiple of 8 Dwords, equal to the following formula: ᵁᵀᵁᵀ= (ᵄᵅᵅᵆᵃᵅᵆᵅᵆ× 8) −1 Example values for SIZE:<br>15: 16 Dwords (2 queue slots)<br>23: 24 Dwords (3 queue slots) …<br>65535: 65536 Dwords (8192 queue slots) If SIZE is less than 15, then queue entries cannot be pushed into the SQ and host sofware shall disable the queue by setting SQEN = 0. |

5.9.4.2 Offset MCQCAP.QCFGPTR*200h+40h*y+04h – Submission Queue y Lower Base Address (SQLBAy)

| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:10 | RW | Impl Spec | Submission Queue y Lower Base Address (SQLBAy): Indicates the lower 32-bit base physical address for the Submission Queue y . This base is used when fetching commands for execution. This address shall be 1KB aligned, this field is multiplied by 1024. |
| 09:00 | RO | 0 | Reserved |

5.9.4.3 Offset MCQCAP.QCFGPTR*200h+40h*y+08h – Submission Queue y Upper Base Address (SQUBAy)

| Bit | Type |  | Reset Description |
|---|---|---|---|
| 31:00 | RW | Impl Spec | Submission Queue y Upper Base Address (SQUBAy): Indicates the upper 32-bits for the Submission Queue y base physical address. This base is used when fetching commands for execution. |

5.9.4.4 Offset MCQCAP.QCFGPTR*200h + 40h*y + 0Ch – Submission Queue y  Doorbell Address Offset (SQDAOy)

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:0 | RW Or RO (Impl Spec) | Impl Spec | Specifies the address offset to the MCQ Operation & Runtime Head and Tail Doorbell Pointer registers for this submission queue. Offset is from the base address of the HCI. The SQ Head Pointer(SQHPy) is located in address UFS_HCI_BASE + SQDAOy. The SQ Tail Pointer(SQTPy) is located in address UFS_HCI_BASE + SQDAOy + 4. NOTE The type of this register is implementation specific. Refer to the data sheet. |

5.9.4.5 Offset MCQCAP.QCFGPTR*200h + 40h*y + 10h – Submission Queue y Interrupt Status Register Address Offset (SQISAOy)

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:0 | RW Or RO (Impl Spec) | Impl Spec | Specifies the address offset to the MCQ Interrupt registers for this submission queue. Offset is from the base address of the HCI. NOTE The type of this register is implementation specific. Refer to the data sheet. |

5.9.4.6 Offset MCQCAP.QCFGPTR*200h + 40h*y + 14h – Submission Queue y Configuration Register (SQCFGy)

| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:09 | RO | 0 | Reserved |
| 08:08 | RW | 0 | Interrupt Aggregation Group Valid (IAGVLD): Association with the interrupt aggregation group ID is valid. NOTE: • If 0, events from this SQ is not subjected to interrupt aggregation. • If 1, oIf associated IAG is disabled, events from this SQ is not subjected to interrupt aggregation. oIf associated IAG is enabled, events from this SQ is subjected to configuration of the IAG |
| 07:05 | RO | 0 | Reserved |
| 04:00 | RW | 0 | Interrupt Aggregation Group (IAG): The interrupt aggregation group ID associated with this SQ. |


##### 5.9.4.7 Offset MCQCAP.QCFGPTR*200h+40h*y + 18h


| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:0 | RO | 0 | Reserved |


##### 5.9.4.8 Offset MCQCAP.QCFGPTR*200h+40h*y + 1Ch


| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:0 | RO | 0 | Reserved |

