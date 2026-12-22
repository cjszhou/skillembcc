---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.2.6-5.2.7"
title: "5.2.6 Offset 14h: HCMID – Host Controller Identification Descriptor – Manufacturer ID ... 5.2.7 Offset 18h: AHIT – Auto-Hibernate Idle Timer"
parent_sections: ["5 UFS Host Controller Register Interface", "5.2 Host Controller Capabilities Registers"]
pdf_pages: "36-38"
printed_pages: "26-28"
has_tables: true
figures: []
---

# 5.2.6 Offset 14h: HCMID – Host Controller Identification Descriptor – Manufacturer ID

This register provides manufacturer identification information for host controller manufacturer. The Manufacturer ID is defined by JEDEC in Standard Manufacturer’s identification code [JEDEC-JEP106]. The Manufacturer ID consists of two parts: Manufacturer Identification Code and Bank Index.
| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:16 | RO | 0 | Reserved |
| 15:08 | RO | Impl spec | Bank Index (BI): This field contains an index value of the bank that contains the Manufacturer Identification Code. The BI value shall be equal to the number of the continuation fields that precede the MIC as specified by [JEDEC-JEP106]. |
| 07:00 | RO | Impl spec | Manufacturer Identification Code (MIC): Manufacturer Identification code as defined by JEDEC in Standard Manufacturer’s identification code [JEDEC-JEP106]. |


#### 5.2.7 Offset 18h: AHIT – Auto-Hibernate Idle Timer

UFS utilizes components of the UniPro and INCITS T10 draft standards as its power management framework. To improve power efficiency, UFS Host Controller may support a mechanism called auto- hibernation. Auto-hibernate allows the host controller to put UniPro link into Hibernate state autonomously. Host register CAP.AUTOH8 provides a method for software to detect support of this feature. AHIT.AH8ITV provides a method for software to directly control of this feature.

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:13 | RO | 0 | Reserved |
| 12:10 | RW | Impl Spec | Timer scale (TS): • 000 – Value times 1 us • 001 – Value times 10 us • 010 – Value times 100 us • 011 – Value times 1 ms • 100 – Value times 10 ms • 101 – Value times 100 ms • 110 - 111 – reserved |
| 09:00 | RW | 0 | Auto-Hibern8 Idle Timer Value (AH8ITV): This is the timer that UFS subsystem must be idle before UFS host controller may put UniPro link into Hibernate state autonomously. The idle timer value is multiplied by the indicated timer scale to yield an absolute timer value. The idle timer starts decrement when all of the following conditions are satisfied: • UTMRLDBR=‘0’ • No UIC command is outstanding • If the queue type is in legacy single doorbell mode, UTRLDBR=‘0’ • But if the queue type is in MCQ mode, all queued task are completed The idle timer shall continue decrement until it reaches zero or it stopped as a result of software accesses one of the host controller interface registers. When idle timer changes a non-zero to zero, host controller shall put UniPro link into Hibernate state. Host controller reloads this value each time the UniPro link transitions out of the Hibernate state. Software writes “0” to disable Auto-Hibernate Idle Timer. Any non-zero value will enable Auto-Hibernate idle timer. UFS host controller shall put Unipro link out of Hibernate state when the link communication is required. The mechanism to decide when the Unipro link needs to become active is host controller specific implementation, and is transparent to the software. |

