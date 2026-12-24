---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.9.6"
title: "5.9.6 Operation and Runtime Registers - Submission Queues and Completion Queues"
parent_sections: ["5 UFS Host Controller Register Interface", "5.9 Config Register"]
pdf_pages: "71-79"
printed_pages: "61-69"
has_tables: true
figures: []
---

# 5.9.6 Operation and Runtime Registers - Submission Queues and Completion Queues

The following registers are accessed during operation mode by the processor core that own the specific submission queue. Note that addresses of these registers are not fixed relative to base address of HCI. Address of these registers shall be configured (through SQDAO, CQDAO, SQISAO, CQISAO) at Init Phase by Admin processor, to position these registers in the memory mapped address range in which the owner processor core has access permission. To support variety of topology, the specification allows associated SQ and CQs to be owned by different processing cores, which means that, for the same Transfer Request two different processor core might need to be interrupted. The interrupting status registers for each processing cores might be positioned in the memory address region owned by those processing cores. If any fatal or error condition is encountered by HW controller that requires admin level action (for example, resetting the HW controller), the main Interrupt Status (IS) Register shall be used to interrupt the Admin processor core. The communication between admin processing core to other participating processing cores for any error or fatal condition is out of scope of this HCI. y = 0..31

##### 5.9.6.1 Offset SQDAOy – SQ y Head Pointer (SQHPy)


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:18 | RO | 0 | Reserved |
| 17:0 | RW | Impl Spec | Submission Queue y Head Pointer: This register holds the 32-bits offset of system memory mapped address of the head entry of this Submission Queue, relative to {SQUBAy, SQLBAy}. The content of this register is primarily updated by Host HW controller when it fetches an entry from this Submission Queue, and read by Host Driver SW either by polling or upon interrupt, to determine amount of free space available in this Submission queue. It is read only by Host SW when Queue enable bit in SQATTR is “1”. The pointer is DWord aligned, bit 0-1 are zero. The size of SQ is specified by SQATTRy.SIZE, which is 16 bits wide and in terms of DW. Hence this field is 18 bits wide. |


##### 5.9.6.2 Offset SQDAOy + 04h – SQ y Tail Pointer (SQTPy)


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:18 | RO | 0 | Reserved |
| 17:0 | RW | Impl Spec | Submission Queue y Tail Pointer: This register holds the 32-bits offset of system memory mapped address of the Tail entry of this Submission Queue, relative to {SQUBAy, SQLBAy}. The content of this register is primarily updated by Host Driver SW when a new entry is pushed into this Submission queue and read by Host HW controller to determine if this Submission queue is empty. The pointer is DWord aligned, bit 0-1 are zero. The size of SQ is specified by SQATTRy.SIZE, which is 16 bits wide and in terms of DW. Hence this field is 18 bits wide. NOTE A write operation to tail pointer indicates that SW has enqueued new SQ entry. Host starts calculating number of SQ entries only when Tail pointer is written by SW driver. Hence, Host driver shall make write operation to the tail pointer register of SQy whenever it wants to conveny HW controller about the newly added entry/entries in SQy. |


##### 5.9.6.3 Offset SQDAOy + 08h – SQ y Run Time Command (SQRTCy)

SQRTCy and SQRTSy are used for submission queue specific management by owner process of the submission queue. Currently 2 such management functions are defined. Similar to Legacy Single Doorbell run/stop function that is controlled by UTRLRSR, Running/Stopping of a submission queue is done by SQRTCy.STOP. The status of whether a SQ is running or stopped is available in SQRTSy.STS. Cleanup of host HW resources for an aborted TR task of a SQ is initiated by SQRTCy.ICU. The nexus of the task {Initiator ID, LUN, Task Tag} is specified in SQCTIy. The status of the HW cleanup is available in SQRTSy.CUS and SQRTSy.RTC. The host controller shall free up any resources associated to the nexus, and shall post a Completion Queue entry with OCS = ABORTED if clean up successful. NOTE The Initiator ID is comprised of two fields in the UPIU, IID as the least significant nibble and IID_EXT as the most significant nibble.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:2 | R | 0 | Reserved |
| 1 | RW | 0 | Initiate Clean Up(ICU) : By writing ‘1’ to this field, SW initiates the host controller HW resource cleanup associated with a task with nexus {Initiator ID-LUN-Task Tag } in SQCTIy register. When SW sets this bit to ‘1’, host controller shall immediately clear SQRTSy.CUS and SQRTSy.RTC, before initiating the cleanup process. Host controller shall self-clear this field to ‘0’ when all resources for the corresponding task is cleaned up. The status of the cleanup and return code are available in SQRTSy.CUS and SQRTSy.RTC respectively. NOTE The Initiator ID is comprised of two fields in the UPIU, IID as the least significant nibble and IID_EXT as the most significant nibble. |
| 0 | RW | 0 | Submission Queue Stop(STOP): Host software sets this bit as ‘1’ to stop the SQ fetch, and clears to ‘0’ to resume fetching of the SQ entry. When this value is changed from ‘0’ to ‘1’ by host software, the host controller stops the fetching entries from Submission Queue. When host controller successfully stops SQ fetching, it shall set SQISy.STS to ‘1’ to indicate that SQ fetching is stopped and shall raise interrupt for this SQ if SQIEy.SIE is set. Host contrtoller will continue to execute all tasks that had been de-queued from the SQ before stopping it. When this value is changed from ‘1’ to ‘0’ by host software, the host controller shall resume fetching entries from Submission Queue. When host controller successfully resumes SQ fetching, it shall set SQISy.STS to ‘0’ to indicate that SQ fetching is resumed and shall raise interrupt for this SQ if SQIEy.SIE is set. |


##### 5.9.6.4 Offset SQDAOy + 0Ch – SQ y Cleanup Task Information (SQCTIy)


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:24 | R | 0 | Reserved |
| 23:20 | RW | 0 | EXT_IID |
| 19:16 | RW | 0 | IID |
| 15:8 | RW | 0 | LUN |
| 7:0 | RW | 0 | Task Tag |


##### 5.9.6.5 Offset SQDAOy + 10h – SQ y Run Time Status (SQRTSy)


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:8 | RO | 0 | Reserved |
| 7:4 | RO | 0 | CleanUp Command Return Code(RTC) : Host controller sets this return code to provide more details of the cleanup process. It is valid only when CUS is 1. 0 : Success 1 : Fail – Task Not found 2 : Fail – SQ not stopped 3 : Fail – SQ is disabled Others : Reserved |
| 3:2 | RO | 0 | Reserved |
| 1 | RO | 0h | SQ CleanUp Status(CUS) : Indicates whether HW cleanup process has been completed or not.<br>0: The resource clean is not completed yet.<br>1: The resource clean completed. This field is useful for polling and is equivalent to SQISy.SUS<br>Note that the final result of the cleanup process is available in RTC field. |
| 0 | RO | 0h | Indicates whether the fetching of SQ entry is stopped or SQ Stop Status(STS) : running.<br>0: Running the fetching of the SQ Entry<br>1: Stopped the fetching of the SQ Entry |


##### 5.9.6.6 Offset SQISAOy – SQ y Interrupt Status (SQISy)

This register indicates pending interrupts for this SQ that requires service.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:4 | RO | 0h | Reserved |
| 3 | RWC | 0h | CQ Disable Status(CDS) : Indicates that mapped CQ is not enabled and SQ is enabled. CQ Entry can not be posted. |
| 2 | RWC | 0h | SQ CleanUp Status(SUS) : Indicates that HW resource clean up command is complete. Upon this interrupt, ISR should check SQRTSy.RTC for final results. |
| 1 | RWC | 0h | Indicates that the SQ entry stopping/running command is SQ Stop Status(SSS) : complete. Upon this interrupt, ISR should check SQRTSy.STS for more details. |
| 0 | RWC | 0 | Head Entry Fetch Status (HEFS): Indicates that the Head entry of the SQy has been fetched by Host controller. Upon receiving this interrupt, Host SW reads SQHPy to determine amount of free space in the SQy. The following events are used for (1) setting this bit to ‘1’ irrespective of IAG association of this queue, and (2) towards counting in associated IAG if IAG is active for this queue: • Head Entry of this queue is fetched by host controller |


##### 5.9.6.7 Offset SQISAOy + 04h – SQ y Interrupt Enable (SQIEy)

This register enables and disables the reporting of the corresponding interrupt to host software. When a bit is set (‘1’) and the corresponding interrupt condition is active, then an interrupt is generated to the processing core that owns this Submission Queue. Interrupt sources that are disabled (‘0’) are still indicated in the IS register. This register is symmetrical with the SQISy register.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:4 | RO | 0h | Reserved |
| 3 | RW | 0h | CQ Disable Interrupt Enable(CDIE) When set and SQISy.CDS is set, the controller shall generate an interrupt. |
| 2 | RW | 0h | SQ CleanUp Interrupt Enable(SCIE) When set and SQISy.SCS is set, the controller shall generate an interrupt. |
| 1 | RW | 0h | SQ Stop Interrupt Enable(SSIE) When set and SQISy.SSS is set, the controller shall generate an interrupt. |
| 0 | RW | 0 | Head Entry Fetch Interrupt Enable (HEFIE): When set and SQISy.HEFS is set, the controller shall generate an interrupt. |


##### 5.9.6.8 Offset CQDAOy – CQ y Head Pointer (CQHPy)


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:18 | RO | 0 | Reserved |
| 17:0 | RW | Impl Spec | Completion Queue y Head Pointer: This register holds the 32-bits offset of system memory mapped address of the head entry of this Completion Queue, relative to {CQUBAy, CQLBAy}. The content of this register is primarily updated by Host Driver SW when it fetches an entry from this Completion Queue, and read by Host HW Controller, to determine amount of free space available in this Completion queue. The pointer is DWord aligned, bit 0-1 are zero. The size of CQ is specified by CQATTRy.SIZE, which is 16 bits wide and in terms of DW. Hence this field is 18 bits wide. |


##### 5.9.6.9 Offset CQDAOy + 04h – CQ y Tail Pointer (CQTPy)


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:18 | RO | 0 | Reserved |
| 17:0 | RW | Impl Spec | Completion Queue y Tail Pointer: This register holds the 32-bits offset of system memory mapped address of the Tail entry of this Completion Queue, relative to { CQUBAy, CQLBAy}. The content of this register is primarily updated by Host Controller when a new entry is pushed into this Completion queue and read by Host Driver SW to determine if this Completion queue is empty. It is read only by Host SW when Queue enable bit in CQATTR is “1”. The pointer is DWord aligned, bit 0-1 are zero. The size of CQ is specified by CQATTRy.SIZE, which is 16 bits wide and in terms of DW. Hence this field is 18 bits wide. |


##### 5.9.6.10  Offset CQISAOy – CQ y Interrupt Status (CQISy)

This register indicates pending interrupts for this CQ that requires service.

| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:1 | RO | 0h | Reserved |
| 00 | RWC 0 |  | Tail Entry Push Status (TEPS): Indicates that a new Completion entry has been pushed at the tail of this CQ by Host controller. Upon receiving this interrupt, Host SW reads CQTPy to determine if this completion Queue is empty. The following events are used for (1) setting this bit to ‘1’ irrespective of IAG association of this queue, and (2) towards counting in associated IAG if IAG is active for this queue: • Overall command Status (OCS) of the completed command is equal to “SUCCESS” with its UTRD Interrupt bit set to ‘1’. • Overall command Status (OCS) of the completed command is not equal to “SUCCESS” irrespective of its UTRD Interrupt bit value. |


##### 5.9.6.11 Offset CQISAOy + 04h – CQ y Interrupt Enable (CQIEy)

This register enables and disables the reporting of the corresponding interrupt to host software. When a bit is set (‘1’) and the corresponding interrupt condition is active, then an interrupt is generated to the processor core that own this Completion Queue. Interrupt sources that are disabled (‘0’) are still indicated in the IS register. This register is symmetrical with the CQISy register.

| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31:1 | RO | 0h | Reserved |
| 0 | RW | 0 | Tail Entry Push Interrupt Enable (TEPIE): When set and CQISy.TEPS is set, the controller shall generate an interrupt. |


##### 5.9.6.12 Offset CQISAOy + 08h – MCQ Interrupt Aggregation Control Register y (MCQIACRy)

NOTE For this register, y = 0..MCQCAP.MIAG – 1 where MCQCAP.MIAG ≤ CQCAP.MAXQ

| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 31 | RW | 0 | Interrupt Aggregation Enable/Disable (IAEN): When set to ‘0’ by host software, command reponses are neither counted nor timed. Interrupts are still triggerred by responses to Interrupt Commands. When set to ‘1’, the interrupt aggregation mechanism is enabled and aggregation-based interrupts are generated Bit Value Description 0 Disable 1 Enable |
| 30:25 | RO | 0 | Reserved |
| 24 | WO | 0 | Interrupt aggregation parameter write enable (IAPWEN): When host SW writes ‘1’, the values in IACTH and IATOVAL are updated with the contents written at the same cycle. When host SW writes ‘0’, the values in IACTH and IATOVAL are not updated. NOTE Write operations to IACTH and IATOVAL are only allowed when no commands are outstanding. |
| 23:21 | RO | 0 | Reserved |
| 20 | RO | 0 | Interrupt aggregation status bit (IASB): This bit indicates to Host SW whether any responses have been received and counted towards interrupt aggregation (i.e., IASB is set iff IA counter > 0). Bit Value Description No commands has been received since last counter reset 0 (IA counter = 0) At least one command has been received and counted 1 (IA counter > 0) |
| 19:17 | RO | 0 | Reserved |
| 16 | WO | 0 | Counter and Timer Reset(CTR): When host SW writes ‘1’, the interrupt aggregation timer and counter are reset. It is recommended that host software use this field to reset the timer and counter every time it services newly received UTP responses. |
| 15:13 | RO | 0 | Reserved |


| Bit Value | Description |
|---|---|
| 0 | Disable |
| 1 | Enable |
| 0 | No commands has been received since last counter reset (IA counter = 0) |
| 1 | At least one command has been received and counted (IA counter > 0) |


| Bit |  |  | Type Reset Description |
|---|---|---|---|
| 12:8 | RW | 0 | Interrupt aggregation counter threshold (IACTH): Host SW uses this field to configure the number of responses that are required to generate an interrupt. Counter Operation: As events (refer to description of SQIS.HEFS and CQIS.TEPS) from queues associated with this IAG are received by the host controller, they are counted in a counter that is incremented with each such event. The counter is reset by software during the interrupt service routine. The counter stops counting when it reaches the value configured in IACTH, and sets the IS.IAGES bit. The maximum allowed value is 31 NOTE 1 When IACTH is 0, responses are not counted, and counting-based interrupts are not generated. NOTE 2 QUERY RESPONSE UPIUs and NOP IN UPIUs shall not be counted by the Interrupt Aggregation logic In order to write to this field, the IAPWEN bit must be set at the same write operation. |
| 7:0 | RW | 0 | Interrupt aggregation timeout value (IATOVAL): Host SW uses this field to configure the maximum time allowed between a response arrival to the host controller and the generation of an interrupt. Timer Operation: The timer is reset by software during the interrupt service routine. It starts running when the host controller first recieves any of the events (refer to description of SQIS.HEFS and CQIS.TEPS) from queues associated with this IAG after the timer was reset. The timer stops when it reaches the value configured in IATOVAL, and the IS.IAGES bit is set. NOTE 1 When IATOVAL is 0, the timer is not running, and timer-based interrupts are not generated. NOTE 2 QUERY RESPONSE UPIUs and NOP IN UPIUs shall not be counted by the Interrupt Aggregation logic. The Time units in this field are 40 us. Therefore, writing 0x01 represents a time-out value of 40 us, and writing 0xFF represents a time-out value of 10.2 ms |

