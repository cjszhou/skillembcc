---
spec: JESD220G
spec_version: "UFS 4.1"
section: "E.5.3"
title: "E.5.3 Changes in Features Already Defined in UFS 2.0"
parent_sections: ["Annex E (Informative) Differences Between Revisions", "E.5 Changes between JESD220C and its Predecessor JESD220B (September 2013)"]
pdf_pages: "534-537"
printed_pages: "514-517"
has_tables: false
figures: []
---

# E.5.3 Changes in Features Already Defined in UFS 2.0

Changes for features already defined in the previous version of the standard are summarized in the following:
- 
3.2 “Terms and Definitions”, added: “application client”, “device server”; changed the definition for: “initiator device”, “target device”, “transaction”.
- 
3.3 “Keywords”, added “obsolete”.
- 
6.1 “UFS Signals” Table 6.1,  added reference to ESD specifications.
- 
6.3 “Power Supplies”, added figure for tPRUH, tPRUL and tPRUV.
- 
6.4 “Reference Clock”, clarified reference clock details and bRefClkFreq attribute setting.
- 
7.4.1.4 “UFS-Sleep Power Mode”, fixed sense key and additional sense code values for commands other than START STOP UNIT or REQUEST SENSE.
- 
7.4.1.5 “Pre-Sleep Power Mode”, fixed sense key value in pollable sense data.
- 
7.4.1.7 “Pre-PowerDownPower Mode”, fixed sense key value in pollable sense data.
- 
8.4 “HS Burst” removed 8.4.3 “Slew Rate Control”.
- 
8.6 “UFS PHY Attributes”, extended the ranges of the following capability attributes: TX_Min_STALL_NoConfig_Time_Capability, RX_Min_STALL_NoConfig_Time_Capability, RX_HS_G1_SYNC_LENGTH_Capability, RX_HS_G2_SYNC_LENGTH_Capability, RX_HS_G3_SYNC_LENGTH_Capability
- 
9.5 “UniPro/UFS Transport Protocol Address Mapping”, added Table 9.1 “UFS Port IDs”
- 
9.6.5 “UniPro Device Management Entity Transport Layer”, substituted Table 9.1 “DME Service Primitives” with a text.
- 
10.7.1 “COMMAND UPIU”, added Flags.CP bit and IID field.
- 
10.7.2 “RESPONSE UPIU”, added requirements for the termination of a command with Data-Out data transfer, added IID field.
- 
10.7.3 “DATA OUT UPIU”, added: IID field, the requirement that Data Segment area shall contain an integer number of logical blocks and an example for Data out transfer.
- 
10.7.4 “DATA IN UPIU”, added: IID field, the requirement that Data Segment area shall contain an integer number of logical blocks and an example for Data in transfer.
- 
10.7.5 “READY TO TRANSFER UPIU”, added: IID field, the requirement to request the transfer of an integer number of logical blocks and an example for READY TO TRANSFER UPIU sequence.
- 
10.7.6 “TASK MANAGEMENT REQUEST UPIU”, added IID field, clarified behavior if more than one task management request are received, added IID field in Task Management Input Parameters.
- 
10.7.7 “TASK MANAGEMENT RESPONSE UPIU”, added IID field, added requirements for the termination of a command with Data-Out data transfer.
- 
10.7.8.3 “Transaction Specific Fields”, indicated QUERY FUNCTION value for each opcode in Table 10.30.
- 
10.7.10 “REJECT UPIU”, added IID field.
- 
10.7.13 “Data out transfer rules”, in UFS 2.0 this sub-clause was in clause 13, while in UFS 2.1 it was moved in clause 10, figures were updated.
- 
10.8.5 “Well Known Logical Unit Defined in UFS”, added FORMAT UNIT command in the list of commands supported by the Device well known logical unit.
- 
10.9.8 “Task Management Function procedure calls”, added requirements for the termination of a command with Data-Out data transfer.
- 
11.3 “Universal Flash Storage SCSI Commands” changed WRITE BUFFER command support from optional to mandatory.
- 
11.3.2.4 “Inquiry Response Data”, specified the PERIPHERAL DEVICE TYPE value for well known logical unit (e.g., 1Eh).
- 
11.3.18 “FORMAT UNIT Command”, added description related to Device well known logical unit.
- 
11.3.28 “WRITE BUFFER Command”, added Field Firmware Update.
- 
11.4.2.1 “Control Mode Page”, changed EXTENDED SELF-TEST COMPLETION TIME field value from 0000h to device specific, BUSY TIMEOUT PERIOD field from changeable to not changeable, defined TST as not changeable.
- 
12.2.3.4 “Wipe Device”, added wipe device feature using Device well known logical.
- 
12.4.5.1 “CDB format of SECURITY PROTOCOL IN/OUT”, specified command response in case of invalid ALLOCATION LENGTH or TRANSFER LENGTH values.
- 
13.2.3 “Logical Unit Configuration”, added an example for dNumAllocUnits calculation, changed the recommendation for setting logical block size: in UFS 2.1 references dOptimalLogicalBlockSize instead of bOptimalWriteBlockSize or OptimalReadBlockSize.
- 
13.4.6 “Dynamic Device Capacity”, added Dynamic Capacity Resource Policy.
- 
13.4.12 “Queue Depth Definition”, new section which describes shared queue and per-logical unit queue implementations.
- 
14.1.4.2 “Device Descriptor”, changed bSecurityLU parameter value from “Device specific” to “01h”, changed wSpecVersion parameter value from “0200h” to “0210h”, added the following parameters: bUFSFeaturesSupport, bFFUTimeout, bQueueDepth, wDeviceVersion, bNumSecureWPArea, dPSAMaxDataSize, bPSAStateTimeout, iProductRevisionLevel.
- 
14.1.6.3 “Configuration Descriptor”, added three Configuration Descriptors and bConfDescContinue parameter.
- 
14.1.4.4 “Geometry Descriptor”, added the following parameters: bMaxNumberLU, bDynamicCapacityResourcePolicy, dOptimalLogicalBlockSize.
- 
14.1.4.5 “Unit Descriptor”, added bPSASensitive parameter.
- 
14.1.4.6 “RPMB Unit Descriptor”, added bPSASensitive parameter, changed bLUQueueDepth value from “00h” to “Device specific”.
- 
14.2 “Flags”, added fDeviceLifeSpanModeEn flag.
- 
14.3 “Attributes”, changed bActiveICCLevel access property from “Persistent” to “Volatile”, changed bRefClkFreq access property from “Write once” to “Persistent”, defined as obsolete the dCorrPrgBlkNum (IDN=11h), added bDeviceFFUStatus, bPSAState and dPSADataSize.
- 
Global o Removed the use of “embedded UFS”, “ UFS Card” o Reviewed the use of “initiator device”, “target device”, “UFS host”, “UFS device” o Added optional support for 32 logical units are related Configuration Descriptors
- 
14.1.3 “Accessing Descriptors and Device Configuration”
- 
14.1.6.3 “Configuration Descriptor” Several clarifications were added and editorial changes were implemented in addition to what is summarized in this annex.
E.6

### E.6 Changes between JESD220B and its Predecessor JESD220A (June 2012)

E.6.1

#### E.5.1 New Features or New Definitions

The following items were added
- 
HS-GEAR3 support (optional)
- 
Multi-lane support (two lanes, optional)
- 
New 6.5.1“HS Gear Rates”, Defined HS-BURST rates
- 
New 6.7 “Absolute Maximum DC Ratings”, Defined absolute maximum DC ratings for signal voltages, power supply voltages, and storage temperature.
- 
New 7.2 “Power up ramp”, Defined requirements for power up ramp.
- 
New 7.3 “Power off ramp”, Defined requirements power off ramp.
- 
Mode Page Policy VPD support (see 11.3.2.1 “VITAL PRODUCT DATA”)
- 
New 11.3.21 “SECURITY PROTOCOL IN Command”
- 
New 11.3.22 “SECURITY PROTOCOL OUT Command” E.6.2

#### E.5.2 Changes in Clause 2 “Normative Reference”

- 
M-PHYSM specification: from version 2.00.00 to version 3.0.
- 
Unified Protocol (UniProSM) specification: from version 1.41.00 to version 1.6. E.6.3

#### E.6.3 Changes in Features Already Defined in UFS 1.1

Changes for features already defined in the previous version of the standard are summarized in the following:
- 
4.1 “General Features”, Mandatory support for HS-GEAR2
- 
5.4.3 “MIPI UniPro Related Attributes”, DME_DDBL1_ManufacturerID and DME_DDBL1_DeviceClass, Used Attribute names defined in [MIPI-UniPro] and fixed Attribute ID value.
- 
5.5.1.1 “Client-Server Model”, Deleted the sentence: “Only one Task can be processed at a time within a Logical Unit. If a device contains multiple Logical Units, it could have the ability to process multiple Tasks simultaneously or concurrently if so designed.”.
- 
7.3.1 “EndPointReset”, Deleted the sentence “Note that if the device has already completed the initialization phase before receiving the EndPointReset, it is not required to set fDeviceInit to ‘1‘ and wait until the device clears it.”.
