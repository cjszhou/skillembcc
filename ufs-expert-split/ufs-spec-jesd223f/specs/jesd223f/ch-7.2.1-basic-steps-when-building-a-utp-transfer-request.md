---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "7.2.1"
title: "7.2.1 Basic Steps when Building a UTP Transfer Request"
parent_sections: ["7 Theory of Operation", "7.2 Data Transfer Operation"]
pdf_pages: "99-100"
printed_pages: "89-90"
has_tables: false
figures: []
---

# 7.2.1 Basic Steps when Building a UTP Transfer Request

When host software needs to send a UTP command to host controller, it utilizes UTP Transfer Request List. The following is the steps for host software to build a UTP Transfer Request. 1. Find an empty transfer request slot by reading the UTRLDBR.  An empty transfer request slot has its respective bit cleared to ‘0’ in the UTRLDBR. 2. Host software builds a UTRD at the empty slot. A. Program field CT (command type) to indicate the command type: SCSI, native UFS command or device management function. B. Program field DD (data direction) that contains the direction of the data operations that are a part of the command if any. C. I (interrupt) bit set if software requests to mark the command as an Interrupt Command (IS.UTRCS to be set on command completion). The bit is cleared if software requests to mark the command as a Regular Command. D. Initialize OCS with ‘Fh’. E. Allocate and initialize a UCD. F. Program field Command UPIU in UCD with a UTP command excluding task management function. G. Initialize field Response UPIU in UCD with ‘0’. H. Fill PRD table with the pointers and sizes for all the data buffers associated with the data transfer of the command if required. 3. Program field UCDBA and UCDBAU with the starting address of UCD. 4. Program field RUO with the offset (from the starting address of UCD) of Response UPIU within UCD. 5. Program field RUL with the length of Response UPIU. 6. Program field PRDTO with the offset (from the starting address of UCD) of PRDT within UCD if required. 7. Program field PRDTL with the length of PRDT if required. Repeat the step 1 to step 7 for each command to be sent to host controller for execution. 9. Check register UTRLRSR and make sure it is read ‘1’ before continuing. 10. Set UTP Transfer Request Interrupt Aggregation Control Register (UTRIACR) enable bit to ‘1’ to enable the interrupt. 11. Set Counter and Timer Reset(CTR) bit to ‘1’ to reset the counter and timer associated with the interrupt.
12. Program field Interrupt aggregation counter threshold (IACTH) with the number of command completions that are required to generate an interrupt. 13. Program field Interrupt aggregation timeout value (IATOVAL) with the maximum time allowed between a response arrival to the host controller and the generation of an interrupt. 14. Set UTRLDBR to ring the doorbell register to indicate to the host controller that one or more transfer requests are ready to be sent to the attached device. Host software shall only write a ‘1’ to the bit position that corresponding to the new command; All other bit positions within UTRLDBR should be written with a ‘0’, which indicates no change to their current values.
