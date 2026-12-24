---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.3.1-5.3.2"
title: "5.3.1 Offset 20h: IS – Interrupt Status ... 5.3.2 Offset 24h: IE – Interrupt Enable"
parent_sections: ["5 UFS Host Controller Register Interface", "5.3 Operation and Runtime Registers"]
pdf_pages: "38-42"
printed_pages: "28-32"
has_tables: true
figures: []
---

# 5.3.1 Offset 20h: IS – Interrupt Status

This register indicates pending interrupts that require service.
| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:22 | RO | 0h | Reserved |
| 21 | RO | 0 | MCQ Interrupt Aggregation Event Status (IAGES): This bit is transparent and becomes ‘1’ when all of the following conditions are met • Controller is operating in MCQ mode (Config.QT = 1) • ESI is not enabled (Config.ESIE = 0) • At least one interrupt aggregation group has triggered, which means it has satisfied either counter or timer condition When in MCQ mode, and ESI is not used, SW can use traditional interrupt approach. When this bit is set, interrupt routine needs to scan all interrupt aggregation groups to determine which IAG has caused this interrupt. When none of the AIGs are triggered, this bit is automatically cleared. |
| 20 | RO | 0 | MCQ CQ Event Status (CQES): This bit is transparent and becomes ‘1’ when all of the following conditions are met • Controller is operating in MCQ mode (Config.QT = 1) • ESI is not enabled (Config.ESIE = 0) • CQES set only for Events in Queues that do not have interrupt aggregation enabled or the Events that do not belong to MCQIACRy.IACTH counter operation criteria. • At least one bit in CQISy is set and associated bit in CQIEy is set. y = 0..31 When in MCQ mode, and ESI is not used, SW can use traditional interrupt approach. When this bit is set, interrupt routine needs to scan all CQISy registers to determine which event for which CQ has caused this interrupt. To clear this bit, all CQISy[y = 0..31] bits must be cleared by interrupt routine. |
| 19 | RO | 0 | MCQ SQ Event Status (SQES): This bit is transparent and becomes ‘1’ when all of the following conditions are met • Controller is operating in MCQ mode (Config.QT = 1) • ESI is not enabled (Config.ESIE = 0) • SQES set only for Events in Queues that do not have interrupt aggregation enabled or the Events that do not belong to MCQIACRy.IACTH counter operation criteria • At least one bit in SQISy is set and associated bit in SQIEy is set. y = 0..31 When in MCQ mode, and ESI is not used, SW can use traditional interrupt approach. When this bit is set, interrupt routine needs to scan all SQISy registers to determine which event for which SQ has caused this interrupt. To clear this bit, all SQISy[y = 0..31] bits must be cleared by interrupt routine. |
| 18 | RWC | 0 | Indicates that the host controller’s Crypto Engine Fatal Error Status (CEFES): encryption/decryption hardware has encountered an error from which it cannot recover. When the error occurs, the host controller is stopped and both UTRLRSR and UTMRLRSR will be cleared to “0” by host controller. If the error occurs, host SW should reset the host controller. |
| 17 | RWC | 0 | System Bus Fatal Error Status (SBFES): Indicates that the host controller encountered a system bus error that it cannot recover from, such as a bad software pointer. When the error occurs, the host controller shall perform the steps defined in 8.2.1. Host software shall reset the device and the host controller whenever this error occurs. |
| 16 | RWC | 0 | Host Controller Fatal Error Status (HCFES): Indicates that the host controller encountered a fatal error that it cannot recover from. When the error occurs, the host controller is stopped and both UTRLRSR and UTMRLRSR will be cleared to “0” by host controller. If the error occurs, host SW should reset the host controller. |
| 15:13 | RO |  | Reserved. |
| 12 | RWC | 0 | UTP Error Status (UTPES): Indicates that the host controller encountered an error at UTP layer that it cannot recover from. When the error occurs, the host controller will update UTP error code field within Host Controller Status register. It is up to host software to decide how to handle the error condition. |
| 11 | RWC | 0 | Device Fatal Error Status (DFES): Indicates that the host controller encountered a fatal error from device that it cannot recover. When the error occurs, the host controller shall perform the steps defined in 8.2.6. If the error occurs, host SW should reset the device only or the device and host controller. |
| 10 | RWC | 0 | UIC Command Completion Status (UCCS): This bit is set to ‘1’ by the host controller upon completion of a UIC command. |
| 09 | RWC | 0 | UTP Task Management Request Completion Status (UTMRCS): This bit is set to ‘1’ by the host controller upon completion of a task management function whose UTMRD.I bit is set. |
| 08 | RWC | 0 | UIC Link Startup Status (ULSS): indication that Link start-up process has been initiated by the remote end of the Link. This bit corresponds to the UniPro DME_LINKSTARTUP.ind SAP primitive. |
| 07 | RWC | 0 | UIC Link Lost Status (ULLS): This indicates a condition where remote end is trying to re-establish a link and the link is lost. This bit corresponds to the UniPro DME_LINKLOST.ind SAP primitive. |
| 06 | RWC | 0 | UIC Hibernate Enter Status (UHES): When the hibernate entering process is initiated by host software, this field indicates that UniPro hibernate entering process has been completed. If the process was successful, the Link state is changed to the Hibernate state. Register HCS.UPMCRS indicates the status of the hibernation entering process. When the hibernate entering process is initiated by auto-hibernation as defined in AHIT, this field indicates that error is detected during hibernate entering process. Register HCS.UPMCRS indicates the error status. This bit corresponds to the UniPro DME_HIBERNATE_ENTER.ind SAP primitive. |
| 05 | RWC | 0 | UIC Hibernate Exit Status (UHXS): When the hibernate exiting process is initiated by host software, this field indicates that the Link has exited UniPro Hibernate state. Register HCS.UPMCRS indicates the status of the hibernation exiting process. When the hibernate exiting process is initiated by auto-hibernation as defined in AHIT, this field indicates that error is detected during hibernate exiting process. Register HCS.UPMCRS indicates the error status. This bit corresponds to the UniPro DME_HIBERNATE_EXIT.ind SAP primitive. |
| 04 | RWC | 0 | UIC Power Mode Status (UPMS): indicate that the Unipro/PA/DL part of the power mode change has been completed. Register HCS.UPMCRS contains the power mode change status. This bit corresponds to the UniPro DME_POWERMODE.ind SAP primitive. |
| 03 | RWC | 0 | UIC Test Mode Status (UTMS): Indicate that the peer UniPro stack has been set to a given UniPro test mode. This bit corresponds to the UniPro DME_TEST_MODE.ind SAP primitive. |
| 02 | RWC | 0 | UIC Error (UE): Indicate that a layer in the UniPro stack has encountered an error condition. Register UECPA/UECDL/UECN/UECT/UECDME contains the error code for the condition. This bit corresponds to the UniPro DME_ERROR.ind SAP primitive. See 8.1.2 UIC Error. |
| 01 | RWC | 0 | UIC DME_ENDPOINTRESET Indication(UDEPRI): Indicate that the attached device has issued an DME_ENDPOINTRESET indication which is not allowed. |
| 00 | RWC | 0 | UTP Transfer Request Completion Status (UTRCS): When host controller is operating in Legacy Single Doorbell mode (CONFIG.QT=0), this bit is set to ‘1’ by the host controller upon one of the following: • Completion of a UTP transfer request with its UTRD Interrupt bit set to ‘1’. • Interrupt caused by the UTR interrupt aggregation logic. • Overall command Status (OCS) of the completed command is not equal to “SUCCESS” even if its UTRD Interrupt bit set to ‘0’. |


#### 5.3.2 Offset 24h: IE – Interrupt Enable

This register enables and disables the reporting of the corresponding interrupt to host software. When a bit is set (‘1’) and the corresponding interrupt condition is active, then an interrupt is generated. Interrupt sources that are disabled (‘0’) are still indicated in the IS register. This register is symmetrical with the IS register.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:22 | RO | 0h | Reserved |
| 21 | RW | 0 | MCQ Interrupt Aggregation Event Enable (IAGEE): When set and IS.IAGES is set, the controller shall generate an interrupt. |
| 20 | RW | 0 | MCQ CQ Event Enable (CQEE): When set and IS.CQES is set, the controller shall generate an interrupt. |
| 19 | RW | 0 | MCQ SQ Event Enable (SQEE): When set and IS.SQES is set, the controller shall generate an interrupt. |
| 18 | RW | 0 | Crypto Engine Fatal Error Enable (CEFEE): When set and IS.CEFES is set, the controller shall generate an interrupt. |
| 17 | RW | 0 | System Bus Fatal Error Enable (SBFEE): When set and IS.SBFES is set, the controller shall generate an interrupt. |
| 16 | RW | 0 | Host Controller Fatal Error Enable (HCFEE): When set and IS.HCFES is set, the controller shall generate an interrupt. |
| 15:13 | RO | 0 | Reserved |
| 12 | RW | 0 | UTP Error Enable (UTPEE): When set and IS.UTPES is set, the controller shall generate an interrupt. |
| 11 | RW | 0 | When set and IS.DFES is set, the host Device Fatal Error Enable (DFEE): controller shall generate an interrupt. |
| 10 | RW | 0 | UIC COMMAND Completion Enable (UCCE): When set and IS.UCCS is set, the host controller shall generate an interrupt. |
| 09 | RW | 0 | UTP Task Management Request Completion Enable (UTMRCE): When set and IS.UTMRCS is set, the host controller shall generate an interrupt. |
| 08 | RW | 0 | UIC Link Startup Status Enable (ULSSE): When set and IS.ULSS is set, the controller shall generate an interrupt. |
| 07 | RW | 0 | UIC Link Lost Status Enable (ULLSE): When set and IS.ULLS is set, the controller shall generate an interrupt. |
| 06 | RW | 0 | UIC Hibernate Enter Status Enable (UHESE): When set and IS.UHES is set, the controller shall generate an interrupt. |
| 05 | RW | 0 | UIC Hibernate Exit Status Enable (UHXSE): When set and IS.UHXS is set, the controller shall generate an interrupt. |


| Bit | Type |  | Reset Description |
|---|---|---|---|
| 04 | RW | 0 | UIC Power Mode Status Enable (UPMSE): When set and IS.UPMS is set, the controller shall generate an interrupt. |
| 03 | RW | 0 | UIC Test Mode Status Enable (UTMSE): When set and IS.UTMS is set, the controller shall generate an interrupt. |
| 02 | RW | 0 | UIC Error Enable (UEE): When set and IS.UEE is set, the controller shall generate an interrupt. |
| 01 | RW | 0 | UIC DME_ENDPOINTRESET (UDEPRIE): When set and IS. UDEPRI is set, the controller shall generate an interrupt. |
| 00 | RW | 0 | UTP Transfer Request Completion Enable (UTRCE): When set and IS.UTRCS is set, the host controller shall generate an interrupt, when host controller is operating in Legacy Single Doorbell mode (Config.QT = 0). |

