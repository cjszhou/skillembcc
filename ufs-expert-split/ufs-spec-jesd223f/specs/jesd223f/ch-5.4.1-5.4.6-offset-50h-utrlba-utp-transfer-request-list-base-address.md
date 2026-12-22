---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.4.1-5.4.6"
title: "5.4.1 Offset 50h: UTRLBA – UTP Transfer Request List Base Address ... 5.4.6 Offset 64h: UTRLCNR – UTP Transfer Request List Completion Notification Register"
parent_sections: ["5 UFS Host Controller Register Interface", "5.4 UTP Transfer Request Registers"]
pdf_pages: "49-52"
printed_pages: "39-42"
has_tables: true
figures: []
---

# 5.4.1 Offset 50h: UTRLBA – UTP Transfer Request List Base Address


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:10 | RW | Impl Spec | Indicates the 32-bit base UTP Transfer Request List Base Address (UTRLBA): physical address for the UTP Transfer Request list. This base is used when fetching commands for execution. The structure pointed to by this address range is 1KB in length. This address shall be 1KB aligned as indicated by bits 09:00 being read only. |
| 09:00 | RO | 0 | Reserved |


#### 5.4.2 Offset 54h: UTRLBAU – UTP Transfer Request List Base Address Upper 32-bits


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:00 | RW | Impl Spec | UTP Transfer Request List Base Address Upper (UTRLBAU): Indicates the upper 32-bits for the UTP Transfer Request list base physical address. This base is used when fetching commands for execution. |


#### 5.4.3 Offset 58h: UTRLDBR – UTP Transfer Request List DoorBell Register


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:0 | RWS | 0 | UTP Transfer Request List DoorBell Register(UTRLDBR): This field is bit significant. Each bit corresponds to a slot in the UTP Transfer Request List, where bit 0 corresponds to request slot 0. A bit in this field is set to ‘1’ by host software to indicate to the host controller that a transfer request has been built in system memory for the associated transfer request slot and may be ready for execution. The host software indicates no change to request slots by setting the associated bits in this field to ‘0’. Bits in this field shall only be set to ‘1’ by host software when UTRLRSR is set to ‘1’. When a transfer request is completed (with success or error), the corresponding bit is cleared to ‘0’ by the host controller. The host controller always process transfer requests in-order according to the order submitted to the list. In case of multiple commands with single doorbell register ringing (batch mode), The dispatch order for these transfer requests by host controller will base on their index in the List. A transfer request with lower index value will be executed before a transfer request with higher index value. This field is also cleared when UTRLRSR is written from a ‘1’ to a ‘0’ by host software. |


#### 5.4.4 Offset 5Ch: UTRLCLR – UTP Transfer Request List CLear Register


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:0 | WO | 0 | UTP Transfer Request List CLear Register(UTRLCLR): This field is bit significant. Each bit corresponds to a slot in the UTP Transfer Request List, where bit 0 corresponds to request slot 0. A bit in this field is set to ‘0’ by host software to indicate to the host controller that a transfer request slot is cleared. The host controller shall free up any resources associated to the request slot immediately, and shall set the associated bit in UTRLDBR to ‘0’. The host software indicates no change to request slots by setting the associated bits in this field to ‘1’. Bits in this field shall only be set ‘1’ or ‘0’ by host software when UTRLRSR is set to ‘1’. The host software shall use this field only when a UTP Transfer Request is expected to not be completed, e.g., when the host software receives a “FUNCTION COMPLETE” Task Management response which means a Transfer Request was aborted. |


#### 5.4.5 Offset 60h: UTRLRSR – UTP Transfer Request List Run Stop Register


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:01 | RO | 0 | Reserved |
| 0 | RW | 0 | UTP Transfer Request List Run-Stop Register (UTRLRSR): When set to ‘1’, the host controller may process the list. Host controller starts processing the list at entry ‘0’. The host controller continues process the list as long as this bit is set to a ‘1’. When cleared to ‘0’, the host controller shall continue to complete all the outstanding transfer requests in the list and then stop. This bit shall only be set to ‘1’ when HCS.UTRLRDY is set to ‘1’. |


#### 5.4.6 Offset 64h: UTRLCNR – UTP Transfer Request List Completion Notification Register


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:0 | RWC | 0 | This UTP Transfer Request List Completion Notification Register (UTRLCNR): field is bit significant. Each bit corresponds to a slot in the UTP Transfer Request List, where bit 0 corresponds to request slot 0. A bit in this field is set to ‘1’ by the host controller when a transfer request from the associated transfer request slot has completed (with success or error). The host controller sets the bit at the same time it clears the bit with the same index in UTRLDBR. Host software is expected to clear the bit, by writing ‘1’ to it, after processing the completed task. Clearing a bit in this register shall have no effect on the hardware, other than changing the value of this register. The host controller shall clear this register when UTRLRSR is written from a ‘0’ to a ‘1’ by host software. |

