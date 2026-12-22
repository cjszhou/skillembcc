---
spec: JESD220G
spec_version: "UFS 4.1"
section: "E.6.3"
title: "E.6.3 Changes in Features Already Defined in UFS 1.1"
parent_sections: ["Annex E (Informative) Differences Between Revisions", "E.6 Changes between JESD220B and its Predecessor JESD220A (June 2012)"]
pdf_pages: "537-542"
printed_pages: "517-522"
has_tables: false
figures: []
---

# E.6.3 Changes in Features Already Defined in UFS 1.1

Changes for features already defined in the previous version of the standard are summarized in the following:
- 
4.1 “General Features”, Mandatory support for HS-GEAR2
- 
5.4.3 “MIPI UniPro Related Attributes”, DME_DDBL1_ManufacturerID and DME_DDBL1_DeviceClass, Used Attribute names defined in [MIPI-UniPro] and fixed Attribute ID value.
- 
5.5.1.1 “Client-Server Model”, Deleted the sentence: “Only one Task can be processed at a time within a Logical Unit. If a device contains multiple Logical Units, it could have the ability to process multiple Tasks simultaneously or concurrently if so designed.”.
- 
7.3.1 “EndPointReset”, Deleted the sentence “Note that if the device has already completed the initialization phase before receiving the EndPointReset, it is not required to set fDeviceInit to ‘1‘ and wait until the device clears it.”.
- 
7.4.1 “Device Power Modes”, Clarified logical unit response to SCSI commands for each power mode. UFS-Sleep power mode: added the sentence: “VCC power supply should be restored before issuing START STOP UNIT command to request transition to Active power mode or PowerDown power mode.”.  Figure “Power Mode State Machine”: added Powered On power mode, arrow from Active to Pre-Sleep with “bInitPowerMode=00h”, and some notes.  Defined all power mode transitions. Added the sentence: “The effects of concurrent power mode changes requested by START STOP UNIT commands with the IMMED bit set to one are vendor specific.”. Added the sentence: “A START STOP UNIT command with the IMMED bit set to zero causing a transition to Active, Sleep, or PowerDown power modes shall not complete with GOOD status until the device reaches the power mode specified by the command.”.  Added 7.4.1.9 “Device Well Known Logical Unit Responses to SCSI commands”
- 
New 7.4.4 “Logical Unit Power Condition”
- 
8.6 “UFS PHY Attributes”, Added the following M-PHYSM Attributes: TX_Hibern8Time_Capability, TX_Advanced_Granularity_Capability, TX_Advanced_Hibern8Time_Capability, TX_HS_Equalizer_Setting_Capability, RX_Hibern8Time_Capability, RX_PWM_G6_G7_SYNC_LENGTH_Capability, RX_HS_G2_SYNC_LENGTH_Capability, RX_HS_G3_SYNC_LENGTH_Capability, RX_HS_G2_PREPARE_LENGTH_Capability, RX_HS_G3_PREPARE_LENGTH_Capability, RX_Advanced_Granularity_Capability, RX_Advanced_Hibern8Time_Capability, RX_Advanced_Min_ActivateTime_Capability.
- 
9.6.6 “UniPro Attributes”, Added the UniProSM PA_MaxDataLanes constant, PA_AvailTxDataLanes and PA_AvailRxDataLanes Attributes.
- 
Table 10.20 — Sense Key, Deleted the sentence: “The UNIT ATTENTION condition will remain set until an explicit REQUEST SENSE has been issued to the target.”
- 
10.5.5 “DATA OUT UPIU”, Added the sentence: “Note that in case out of order DATA OUT UPIUs, the last data portion may not be transmitted by the final UPIU.”.
- 
10.5.6 “DATA IN UPIU”, Added the sentence: “Note that in case out of order DATA IN UPIUs, the final data portion may not be transmitted by the last UPIU.”
- 
10.5.7 “READY TO TRANSFER UPIU”” Added the sentence: “The Data Buffer Offset shall be an integer multiple of four.”. Added the sentence: “The Data Transfer Count field shall be always an integer multiple of four bytes except for RTT which requests the final portion of data in the transfer.”.
- 
New 10.5.10.12 “NOP” Defined NOP OPCODE for QUERY REQUEST UPIU.
- 
10.5.11 “QUERY RESPONSE UPIU”, Added Device Information in byte 9 of QUERY RESPONSE UPIU.  Defined Query Response value for invalid Query Function field and OPCODE field combinations.
- 
New 10.5.11.14 “NOP”, Defined NOP OPCODE for QUERY RESPONSE UPIU.
- 
.3.2.4 “Inquiry Response Data”, Added the sentence: “The 4-byte PRODUCT REVISION LEVEL in the Inquiry Response Data shall identify the firmware version of the UFS device and shall be uniquely encoded for any firmware modification implemented by the UFS device vendor.”
- 
11.4.2 “UFS Supported Pages”, Defined default value and changeable fields for the following Mode Pages: Control Mode Page, Read-Write Error Recovery Mode Page, Caching Mode Page.
- 
12.4.6 “RPMB Operations”, Changed Command Set Type field value from 1h to 0h.
- 
13.1.3.1 “Partial initialization”, During device initialization is no longer required to send a sequence of NOP OUT UPIU: the host sends only one NOP OUT UPIU.
- 
13.1.3.3 “Initialization completion” , Added a table to clarify which are the valid UPIUs and SCSI commands for each initialization phase.
- 
13.2.3 “Logical Unit Configuration” Added the sentence: “Supported bLogicalBlockSize values are device specific, refer to the vendor datasheet for further information”. Added the sentence: “The Capacity Adjustment Factor value for Normal memory type is one.”
- 
13.4.4 “Background Operations Mode” Removed the requirement of having empty command queues for starting background operations. Added bBackgroundOpsTermLat (Background Operations Termination Latency) parameter in Device Descriptor. Defined URGENT_BKOPS = 0 if bBackgroundOpStatus = 1.
- 
13.4.7 “Data Reliability” Increased data reliability granularity from 512 bytes to logical block size. Defined RPMB data reliability granularity (bRPMB_ReadWriteSize × 256 bytes)
- 
13.4.12 “Data transfer rules related with RTT (Ready-to-Transfer)” Added the sentence: “RTT requests related to several write commands or from different logical units may be interleaved.”
- 
14.1.6.2 “Device Descriptor” bDeviceSubClass: reserved bit 2 for Unified Memory Extension standard. Changed bNumberLU manufacturer default value (MDV) from 01h to 00h. Added bBackgroundOpsTermLat parameter. Reserved bytes for Unified Memory Extension standard. Clarified wManufacturerID definition.
- 
14.1.6.3  “Configuration Descriptor” Removed bNumberLU (because this parameter is no longer configurable).
- 
14.1.6.5  “Unit Descriptor” bLUWriteProtect: reserved the value 03h for UFS Security Extension standard.
- 
14.2 “Flags”: Added fPermanentlyDisableFwUpdate (Permanently Disable Firmware Update) flag.
- 
14.3 “Attributes”: Changed bRefClkFreq manufacturer default value (MDV) from 00h to 01h. Several clarifications were added and editorial changes were implemented in addition to what  is summarized above.
This page intentionally left blank.
Standard Improvement Form JEDEC  JESD220G
The purpose of this form is to provide the Technical Committees of JEDEC with input from the industry regarding usage of the subject standard.  Individuals or companies are invited to submit comments to JEDEC.  All comments will be collected and dispersed to the appropriate committee(s). If you can provide input, please complete this form and return to: JEDEC Email: angies@jedec.org Attn: Publications Department 3103 10th Street North Suite 240S Arlington, VA  22201
1.  I recommend changes to the following: Requirement, clause number Test method number Clause number
The referenced clause number has proven to be: Unclear Too Rigid In Error Other
2.  Recommendations for correction:
3.  Other suggestions for document improvement:
Submitted by Name: Phone: Company: E-mail: Address: City/State/Zip: Date:
