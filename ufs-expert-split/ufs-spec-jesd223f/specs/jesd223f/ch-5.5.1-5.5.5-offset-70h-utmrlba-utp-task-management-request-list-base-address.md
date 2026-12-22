---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.5.1-5.5.5"
title: "5.5.1 Offset 70h: UTMRLBA – UTP Task Management Request List Base Address ... 5.5.5 Offset 80h: UTMRLRSR – UTP Task Management Request List Run Stop Register"
parent_sections: ["5 UFS Host Controller Register Interface", "5.5  UTP Task Management Registers"]
pdf_pages: "52-54"
printed_pages: "42-44"
has_tables: true
figures: []
---

# 5.5.1 Offset 70h: UTMRLBA – UTP Task Management Request List Base Address

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:10 | RW | Impl Spec | UTP Task Management Request List Base Address (UTMRLBA): Indicates the 32- bit base physical address for the list. This base is used when fetching Task Management Functions for execution. The structure pointed to by this address range is 640 Bytes in length. This address shall be 1KB aligned as indicated by bits 09:00 being read only. |
| 09:00 | RO | 0 | Reserved |

5.5.2 Offset 74h: UTMRLBAU – UTP Task Management Request List Base Address Upper 32- bits

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:00 | RW | Impl Spec | UTP Task Management Request List Base Address (UTMRLBAU): Indicates the upper 32-bits for the list base physical address. This base is used when fetching task management functions for execution. |


#### 5.5.3 Offset 78h: UTMRLDBR – UTP Task Management Request List DoorBell Register


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:08 | RO | 0 | Reserved |
| 07:0 | RWS | 0 | UTP Task Management Request List DoorBell Register(UTMRLDBR): This field is bit significant. Each bit corresponds to a slot in the task management request List, where bit 0 corresponds to slot 0. A bit in this field is set by host software to indicate to the host controller that a task management request has been built in system memory for the associated task management request slot, and may be ready for execution. The host software indicates no change to request slots by setting the associated bits in this field to ‘0’. Bits in this field shall only be set to ‘1’ by host software when UTMRLRSR is set to ‘1’. When a task management request is completed (with success or error), the corresponding bit is cleared to ‘0’ by the host controller. The host controller always process task management request in-order according to the order submitted to the list. In case of multiple requests with single doorbell register ringing (batch mode), The dispatch order for these requests by host controller will base on their index in the List. A task management with lower index value will be executed before a task management request with higher index value. This field is also cleared when UTMRLRSR is written from a ‘1’ to a ‘0’ by host software. |


#### 5.5.4 Offset 7Ch: UTMRLCLR – UTP Task Management Request List CLear Register


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:08 | RO | 0 | Reserved |
| 07:0 | WO | 0 | UTP Task Management List CLear Register (UTMRLCLR): This field is bit significant. Each bit corresponds to a slot in the task management request List, where bit 0 corresponds to slot 0. A bit in this field is set to ‘0’ by host software to indicate to the host controller that a task management request slot is cleared. The host controller shall free up any resources associated to the task management request slot immediately, and shall set the associated bit in UTMRLDBR to ‘0’. The host software indicates no change to task management request slots by setting the associated bits in this field to ‘1’. Bits in this field shall only be set ‘1’ or ‘0’ by host software when UTRLRSR is set to ‘1’. The host software shall use this field only when a UTP Task Management Request is expected to not be completed, e.g., in case of a system bus error, such as an invalid UTMRD. |


#### 5.5.5 Offset 80h: UTMRLRSR – UTP Task Management Request List Run Stop Register


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:01 | RO | 0 | Reserved |
| 0 | RW | 0 | UTP Task Management Request List Run-Stop Register (UTMRLRSR): When set to ‘1’, the host controller may process the list. Host controller starts processing the list at entry ‘0’. The host controller continues process the list as long as this bit is set to a ‘1’. When cleared to ‘0’, the host controller shall continue to complete all the outstanding task management requests in the list and then stop. This bit shall only be set to ‘1’ when HCS.UTMRLRDY is set to ‘1’. |

