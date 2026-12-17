---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.2.1-5.2.5"
title: "5.2.1 Offset 00h: CAP – Controller Capabilities ... 5.2.5 Offset 10h: HCPID – Host Controller Identification Descriptor – Product ID"
parent_sections: ["5 UFS Host Controller Register Interface", "5.2 Host Controller Capabilities Registers"]
pdf_pages: "31-36"
printed_pages: "21-26"
has_tables: true
figures: []
---

# 5.2.1 Offset 00h: CAP – Controller Capabilities


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31 | RO | Impl Spec | Event Specific Interrupt support (ESI): When set, Controller supports Event Specific Interrupt topology, in addition to traditional interrupt scheme. |
| 30 | RO | Impl Spec | Indicates that Host controller can MultiQueue Support (MCQS): support Multiple Queues. •<br>0h: no support for MCQ •<br>1h: support for MCQ |
| 29 | RO | Impl Spec | Legacy Single DoorBell Support (LSDBS): Indicates the host controller support for legacy single doorbell mode with UTP Transfer Request List Base Address located at 0x50h & its doorbell registers located at 0x58h. Legacy single doorbell mode allow the re-use of legacy SW. •<br>0h: legacy single doorbell support is available •<br>1h: indicate that legacy single doorbell support have been removed |
| 28 | RO | Impl Spec | Indicates whether the host controller supports Crypto Support (CS): cryptographic operations. • 0 – Host controller does not support cryptographic operations. • 1 – Host controller supports cryptographic operations. |
| 27 | RO |  | Reserved for Unified Memory Extension |
| 26 | RO | Impl Spec | UIC DME_TEST_MODE command supported (UICDMETMS): Indicates whether the host controller supports the UniPro DME_TEST_MODE.req SAP primitive. |
| 25 | RO | Impl Spec | Out of order data delivery supported (OODDS): Indicates whether the host controller supports out of order data delivery for UTP data transfer. When set to ‘1’, the host controller shall support of out of order data delivery from the target device. When set to ‘0’, the host controller will not support out of order data delivery from the target device. When OODDS is set to 1, Host Controller may fetch next PRDT Entry using Hint fields provided in previous DATA IN UPIU or RTT UPIU. When the current DATA IN UPIU or RTT UPIU does not match the previously cached Hint information, the host shall follow the information in the current DATA IN UPIU or RTT UPIU. Previously cached Hint information may be used for later DATA IN UPIU or RTT UPIU. |
| 24 | RO | Impl Spec | Indicates whether the host 64-bit addressing supported (64AS): controller can access 64-bit data structures. When set to ‘1’, the host controller shall make the 32-bit upper bits of the UTP Transfer Request List Base Address Upper 32-bit and UTP Task Management Request List Base Address upper 32-bit, the PRD Base, and each PRD entry read/write. When cleared to ‘0’, these are read-only and treated as ‘0’ by the host controller. |
| 23 | RO | Impl Spec | Indicates whether the host Auto-Hibernation Support (AUTOH8): controller supports auto-hibernation. • 0 – Host controller does not support auto-hibernation • 1 – Host controller supports auto-hibernation. |
| 22 | RO | Impl Spec | Indicates whether EHS Length in UTRD Supported (EHSLUTRDS): the host controller supports EHS Length field in UTRD. • 0 – Host controller takes EHS length from CMD UPIU, and SW driver use EHS Length field in CMD UPIU. • 1 – HW controller takes EHS length from UTRD, and SW driver use EHS Length field in UTRD. NOTE Recommend Host controllers move to taking EHS length from UTRD, and in UFS-5, it will be mandatory. |
| 21:19 | RO | 0h | Reserved |
| 18:16 | RO | Impl Spec | 0’s Number of UTP Task Management Request Slots (NUTMRS): based value indicating the number of slots provided by the UTP Task Management Request List. A minimum of 1 and maximum of 8 slots may be supported. 0’s based value<br>0: 1 slot<br>1: 2 slots …<br>7: 8 slots |
| 15:08 | RO | Impl Spec | Number of outstanding READY TO TRANSFER (RTT) requests supported (NORTT): Indicates the maximum number of outstanding RTTs which are supported by the host controller.’0’ based value indication the maximum number of RTTs that can be outstanding on the host at a particular instance. A minimum of 2 RTTs shall be supported and maximum is implementation specific. |
| 07:00 | RO | Impl Spec | Number of UTP Transfer Request Slots (NUTRS): For Legacy Single Doorbell mode, this indicates the number of slots provided by the UTP Transfer Request List. A minimum of 1 and maximum of 32 slots may be supported. For MCQ mode, this field specifies how many active transfer tasks the Host HW controller is capable of managing in parallel. The minimum of 1 and maximum of 256 slots may be supported. 0’s based value<br>0: 1 slot<br>1: 2 slots …<br>255: 256 slots |


#### 5.2.2 Offset 04h: MCQCAP – Multi-Circular Queue Capability Register

This register indicates the capability of Multi-Circular Queue for the host controller. Relevant only when CAP.MCQS is set.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:24 | RO | Impl Specific | MaxInterruptAggregationGroup(MIAG): Maximum total number of interrupt Aggregation groups. In this version of standard, the value of MIAG shall not exceed 32. |
| 23:16 | RO | Impl Spec | Queue Configuration Pointer (QCFGPTR): An offset pointer to the base of the SQ/CQ Configuration Array, in 512B units. This offset points to SQATTR0 register. Value shall be selected to ensure SQ/CQ configuration array does not overlap with x-CRYPTOCFG. ADDR (SQATTR0) = UFS_HCI_BASE + QCFGPTR*200h |
| 15:11 | RO | 0h | Reserved |
| 10 | RO | Impl Specific | Extended IID Support (EIS): When set, controller supports 8 bit IID, consisting of {4-bit EXT_IID, 4-bit IID} |
| 09 | RO | 1h | When set, Round Robin priority arbitration support (RRP): Controller supports simple round robin Arbitration Scheme |
| 08 | RO | Impl Spec | When set, Controller Strict priority arbitration support (SP): supports Strict priority Arbitration Scheme |
| 07:00 | RO | Impl Spec 0 ≤ Value ≤ 31 | Maximum number of Maximum number of Queues (MAXQ): Queues this controller can support. In this version of specification, maximum value is 31. NOTE To support 1:1 topology, the Host HW controller must support HW resources for MAXQ number of Completion Queues too. Host SW may use less number of completion queues for N:1 topology..: 1 Queue.<br>0: 1 Queue<br>1: 2 Queues …<br>31: 32 Queues 32-255 : reserved |


#### 5.2.3 Offset 08h: VER – UFS Version

This register indicates the major version, minor version and version suffix of the UFSHCI standard that the controller implementation supports.  The lower two bytes represent the major version number, minor version number and the version suffix.  Example:  Version 3.12 would be represented as 0000_0312h.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:16 | RO | 0000h | Reserved |
| 15:08 | RO | Impl Spec | Major Version Number (MJR): Major version in BCD format. |
| 07:04 | RO | Impl Spec | Minor Version Number (MNR): Minor version in BCD format. |
| 03:00 | RO | Impl Spec | Version Suffix (VS): Version suffix in BCD format |


#### 5.2.4 Offset 0Ch: EXT_CAP – Extended Controller Capabilities


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:16 | RO | 0h | Reserved |
| 15:00 | RO | Impl Spec | wHostHintCacheSize: This field specifies the maximum total number of hints for 4kB data units in the host Hint Cache This formula gives the total possible hints for the controller: 32 x 2^wHostHintCacheSize. For example, if wHostHintCacheSize = 2, the maximum total number of outstanding Hint Data Count fields is 128 units, with each unit capable of containing a hint for 4kB of data to be transferred. If the device sends more hints than indicated by wHostHintCacheSize, the host may replace one of the outstanding hints with the newly received hint within its capacity. |


#### 5.2.5 Offset 10h: HCPID – Host Controller Identification Descriptor – Product ID

This register indicates the product identification information for host controller.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:00 | RO | Impl spec | Product ID (PID): Product ID that host controller manufacturer assigns for the host controller. This is vendor specific. |

