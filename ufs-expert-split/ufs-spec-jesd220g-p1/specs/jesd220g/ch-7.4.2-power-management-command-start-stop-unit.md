---
spec: JESD220G
spec_version: "UFS 4.1"
section: "7.4.2"
title: "7.4.2 Power Management Command: START STOP UNIT"
parent_sections: ["7 Reset, Power-Up And  Power-Down", "7.4 UFS Device Power Modes and LU Power Condition"]
pdf_pages: "72-74"
printed_pages: "52-54"
has_tables: true
figures: []
---

# 7.4.2 Power Management Command: START STOP UNIT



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



**Table 7.7 — Pollable Sense Data for Each Power Modes**
| Power Mode | SENSE KEY | ASC, ASCQ |
|---|---|---|
| Pre-Active, Pre-Sleep, Pre-PowerDown | NO SENSE | LOGICAL UNIT TRANSITIONING TO ANOTHER POWER CONDITION |
| UFS-PowerDown, UFS-Sleep | NOT READY | LOGICAL UNIT NOT READY, INITIALIZING COMMAND REQUIRED |

When the START STOP UNIT command is sent to a logical unit, it can be used to enable or disable that logical unit, flush all cached logical blocks to the medium (for logical units that contain cache), or load or eject the medium.  When the START STOP UNIT command is sent to the UFS Device well-known logical unit (W-LUN = 50h), it can be used to select the device power mode.


**Table 7.8 — START STOP UNIT Command**
| Bit Byte | 7 | 6 | 5 | 4 | 3 | 2 | 1 |  | 0 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | OPERATION CODE (1Bh) |  |  |  |  |  |  |  |  |
| 1 | Reserved |  |  |  |  |  |  | IMMED |  |
| 2 | Reserved |  |  |  |  |  |  |  |  |
| 3 | Reserved |  |  |  | POWER CONDITION MODIFIER (Reserved = 0000b) |  |  |  |  |
| 4 | POWER CONDITION |  |  |  | Reserved | NO_FLUSH | LOEJ = 0b |  | START |
| 5 | CONTROL (00h) |  |  |  |  |  |  |  |  |

The POWER CONDITION field selects the desired mode.  If the command is sent to a logical unit other than the Device well known logical unit, the POWER CONDITION field may be ignored.


**Table 7.9 — START STOP UNIT Fields**
| IMMED | No Flush | Power Condition | Start | LUN or WLUN LUN Field in UPIU | Action |
|---|---|---|---|---|---|
| 0 | - | - | - | - | Response is sent after change is complete. |
| 1 | - | - | - | - | Response is sent immediately after command decode |
| - | 0 | - | - | - | Dynamic data should be flushed to non-volatile storage |
| - | 1 | - | - | - | No requirements regarding dynamic data |
| - | - | 0h | 0 | 00h to N-1 (1) 00h to N-1 (1) | Stop the designated LU. |
| - | - | 0h | 1 | 00h to N-1 (1) 00h to N-1 (1) | Start the designated LU. |
| - | - | 1h | 0 | 50h D0h | Cause a transition to the Active power mode |
| - | - | 2h | 0 | 50h D0h | Cause a transition to the UFS-Sleep power mode |
| - | - | 3h | 0 | 50h D0h | Cause a transition to the UFS-PowerDown power mode |
| - | - | 4h | 0 | 50h D0h | Cause a transition to the Pre-DeepSleep power mode |
| NOTE 1 The value of N is indicated by bMaxNumberLU parameter in the Geometry Descriptor. |  |  |  |  |  |

