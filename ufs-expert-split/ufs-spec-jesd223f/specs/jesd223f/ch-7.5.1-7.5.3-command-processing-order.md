---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "7.5.1-7.5.3"
title: "7.5.1 Command Processing Order ... 7.5.3 Data Unit Processing Order for Cryptographic Operations"
parent_sections: ["7 Theory of Operation", "7.5 UFSHCI Internal Rules"]
pdf_pages: "108-110"
printed_pages: "98-100"
has_tables: false
figures: ["25", "26"]
---

# 7.5.1 Command Processing Order

UFSHCI processes three types of commands, which shall be processed using the following priority (in order of priority, highest priority first):
- 
UIC Commands issued via the UIC Command Registers.
- 
Task Management Requests issued via UTP Task Management Request List.
- 
Transfer Requests issued via the UTP Transfer Request List. Software shall issue UIC Commands one at a time. For Task Management Requests and Transfer Requests, software may issue multiple commands at a time, and may issue new commands before previous commands have completed. When software sets the corresponding doorbell register, the Task Management Requests and Transfer Requests automatically get a time stamp with their issue time. The commands within a command list (Task Management List or Transfer Request List) shall be processed in the order of their time stamps, starting from the oldest time stamp. In the case multiple commands from the same list have the same time stamp, they shall be processed in the order of their command list index, starting from the lowest index. The UPIUs associated with Task Management Requests and Transfer Requests are sequentialized due to the use of a single UIC CPort. Therefore, the UPIUs associated with these Requests are transmitted one at a time. In addition to the Request UPIUs provided by software (NOP Out, Command, Task Management Request and Query Request), UFS HCI also generates DATA OUT UPIUs. The order of the DATA OUT UPIUs and their interleaving with the Request UPIUs is implementation dependent, and is therefore not specified.

![Figure 25 — Command Processing Order](images/fig-25.png)

**Figure 25 — Command Processing Order**


#### 7.5.2 RTT Processing Rules

The host controller shall process the pending RTTs in-order they were received from the device.

#### 7.5.3 Data Unit Processing Order for Cryptographic Operations

The byte order in the Data Unit input of Crypto Engine and the byte order for Data Segment of UPIU shall be maintained as shown in Figure 26 for both encryption and decryption.

![Figure 26 — Byte Order for Data Unit Processing in Cryptographic Operations](images/fig-26.png)

**Figure 26 — Byte Order for Data Unit Processing in Cryptographic Operations**

