---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.9.5"
title: "5.9.5 Completion Queues (CQ) Configuration Registers"
parent_sections: ["5 UFS Host Controller Register Interface", "5.9 Config Register"]
pdf_pages: "68-71"
printed_pages: "58-61"
has_tables: true
figures: []
---

# 5.9.5 Completion Queues (CQ) Configuration Registers

The following registers are per queue definition, including queue size, base address, address offset (relative to HCI Base address) of head & tail pointer 8DWs are reserved for defining each completion Queue. Hence, total 1024B address space is reserved for defining 32 completion queues. A controller implements registers for only MCQCap.MAXQ number of Completion Queues. Other addresses will remain reserved and will return value DEADBEEFh when read. The Completion queue number (y) is its own ID. 5.9.5.1 Offset MCQCAP.QCFGPTR*200h + 40h*y + 20h – CQ y Attribute (CQATTRy) (y = Completion Q number

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:31 | RW | Impl Spec | Enable/Disable control for Completion Queue y Enable (CQEN): Completion Queue y, where y = 0..31. Setting a 1 will enable Completion Queue y for use in MCQ mode, while setting a 0 will disable Completion Queue y for use in MCQ mode. NOTE 1 Host SW is expected to ensure that this CQ is empty before disabling this CQ. Once the Host SW disables this CQ, the host controller will not be responsible for any CQ entry pending in this CQ. NOTE 2 Setting this bit of CQy to 0 may not ensure immediate disabling of push to CQy. This behavior is implementation specific. If Host HW controller needs time to disable this CQy, it shall ensure that CQEN value becomes 0 only after push to CQy gets disabled. After setting this bit to 0, Host SW driver shall poll this bit till the value actually reflects value 0. |
| 30:16 | RW | 0000h | Reserved |
| 15:0 | RW | Impl Spec | Completion Queue Size (SIZE): Specifies the depth of this completion queue in terms of DWords. Each CQ entry is 8 Dwords in size. Each CQ is composed of slots which may each contain a queue entry. SIZE is a zero-based value constructed to create the a count of slots. Therefore, SIZE shall indicate a multiple of 8 DWords, equal to the following formula: ᵁᵀᵁᵀ= (ᵄᵅᵅᵆᵃᵅᵆᵅᵆ× 8) −1 Example values for SIZE:<br>15: 16 Dwords (2 queue slots)<br>23: 24 Dwords (3 queue slots) …<br>65535: 65536 Dwords (8192 queue slots) If SIZE is less than 15, then queue entries cannot be pushed into the CQ and host sofware shall disable the queue by setting CQEN = 0. |


##### 5.9.5.2 Offset MCQCAP.QCFGPTR*200h + 40h*y + 24h – CQ y Lower Base Address (CQLBAy)


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:10 | RW | Impl Spec | Completion Queue y Lower Base Address (CQLBAy): Indicates the lower 32-bit base physical address for the Submission Queue y . This base is used when fetching commands for execution. This address shall be 1KB aligned, this field is multiplied by 1024. |
| 09:00 | RO | 0 | Reserved |


##### 5.9.5.3 Offset MCQCAP.QCFGPTR*200h + 40h*y + 28h  – CQ y Upper Base Address (CQUBAy)


| Bit | Type |  | Reset Description |
|---|---|---|---|
| 31:00 | RW | Impl Spec | Completion Queue y Upper Base Address (CQUBAy): Indicates the upper 32-bits for the Completion Queue y base physical address. This base is used when fetching commands for execution. |

5.9.5.4 Offset MCQCAP.QCFGPTR*200h + 40h*y + 2Ch – CQ y Doorbell Address Offset (CQDAOy)

| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:0 | RW Or RO (Impl Spec) | Impl Spec | Completion Queue y Doorbell Address Offset(CQDAOy): Specifies the address offset to the MCQ Operation & Runtime Head and Tail Doorbell Pointer registers for this completion queue. Offset is from the base address of the HCI. The CQ Head Pointer(CQHPy) is located in address UFS_HCI_BASE + CQDAOy. The CQ Tail Pointer(CQTPy) is located in address UFS_HCI_BASE + CQDAOy + 4. NOTE the type of this register is implementation specific. Refer to the data sheet. |

5.9.5.5 Offset MCQCAP.QCFGPTR*200h + 40h*y + 30h - CQ y Interrupt Status Register Address Offset (CQISAOy)

| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:0 | RW Or RO (Impl Spec) | Impl Spec | Completion Queue y Interrupt Status Register Address Offset (CQISAOy): Specifies the address offset to the MCQ Interrupt registers for this completion queue. Offset is from the base address of the HCI. NOTE The type of this register is implementation specific. Refer to the data sheet. |

5.9.5.6 Offset MCQCAP.QCFGPTR*200h + 40h*y + 34h - Completion Queue y Configuration Register (CQCFGy)

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:09 | RO | 0 | Reserved |
| 08:08 | RW | 0 | Interrupt Aggregation Group Valid (IAGVLD): Association with the interrupt aggregation group ID is valid. NOTE: • If 0, events from this CQ is not subjected to interrupt aggregation. • If 1, oIf associated IAG is disabled, events from this CQ is not subjected to interrupt aggregation. oIf associated IAG is enabled, events from this CQ is subjected to configuration of the IAG |
| 07:05 | RO | 0 | Reserved |
| 04:00 | RW | 0 | Interrupt Aggregation Group (IAG): The interrupt aggregation group ID associated with this CQ. |


##### 5.9.5.7 Offset MCQCAP.QCFGPTR*200h + + 40h*y + 38h


| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:0 | RO | 0 | Reserved |


##### 5.9.5.8 Offset MCQCAP.QCFGPTR*200h + 40h*y + 3Ch)


| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:0 | RO | 0 | Reserved |

