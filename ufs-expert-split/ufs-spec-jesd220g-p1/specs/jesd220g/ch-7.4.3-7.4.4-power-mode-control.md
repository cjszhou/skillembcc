---
spec: JESD220G
spec_version: "UFS 4.1"
section: "7.4.3-7.4.4"
title: "7.4.3 Power Mode Control ... 7.4.4 Logical Unit Power Condition"
parent_sections: ["7 Reset, Power-Up And  Power-Down", "7.4 UFS Device Power Modes and LU Power Condition"]
pdf_pages: "74-77"
printed_pages: "54-57"
has_tables: true
figures: []
---

# 7.4.3 Power Mode Control

Table 7.10 defines a series of attributes used to control the active current levels and power modes.


**Table 7.10 — Attribute for Power Mode Control**
| Attribute Name | Size | Type | Description |
|---|---|---|---|
| bCurrentPowerMode | 1 byte | Read only | Current device Power Mode Status 00h: Idle power mode<br>10h: Pre-Active power mode<br>11h: Active power mode<br>20h: Pre-Sleep power mode<br>22h: UFS-Sleep power mode<br>30h: Pre-PowerDown power mode<br>33h: UFS-PowerDown power mode Others: Reserved |
| bActiveICCLevel | 1 byte | Read / Volatile | bActiveICCLevel defines the maximum current consumption allowed during Active mode.<br>00h: Lowest Active ICC level …<br>0Fh: Highest Active ICC level Others: Reserved Valid range from 00h to 0Fh. |

Table 7.11 shows the Device Descriptor parameters that specify the power mode and the Active ICC level after power on or reset. See 14.1.5.2 for details about device configuration.


**Table 7.11 — Device Descriptor Parameters**
| Parameter Name | Size | Description |
|---|---|---|
| bInitActiveICCLevel | 1 byte | Initial Active ICC Level bInitActiveICCLevel defines the bActiveICCLevelvalue after power on or reset. Valid range from 00h to 0Fh. |
| bInitPowerMode | 1 byte | Initial Power Mode bInitPowerMode defines the Power Mode after device initialization or hardware reset<br>00h: UFS-Sleep Mode<br>01h: Active Mode Others: Reserved |

Table 7.12 defines the parameters of the Power Parameters Descriptor. Each parameter is composed by sixteen elements, the size of each element is two bytes, and it is structured as shown in Table 7.13. Maximum peak current is defined as absolute maximum value not to be exceeded at all. The conditions under which wActiveICCLevelsVCC, wActiveICCLevelsVCCQ, and wActiveICCLevelsVCCQ2 are defined are:
- 
Maximum supported HS-GEAR mode with Rate B-series
- 
Maximum supported number of lanes enabled
- 
Worst case functional operation
- 
Worst case environmental parameters (temperature, … ) Each parameter of wActiveICCLevelsVCC, wActiveICCLevelsVCCQ, or wActiveICCLevelsVCCQ2 may have its own operating condition to reach to its maximum value.


**Table 7.12 — Power Parameters Descriptor Fields**
| Parameter Name | Size | Type | Description |
|---|---|---|---|
| wActiveICCLevelsVCC[15:0] | 32 bytes | Read Only | Active ICC Levels for VCC Maximum peak current consumed from VCC in each of the sixteen current consumption levels defined for the Active mode. |
| wActiveICCLevelsVCCQ [15:0] | 32 bytes | Read Only | Active ICC Levels for VCCQ Maximum peak current consumed from VCCQ in each of the sixteen current consumption levels defined for the Active mode. |
| wActiveICCLevelsVCCQ2 [15:0] | 32 bytes | Read Only | Active ICC Levels for VCCQ2 Maximum peak current consumed from VCCQ2 in each of the sixteen current consumption levels defined for the Active mode. |



**Table 7.13 — Format for Power Parameter Element**
| Field Name | Bit Range | Description |
|---|---|---|
| Unit | bit [15:14] | 00b:nA 01b:uA<br>10b:mA<br>11b: A |
| - | bit [13:12] | Reserved (00b) |
| Value | bit [11: 0] | The maximum current expected in each current consumption level |


#### 7.4.4 Logical Unit Power Condition

Each logical unit may be in active power condition and stopped power condition. See [SPC] and [SBC] for the definition of these two logical unit power conditions. All logical units shall be in the active power condition after power on or any type of reset event. Transition from active power condition to stopped power condition shall occur if the device server processes a START STOP UNIT command with the START bit set to zero and the POWER CONDITION field set to 0h. Transition from stopped power condition to active power condition shall occur if the device server processes a START STOP UNIT command with the START bit set to one and the POWER CONDITION field set to 0h. START STOP UNIT command to change the logical unit power condition should be issued only if the device is in Active power mode or Idle power mode. A request to move to the stopped power condition should be made only when the logical unit command queue is empty. A transition in the device power mode state shall not change the logical unit power condition. Table 7.14 defines the logical unit responses to SCSI commands  for various device power modes, assuming that the logical unit is in active power condition. See 7.4.1.11 for details about Device well known logical unit.


**Table 7.14 — Logical Unit Response to SCSI Command**
| Power Mode | COMMAND | STATUS | SENSE KEY | ASC, ASCQ |
|---|---|---|---|---|
| Pre-Active, Pre-Sleep, UFS-Sleep, Pre-PowerDown, UFS-PowerDown | Any | CHECK CONDITION | NOT READY | - |
| Pre-DeepSleep, UFS-DeepSleep | Device is not able to accept any command in this power mode |  |  |  |

If the logical unit is in the stopped power condition, then the device server shall
- 
provide pollable sense data with sense key set to NOT READY and the additional sense code set to LOGICAL UNIT NOT READY, INITIALIZING COMMAND REQUIRED;
- 
terminate each media access command or TEST UNIT READY command with CHECK CONDITION status with the sense key set to NOT READY and the additional sense code set to LOGICAL UNIT NOT READY, INITIALIZING COMMAND REQUIRED.
