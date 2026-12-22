---
spec: JESD220G
spec_version: "UFS 4.1"
section: "7.1.1-7.1.6"
title: "7.1.1 Power-on Reset ... 7.1.6 Summary of Resets and Device Behavior"
parent_sections: ["7 Reset, Power-Up And  Power-Down", "7.1 Reset"]
pdf_pages: "54-59"
printed_pages: "34-39"
has_tables: true
figures: ["7.1", "7.2", "7.3", "7.4", "7.5"]
---

# 7.1.1 Power-on Reset

A power-on reset is obtained switching the VCCQ, VCCQ2 and VCC power supplies off and back on. The UFS device shall have its own power-on detection circuitry which puts the UFS device and all the different layers of it into a defined state after the power-on.

![Figure 7.1 — Power-on Reset](images/fig-7-1.png)

**Figure 7.1 — Power-on Reset**


#### 7.1.2 Hardware Reset

A dedicated hardware reset signal is defined for the UFS device.

![Figure 7.2 — Hardware Reset](images/fig-7-2.png)

**Figure 7.2 — Hardware Reset**

Figure 7.3 shows the hardware reset AC timings.
RST_n

![Figure 7.3 — Reset AC timings](images/fig-7-3.png)

**Figure 7.3 — Reset AC timings**



**Table 7.1 — Reset timing parameters**
| Symbol | Comment | Min | Max | Unit |
|---|---|---|---|---|
| tRSTW | RST_n Pulse Width | 1 |  | µs |
| tRSTH | RST_n High Period (Interval) | 1 |  | µs |
| tRSTF | RST_n filter | 100 |  | ns |

The reset signal is active low.  The UFS device shall not detect 100 ns or less of positive or negative RST_n pulse. The UFS device shall detect more than or equal to 1us of positive or negative RST_n pulse width.

#### 7.1.3 EndPointReset

The EndPointReset feature is defined in the MIPI UniPro specification. Function call from Host Application Client to Host UniPro via DME_SAP:DME_ENDPOINTRESET.req = 1. Device Manager receives the EndPointReset function call from the device UniPro via DME_SAP and executes the EndPointReset function. A UFS device shall completely reset itself on reception of an EndPointReset: UFS Flags (except Power on reset UFS Flags), UFS Attributes (except Power on reset UFS Attributes), and UniPro attributes are reset to their default value and the UniPro link startup is initiated. The device may need to be configured again since attributes are reset to their default value. Further, downloading the boot code from the UFS device is optional, and is based on system-level conditions. A UFS Host should ignore the reception of an EndPointReset from a UFS device.

![Figure 7.4 — EndPointReset](images/fig-7-4.png)

**Figure 7.4 — EndPointReset**


#### 7.1.4 Logical Unit Reset

The Logical Unit Reset feature is defined in the SCSI Architectural Model [SAM]. This reset is triggered via the SCSI Task Management features described in 10.9.8.4. LU reset (LU 0, ... , Maximum LU specified by bMaxNumberLU): Function Call from Host Application Client to Host UTP via UTP_TM_SAP: Task management LOGICAL UNIT RESET (IN ( I_T_L Nexus )). LU Task manager shall receive the function call from device UTP via UTP_TM_SAP and executes the LU reset function. NOTE The Logical Unit Reset does not set the device parameters to their default value, therefore it is not recommended to use Logical Unit Reset to prepare the UFS device for a system boot.

![Figure 7.5 — Logical Unit Reset](images/fig-7-5.png)

**Figure 7.5 — Logical Unit Reset**


#### 7.1.5 Host UniPro Warm Reset

A UniPro Warm Reset event in the host is an indirect cause for a UFS device reset . See [MIPI-UniPro] for details. The Host System resets its own UniPro stack: the host's UniPro stack reset activity is signaled to the UFS Device's UniPro stack via the DME_LINKLOST.ind message. In case the UFS device receives such DME_LINKLOST.ind message from the host system, it shall start process of re-initializing its own UniPro stack. In addition all UFS device level activity shall be aborted, task queue lists in all logical units shall be cleared and UFS power mode shall return to UFS-Sleep power mode or Active power mode depending on bInitPowerMode.

#### 7.1.6 Summary of Resets and Device Behavior

Table 7.2 and Table 7.3 summarize the different types of reset and the UFS device behavior related to them.


**Table 7.2 — Reset States**
| Reset Type | Initiator Device | Current Power Mode | Power Mode after Reset |  | Boot Process(2) |
|---|---|---|---|---|---|
|  |  |  | bInitPowerMode = 00h | bInitPowerMode = 01h |  |
| Power-on | Host | Any | UFS-Sleep (1) | Active | Enabled |
| HW Reset | Host | Any | UFS-Sleep (1) | Active | Enabled |
| EndPointReset | Host | Any | UFS-Sleep (1) | Active | Enabled |
| LU Reset | Host | Active or Idle | Maintain the current power mode | Maintain the current power mode | Disabled |
| Host UniPro Warm Reset | Host | Any | UFS-Sleep (1) | Active | Enabled |
| NOTE 1 At the end of the device initialization, the power mode transitions from Active to Pre-Sleep and then UFS-Sleep (after an implementation specific time). NOTE 2 The column “Boot process” shows after which type of reset the system can execute the boot process as described in 13.1, UFS Boot. The boot process is enabled if the reset event restores the UFS device to the default state: all parameters are set to the default value, queue are empty, etc. |  |  |  |  |  |



**Table 7.3 — UniPro Attributes, UFS Attributes and UFS Flags reset**
| Reset Type | UniPro Stack and Attributes | Volatile and Set Only Attributes and Flags (1) | Power on reset Attributes and Flags (1) | Logical Unit Queue |
|---|---|---|---|---|
| Power-on | Reset | Reset | Reset | Reset (all logical units) |
| HW Reset | Reset | Reset | Reset | Reset (all logical units) |
| EndPointReset | Reset | Reset | Not affected | Reset (all logical units) |
| LU Reset | Not affected | Not affected | Not affected | Reset (addressed logical unit) |
| Host UniPro Warm Reset | Reset | Reset | No affected | Reset (all logical units) |
| NOTE 1 See Table 14.25 and Table 14.27 for the definition of Flags and Attributes write access properties. NOTE 2 Values of Attributes and Flags with “Write once” or “Persistent” access property are kept after power cycle or any type of reset event. |  |  |  |  |

