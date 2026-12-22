---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.9.1-5.9.3"
title: "5.9.1 Offset 300h – Global Config Register ... 5.9.3 Interrupt Topology"
parent_sections: ["5 UFS Host Controller Register Interface", "5.9 Config Register"]
pdf_pages: "62-64"
printed_pages: "52-54"
has_tables: true
figures: []
---

# 5.9.1 Offset 300h – Global Config Register

This register provides the Global configuration. Host software is expected to ensure that there is no pending task before setting Global Config Registers.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:3 | RO | 0000h | Reserved |
| 2 | RW | 0h | 2DW PRDT Format Enable (2DWPRDTEN). In OoO mode, usage of 2DW format of PRDT entry is mandatory. When set to 1, indicates that 2DW entry format is being used. When set to 0, indicates that legacy 4DW entry format is being used. NOTE 1 • When Host SW enables OoO in the device in any direction, it must use 2DW mode and set Config.2DWPRDTEN to 1. • When Host SW does not enable OoO in any direction, SW has freedom to use 2DW or 4DW format and program Config.2DWPRDTEN accordingly. NOTE 2 • When 2DWPRDTEN = 0, the LDBC and CDS fields of the UTP Transfer Request Descriptor (UTRD) are ignored. The DBC fields of the PRDT entry is used. This retains legacy operation. • When 2DWPRDTEN = 1, the LDBC and CDS fields of the UTP Transfer Request Descriptor must be populated. There is no DBC fields in 2DW PRDT entry format. |
| 1 | RW | 0h | Event Specific Interrupt Enable (ESIE). Enables Event Specific Interrupt • 0h – Event Specific Interrupt is disabled • 1h - Event Specific Interrupt is enabled |
| 0 | RW | 0h | Queue type (QT). Selects the Queue mode for Host controller operation •<br>00h – Legacy Single Doorbell (UTRLDBR Doorbell Mode) •<br>01h – Select Multi-Circular, Multi Doorbell Queue Mode |


#### 5.9.2 Offset 380h – MCQueue Config Register (MCQConfig)

This register provides the Multi-Circular Queue configuration. Arbitration scheme is defined for all active or valid SQs.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:17 | RO | 0000h | Reserved |
| 16:8 | RW | 1Fh | MaxActiveCommand (MAC). The Host Controller shall not send more than the max # of active commands to the device at any time. The Host Controller may have a separate internal limitation independent of this value. Host SW is responsible for setting this value after discovering the device queue depth capability. The default value is 32 commands, allowing operation prior to Host SW initialization. This is a zero-based value. |
| 7:2 |  | 00h | Reserved |
| 1:0 | RW | 0h | Arbitration scheme (AS). Select the arbitration scheme to be use for the Multi- Circular Queue. •<br>00h – Round Robin priority arbitration •<br>01h – Strict priority arbitration • Others - Reserved |


#### 5.9.3 Interrupt Topology

Host controller can support interrupting the processor (or multiple processor cores) over either physical interrupt signal lines, or through event specific interrupt (ESI) topology. This specification provides Interrupt Status (IS) and Interrupt Enable (IE) registers for single processing core, as well as SQ/CQ based Interrupt Status (SQISy/CQISy) and Interrupt Enable (SQIEy/CQIEy) registers for interrupting multiple processing cores. In this kind of interrupting, after getting interrupted, processing core needs to read the interrupt status register (IS/SQISy/CQISy) to determine the reason for interruption. In ESI, interrupts are communicated to a central interrupt controller via event indexes and the interrupt is routed and distributed to processing cores by the interrupt controller. Based on the architecture (ARM, x86, etc.) of the system where UFS HW Host controller is being deployed, there are multiple interrupt controller architecture available with multiple interrupt distribution schemes and these are out of scope for this specification. However, all of them is based on a message being written into a register inside interrupt controller. The message provides all information for the interrupt controller to distribute multiple events to multiple processors. This specification uses a generic event vector-based approach as described below. It is up to the Host controller to map this scheme to specific interrupt distribution scheme that the system employs. System provides an address to the host controller. Whenever Interrupt needs to be raised, Host controller writes a 32-bits interrupt vector to that address. This 32-bits vector encodes multiple events, mapped to multiple simultaneous interrupts, to be distributed to multiple processing cores. Since this vector is interpretable by the interrupt controller of the system, which UFS Host HW controller is part of, the encoding is out of scope of this specification. For MCQ, ESI is recommended. However, a system can use traditional interrupt approach if it does not have message-based interrupt routing and distribution capability. Legacy Single Doorbell, that currently uses traditional interrupt approach, may use ESI too. This is implementation specific.

##### 5.9.3.1 Offset 380h+04h – Event Specific Interrupt Lower Base Address (ESILBA)


| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:00 | RW | Impl Spec | Specifies the lower 32-bits of the system address where Event vector shall be written when ESI is enabled. |


##### 5.9.3.2 Offset 380h+08h – Event Specific Interrupt Upper Base Address (ESIUBA)


| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:00 | RW | Impl Spec | Specifies the upper 32-bits of the system address where Event vector shall be written when ESI is enabled. |

