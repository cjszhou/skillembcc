---
spec: JESD220G
spec_version: "UFS 4.1"
section: "7.4.1"
title: "7.4.1 Device Power Modes"
parent_sections: ["7 Reset, Power-Up And  Power-Down", "7.4 UFS Device Power Modes and LU Power Condition"]
pdf_pages: "61-72"
printed_pages: "41-52"
has_tables: true
figures: ["7.8"]
---

# 7.4.1 Device Power Modes

The device supports multiple power modes, which are controlled by the START STOP UNIT command and some attributes.  The device power mode is independent of the bus state of the upstream or downstream links, which are controlled independently. In order to minimize power consumption in a variety of operating environments, UFS devices support five basic power modes.  One where the device is working, one where it is awaiting the next instruction, one where it has been put to sleep until the host wants it to awake, one where it has been put to deep sleep for the lowest power consumption, and a final mode where it can be turned off completely.  These five power modes cover the need for the host to control the power consumed by the device, while still maintaining appropriate responsiveness from the device. There are also four transitional modes needed to facilitate the change from one mode to the next. While in active mode processing instructions, there are several possible power scenarios.  UFS devices may be expected to be battery powered.  However, they may be plugged directly into a power source to recharge those batteries.  During those times, a larger current may be available, and large amounts of data may be processed at the same time. There is also the possibility that the device is attached to a mobile device with a failing battery, in which case minimal power consumption is a requirement.  Finally, there is the possibility that the host would know nothing of the device with which it is paired, and the device would need to be configured to operate within the host’s current requirements. In order to support these varied scenarios, UFS supports up to sixteen active configurations, each with its own current profile.  The host may choose from either pre-defined or user-defined current profiles to deliver the highest performance possible.  The following nine power modes are defined: Active, Idle, Pre-Active, UFS-Sleep, Pre-Sleep, UFS-DeepSleep, Pre-DeepSleep, UFS-PowerDown, Pre-PowerDown. The details of the system are described in the following sub-clauses.

##### 7.4.1.1 Active Power Mode

In the Active power mode, the device is responding to a command or performing a background operation. In general, the M-PHY® interface may be in either STALL or HS-BURST state (if in high-speed operation), or SLEEP or PWM-BURST (if in low-speed operation). The maximum power consumption in Active is determined by the bActiveICCLevel attribute, and there are sixteen different current consumption levels. The maximum current consumption associated with each level for the three power supplies is described in the Power Parameters Descriptor by:
- 
wActiveICCLevelsVCC[15:0] parameter for VCC,
- 
wActiveICCLevelsVCCQ[15:0] parameter for VCCQ,
- 
wActiveICCLevelsVCCQ2[15:0] parameter for VCCQ2. For example, when the bActiveICCLevel attribute is set to N, the maximum current consumed on VCC is specified by wActiveICCLevelsVCC[N], the maximum current consumed on VCCQ is specified by wActiveICCLevelsVCCQ[N], and the maximum current consumed on VCCQ2 is specified by wActiveICCLevelsVCCQ2[N]. The assumption is that the current consumption levels are ordered in terms of performance: that is, that level 0 is lower performance than level 1, which is lower than level 2, and so on until level 15 which corresponds to the highest performance.  The host may then read current consumption values associated with each level in the Power Parameters descriptor, and choose the highest performance levels which fits within its current limitations on each power supply. Valid values for the bActiveICCLevel are from “00h” to “0Fh”, other values are reserved and should not be set. A request to set to bActiveICCLevel should be made only when there is no outstanding operation, i.e., queue of all logical units is empty. If a request to set to bActiveICCLevel is raised when any queue is not empty, then device may be terminated with Query Response field set to “General Failure”. UFS devices should primarily use settings of “06h” and “0Ch”, for normal (battery) and high (plugged in) power operating modes.  See vendor datasheet for the maximum current consumption of those two Active ICC levels and the maximum current consumption of the UFS-Sleep power mode, the UFS DeepSleep power mode, and the UFS-PowerDown power mode. The bInitActiveICCLevel parameter in the Device Descriptor allows the user to configure the Active ICC level after power on or reset. The bInitPowerMode parameter in the Device Descriptor defines the power mode to which the device shall transition to after completing the initialization phase (fDeviceInit cleared to zero). Active power mode may be entered from the Powered On power mode or the Pre-Active power mode after the completion of all setup necessary to handle commands. The following power mode may be: Idle, Pre-Sleep, Pre-DeepSleep, or Pre-PowerDown. All supported commands are available in Active Mode.

##### 7.4.1.2 Idle Power Mode

The Idle power mode is reached when the device is not executing any operation. In general, the M-PHY ® interface may be in STALL, SLEEP or HIBERN8 state.  If background operations are continuing, the device should be considered Active power mode. This mode may only be entered from an Active power mode, and the following state is always the Active power mode.  The receipt of any command will transition the device into Active power mode.

##### 7.4.1.3 Pre-Active Power Mode

The Pre-Active power mode is a transitional mode associated with Active power mode.  The power consumed shall be no more than that consumed in Active power mode.  The device shall remain in this power mode until all of the preparation needed to accept commands has been completed. Pre-Active power mode may be entered from Pre-Sleep, UFS-Sleep, Pre-PowerDown, or UFS-PowerDown power modes. The following power mode is the Active power mode. While in Pre-Active power mode: a) the Device well known logical unit may successfully complete only: START STOP UNIT command and REQUEST SENSE command; other commands may be terminated with CHECK CONDITION status, with the sense key set to NOT READY, with the additional sense code set to LOGICAL UNIT IS IN PROCESS OF BECOMING READY, see 7.4.1.11 for further details; b) a REQUEST SENSE command shall terminated with GOOD status and provide pollable sense data with the sense key set to NO SENSE, and the additional sense code set to LOGICAL UNIT TRANSITIONING TO ANOTHER POWER CONDITION.

##### 7.4.1.4 UFS-Sleep Power Mode

The UFS-Sleep power mode allows to reduce considerably the power consumption of the device. VCC power supply may be turned off in this power mode.The UFS-Sleep power mode is entered from Pre- Sleep power mode. While in UFS-Sleep power mode: a) the Device well known logical unit may successfully complete only: START STOP UNIT command and REQUEST SENSE command; other commands may be terminated with CHECK CONDITION status, with the sense key set to NOT READY and the additional sense code set to LOGICAL UNIT NOT READY, INITIALIZING COMMAND REQUIRED, see 7.4.1.11 for further details; b) a REQUEST SENSE command shall be terminated with GOOD status and provide pollable sense data with the sense key set to NOT READY and the additional sense code set to LOGICAL UNIT NOT READY, INITIALIZING COMMAND REQUIRED. In general, the M-PHY® interface may be in STALL, SLEEP or HIBERN8 state, but it is recommended for the host to put the link in HIBERN8 state to lower power consumption. VCC power supply should be restored before issuing START STOP UNIT command to request transition to Active, UFS-DeepSleep, or UFS-PowerDown power mode.

##### 7.4.1.5 Pre-Sleep Power Mode

The Pre-Sleep power mode is a transitional mode associated with UFS-Sleep entry.  The power consumed shall be no more than that consumed in Active power mode.  Pre-Sleep may be entered from Active power mode. The device shall automatically advance to UFS-Sleep power mode once any outstanding operations and management activities have been completed. The device shall transition from Pre-Sleep power mode to Pre-Active power mode if START STOP UNIT command with POWER CONDITION = 1h is received. While in Pre-Sleep power mode: a) the Device well known logical unit may successfully complete only: START STOP UNIT command, REQUEST SENSE command and task management functions; other commands may be terminated with CHECK CONDITION status, with the sense key set to ILLEGAL REQUEST, see 7.4.1.11 for further details; b) a REQUEST SENSE command shall be terminated with GOOD status and provide pollable sense data with the sense key set to NO SENSE and the additional sense code set to LOGICAL UNIT TRANSITIONING TO ANOTHER POWER CONDITION.

##### 7.4.1.6 UFS-DeepSleep Power Mode

The UFS-DeepSleep power mode is used to achieve the lowest power consumption of the device. VCC power supply may be turned off in this power mode. The UFS-DeepSleep power mode is entered from Pre-DeepSleep power mode. While in UFS-DeepSleep power mode, the Device does not respond to any host commands. The M-PHY® interface may be put in UNPOWERED state by the UFS device to minimize the power consumption. Host is expected to request the transition to UFS-DeepSleep power mode only when there is no pending task request or task management request. No further commands are accepted in Pre-DeepSleep power mode and UFS-DeepSleep power mode. Also IMMED bit shall be set to zero for the START STOP UNIT command requesting transition to UFS-DeepSleep power mode. Device responds to START STOP UNIT command when the device is ready to transition from Pre-DeepSleep power mode to UFS-DeepSleep power mode. Transition to UFS-DeepSleep power mode occurs when the device link has entered HIBERN8 state. The only way to exit from this power mode is using a hardware reset or a power cycle. Host is expected to wake up the device by using a hardware reset or a power cycle after receiving response to START STOP UNIT command because UFS device may be performing management activies in Pre-DeepSleep power mode. After a hardware reset or a power cycle, UFS power mode shall return to UFS-Sleep power mode or Active power mode depending on bInitPowerMode.

##### 7.4.1.7 Pre-DeepSleep Power Mode

The Pre-DeepSleep power mode is a transitional mode associated with UFS-DeepSleep entry. The power consumed shall be no more than that consumed in Active power mode. Pre-DeepSleep may be entered from Active or UFS-Sleep power mode. The device sends the response with GOOD status to START STOP UNIT command with the POWER CONDITION field set to 4h after any outstanding operations and management activities have been completed. Then the device waits for HIBERN8 state transition. The host is expected to put the link in HIBERN8 state after receiving the response to the  START STOP UNIT command. The device shall transit to UFS-DeepSleep power mode after HIBERN8 state transition is completed. While in Pre-DeepSleep power mode, the Device does not respond to any host commands.

##### 7.4.1.8 UFS-PowerDown Power Mode

The UFS-PowerDown power mode should be used prior to completely powering off the UFS memory device. All volatile data may be lost, and VCC or all power supplies can be removed. This mode is automatically entered from the Pre-PowerDown power mode, at the completion of the power mode transition. While in UFS-PowerDown power mode: a) the Device well known logical unit may successfully complete only: START STOP UNIT command and REQUEST SENSE command; other commands may be terminated with CHECK CONDITION status, with the sense key set to NOT READY and the additional sense code set to LOGICAL UNIT NOT READY, INITIALIZING COMMAND REQUIRED, see 7.4.1.11 for further details; b) a REQUEST SENSE command shall be terminated with GOOD status and provide pollable sense data with the sense key set to NOT READY, and the additional sense code set to LOGICAL UNIT NOT READY, INITIALIZING COMMAND REQUIRED.

##### 7.4.1.9 Pre-PowerDown Power Mode

The Pre-PowerDown power mode is a transitional mode associated with UFS-PowerDown entry. The power consumed shall be no more than that consumed in Active power mode. Pre-PowerDown may be entered from Active or UFS-Sleep power mode. The device shall automatically advance to UFS-PowerDown power mode once any outstanding operations and management activities have been completed. The device shall transition to Pre-Active mode if START STOP UNIT command with POWER CONDITION field set to 1h is issued. The following power mode may be UFS-PowerDown or Pre-Active power mode. While in Pre-PowerDown power mode: a) the Device well known logical unit may successfully complete only: START STOP UNIT command, REQUEST SENSE command and task management functions; other commands may be terminated with CHECK CONDITION status, with the sense key set to ILLEGAL REQUEST, see 7.4.1.11 for further details; b) a REQUEST SENSE command shall be terminated with GOOD status and provide pollable sense data with the sense key set to NO SENSE and the additional sense code set to LOGICAL UNIT TRANSITIONING TO ANOTHER POWER CONDITION.
(1) This transition may occur only if the SSU command that caused the transition to Pre-Sleep had IMMED set to one. (2) This transition may occur only if the SSU command that caused the transition to Pre-PowerDown had IMMED set to one. (3) This automatic transition shall occur at the end of device initialization if bInitPowerMode = 00h. (4) The only way to exit from UFS-DeepSleep power mode is using a hardware reset or a power cycle.

![Figure 7.8 — Power Mode State Machine](images/fig-7-8.png)

**Figure 7.8 — Power Mode State Machine**


###### 7.4.1.10.1 Transitions from Powered On Power Mode

The device shall enter in Powered On when: the power supplies are applied, after hardware reset, EndPointReset or Host UniPro Warm Reset. Transition from Powered_On to Active This transition shall occur when the device is ready to begin power on initialization.

###### 7.4.1.10.2 Transitions from Pre‐Active Power Mode

Transition from Pre-Active to Active This transition shall occur when the device meets the requirements for being in Active power mode.

###### 7.4.1.10.3 Transitions from Active Power Mode

Transition from Active to Idle This transition may occur when the device completes any ongoing operations. Transition from Active to Pre-Sleep This transition shall occur
- 
at the end of the device initialization and if the bInitPowerMode parameter is set to "00h”, or
- 
if the device server processes a START STOP UNIT command with the POWER CONDITION field set to 2h. Transition from Active to Pre-DeepSleep This transition shall occur if the device server processes a START STOP UNIT command with the POWER CONDITION field set to 4h. Transition from Active to Pre-PowerDown This transition shall occur if the device server processes a START STOP UNIT command with the POWER CONDITION field set to 3h.

###### 7.4.1.10.4 Transitions from Idle Power Mode

Transition from Idle to Active This transition shall occur if the device processes a request that requires to be in Active power mode.

###### 7.4.1.10.5 Transitions from Pre‐Sleep Power Mode

Transition from Pre-Sleep to Pre-Active This transition shall occur if the START STOP UNIT command that caused the transition to Pre-Sleep power mode had IMMED set to one, and when the device server processes a START STOP UNIT command with the POWER CONDITION field set to 1h. Transition from Pre-Sleep to Sleep This transition shall occur when the device meets the requirements for being in Sleep power mode.

###### 7.4.1.10.6 Transitions from UFS‐Sleep Power Mode

Transition from UFS-Sleep to Pre-Active This transition shall occur if the device server processes a START STOP UNIT command with the POWER CONDITION field set to 1h. Transition from UFS-Sleep to Pre-DeepSleep This transition shall occur if the device server processes a START STOP UNIT command with the POWER CONDITION field set to 4h. Transition from UFS-Sleep to Pre-PowerDown This transition shall occur if the device server processes a START STOP UNIT command with the POWER CONDITION field set to 3h.

###### 7.4.1.10.7 Transitions from Pre-DeepSleep Power Mode

Transition from Pre-DeepSleep to UFS-DeepSleep This transition shall occur if the device link has entered HIBERN8 state.

###### 7.4.1.10.8 Transitions from UFS-DeepSleep Power Mode

Transition from UFS-DeepSleep to Power On This transition shall occur if hardware reset or power cycle occurs.

###### 7.4.1.10.9 Transitions from Pre‐PowerDown Power Mode

Transition from Pre-PowerDown to Pre-Active This transition shall occur if the START STOP UNIT command that caused the transition to Pre- PowerDown power mode had IMMED set to one, and when the device server processes a START STOP UNIT command with the POWER CONDITION field set to 1h. Transition from Pre-PowerDown to UFS-PowerDown This transition shall occur when the device meets the requirements for being in UFS-PowerDown power mode.

###### 7.4.1.10.10 Transitions from UFS‐PowerDown Power Mode

Transition from UFS-PowerDown to Pre-Active This transition shall occur if the device server processes a START STOP UNIT command with the POWER CONDITION field set to 1h.

###### 7.4.1.10.11 SCSI Command and UPIU Transactions

The current power mode may be retrieved reading the bCurrentPowerMode attribute. bCurrentPowerMode is the only attribute the device is required to return in any power mode, with exception that device is not required to return any attribute in UFS-DeepSleep and Pre-DeepSleep power mode. If the device is not in Active power mode or Idle power mode, a QUERY REQUEST UPIU to access descriptors, flags, or attributes other than bCurrentPowerMode may fail. By setting the IMMED bit to one during the START STOP UNIT command, the device can be instructed to respond at the entrance to the transitional mode, once the command is received. The effects of concurrent power mode changes requested by START STOP UNIT commands with the IMMED bit set to one are vendor specific. A START STOP UNIT command with the IMMED bit set to zero causing a transition to Active, UFS- Sleep,  or UFS-PowerDown power modes shall not complete with GOOD status until the device reaches the power mode specified by the command. A START STOP UNIT command with the IMMED bit set to zero causing a transition to UFS-DeepSleep power mode shall not complete with GOOD status until the device is ready to transition from Pre-DeepSleep power mode to UFS-DeepSleep power mode. The IMMED bit shall be set to zero for the START STOP UNIT command requesting transition to UFS- DeepSleep power mode, otherwise the command shall be terminated with CHECK CONDITION status with the sense key set to ILLEGAL REQUEST. Table 7.4 summarizes which SCSI commands and UPIU transactions are allowed for each power mode.


**Table 7.4 — Allowed SCSI Commands and UPIU for Each Power Mode**
| Power Mode | SCSI Commands |  | UPIU Transactions |
|---|---|---|---|
|  | Device well known logical unit | Other logical units |  |
| Active | Any commands | Any commands | Any UPIU |
| Idle | Any commands | Any commands | Any UPIU |
| Pre-Active | START STOP UNIT, REQUEST SENSE | No command | COMMAND UPIU, RESPONSE UPIU, REJECT UPIU, DATA IN UPIU, QUERY REQUEST UPIU, QUERY RESPONSE UPIU |
| UFS-Sleep | START STOP UNIT, REQUEST SENSE | No command | COMMAND UPIU, RESPONSE UPIU, REJECT UPIU, DATA IN UPIU, QUERY REQUEST UPIU, QUERY RESPONSE UPIU |
| Pre-Sleep | START STOP UNIT, REQUEST SENSE | No command Task Managem. Fun. | Any UPIU |
| UFS-DeepSleep | None | None | None |
| Pre-DeepSleep | None | None | None |
| UFS-PowerDown | START STOP UNIT, REQUEST SENSE | No command | COMMAND UPIU, RESPONSE UPIU, REJECT UPIU, DATA IN UPIU, QUERY REQUEST UPIU, QUERY RESPONSE UPIU |
| Pre-PowerDown | START STOP UNIT, REQUEST SENSE | No command Task Managem. Fun. | Any UPIU |


##### 7.4.1.11 Responses to SCSI Commands

Table 7.5 defines the Device well known logical unit response to a START STOP UNIT command for a given power mode. It is assumed that the IMMED bit in START STOP UNIT commands is set to zero.


**Table 7.5 — Device Well Known Logical Unit Responses to SSU Command**
| Current Power Mode | PC | STATUS | SENSE KEY | ASC, ASCQ |
|---|---|---|---|---|
| Pre-Active | 1h | GOOD (1) | - | - |
|  | Others | CHECK CONDITION | NOT READY | LOGICAL UNIT NOT READY, START STOP UNIT COMMAND IN PROGRESS |
| Active | 1h, 2h, 3h, 4h | GOOD (1) | - | - |
|  | Others | CHECK CONDITION | ILLEGAL REQUEST | INVALID FIELD IN CDB |
| Pre-Sleep | 2h | GOOD (1) | - | - |
|  | Others | CHECK CONDITION | NOT READY | LOGICAL UNIT NOT READY, START STOP UNIT COMMAND IN PROGRESS |
| UFS-Sleep | 1h, 2h, 3h, 4h | GOOD (1) | - | - |
|  | Others | CHECK CONDITION | ILLEGAL REQUEST | INVALID FIELD IN CDB |
| Pre-DeepSleep | Device is not able to accept START STOP UNIT command in this power mode |  |  |  |
| UFS-DeepSleep | Device is not able to accept START STOP UNIT command in this power mode |  |  |  |
| Pre-PowerDown | 3h | GOOD (1) | - | - |
|  | Others | CHECK CONDITION | NOT READY | LOGICAL UNIT NOT READY, START STOP UNIT COMMAND IN PROGRESS |
| UFS-PowerDown | 1h, 3h | GOOD (1) | - | - |
|  | Others | CHECK CONDITION | ILLEGAL REQUEST | INVALID FIELD IN CDB |
| NOTE 1 The START STOP UNIT command may not terminate with GOOD status for condition not due to CDB content. |  |  |  |  |

Table 7.6 summarizes the response that the Device well known logical unit may provide to a command other than START STOP UNIT for various device power modes.


**Table 7.6 — Device Well Known Logical Unit Responses to Commands Other Than SSU**
| Power Mode | Command | STATUS | SENSE KEY | ASC, ASCQ |
|---|---|---|---|---|
| Pre-Active | REQUEST SENSE | GOOD (1) | - | - |
|  | Others (1) | CHECK CONDITION | NOT READY | LOGICAL UNIT IS IN PROCESS OF BECOMING READY |
| Pre-Sleep, Pre-PowerDown. | REQUEST SENSE | GOOD (1) | - | - |
|  | Others (1) | CHECK CONDITION | ILLEGAL REQUEST | - |
| UFS-Sleep, UFS-PowerDown | REQUEST SENSE | GOOD (1) | - | - |
|  | Others (1) | CHECK CONDITION | NOT READY | LOGICAL UNIT NOT READY, INITIALIZING COMMAND REQUIRED |
| Pre-DeepSleep, UFS-DeepSleep | Device is not able to accept any command in this power mode |  |  |  |
| NOTE 1 Rows identified with “Others” define Device well known logical unit response to command other than START STOP UNIT command and REQUEST SENSE command. |  |  |  |  |

Table 7.7 defines the pollable sense data for various device power modes.


**Table 7.7 — Pollable Sense Data for Each Power Modes**
| Power Mode | SENSE KEY | ASC, ASCQ |
|---|---|---|
| Pre-Active, Pre-Sleep, Pre-PowerDown | NO SENSE | LOGICAL UNIT TRANSITIONING TO ANOTHER POWER CONDITION |
| UFS-PowerDown, UFS-Sleep | NOT READY | LOGICAL UNIT NOT READY, INITIALIZING COMMAND REQUIRED |

