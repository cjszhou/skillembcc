---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "6.3.1"
title: "6.3.1 UTP Task Management Request Descriptor"
parent_sections: ["6 Data Structures", "6.3 UTP Task Management Request List"]
pdf_pages: "89-91"
printed_pages: "79-81"
has_tables: true
figures: ["15"]
---

# 6.3.1 UTP Task Management Request Descriptor


|  | 25 31 | 24 | 23 16 | 15 | 7 0 |
|---|---|---|---|---|---|
| DW0 | Reserved | I | Reserved |  |  |
| DW1 | Reserved |  |  |  |  |
| DW2 | Reserved |  |  |  | Overall Command Status |
| DW3 | Reserved |  |  |  |  |
| DW4 | Task Management Request UPIU |  |  |  |  |
| DW5 |  |  |  |  |  |
| DW6 |  |  |  |  |  |
| DW7 |  |  |  |  |  |
| DW8 |  |  |  |  |  |
| DW9 |  |  |  |  |  |
| DW10 |  |  |  |  |  |
| DW11 |  |  |  |  |  |
| DW12 | Task Management Response UPIU |  |  |  |  |
| DW13 |  |  |  |  |  |
| DW14 |  |  |  |  |  |
| DW15 |  |  |  |  |  |
| DW16 |  |  |  |  |  |
| DW17 |  |  |  |  |  |
| DW18 |  |  |  |  |  |
| DW19 |  |  |  |  |  |


![Figure 15 — UTP Task Management Request Descriptor.](images/fig-15.png)

**Figure 15 — UTP Task Management Request Descriptor.**

NOTE The first 4 DWORD are in little endian format. But both Task Management Request UPIU and Task Management Response UPIU are in big endian format. The following table provides the description of the 1st DWORD (DW0) of the data structure.

| Bit | Description |
|---|---|
| 31:25 | Reserved. |
| 24 | Interrupt (I): When set to ‘1’, hardware shall set IS.UTMRCS to ‘1’ on completion of this command. When cleared to ‘0’, hardware shall not set IS.UTMRCS to ‘1’ on completion of this command. |
| 23:00 | Reserved |

The following table provides the description of the 3rd DWORD (DW2) of the data structure.

| Bit | Initialization Value | Description |
|---|---|---|
| 31:08 | 0 | Reserved. |
| 07:00 | Fh | Overall Command Status (OCS): Contains the status of the Task Management Request. The status field is valid after host controller has cleared the corresponding UTMRLDBR bit to zero. Value Description 0h SUCCESS 1h INVALID_TASK MANAGEMENT FUNCTION_ATTRIBUTES 2h MISMATCH_TASK_MANAGEMENT_REQUEST_SIZE 3h MISMATCH_TASK_MANAGEMENT_RESPONSE_SIZE 4h PEER_COMMUNICATION_FAILURE 5h ABORTED 6h FATAL ERROR 7h DEVICE FATAL ERROR: A fatal error within the device 8h-Eh Reserved Fh INVALID_OCS_VALUE |


| Value | Description |
|---|---|
| 0h | SUCCESS |
| 1h | INVALID_TASK MANAGEMENT FUNCTION_ATTRIBUTES |
| 2h | MISMATCH_TASK_MANAGEMENT_REQUEST_SIZE |
| 3h | MISMATCH_TASK_MANAGEMENT_RESPONSE_SIZE |
| 4h | PEER_COMMUNICATION_FAILURE |
| 5h | ABORTED |
| 6h | FATAL ERROR |
| 7h | DEVICE FATAL ERROR: A fatal error within the device |
| 8h-Eh | Reserved |
| Fh | INVALID_OCS_VALUE |

Both Task Management Request UPIU and Task Management Response UPIU are 32-Byte in length. Refer to [UFS] for the definition of Task Management Request UPIU and UTP Task Management Response UPIU.
