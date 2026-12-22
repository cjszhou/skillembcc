---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.1"
title: "5.1 Register Map"
parent_sections: ["5 UFS Host Controller Register Interface"]
pdf_pages: "28-31"
printed_pages: "18-21"
has_tables: true
figures: []
---

# 5.1 Register Map

The following is a standard register map for UFSHCI.

| Start | End | Symbol | Description |
|---|---|---|---|
| 00h | 03h | CAP | Host Controller Capabilities |
| 04h | 07h | MCQCAP | Multi-Circular Queue Capability Register |
| 08h | 0Bh | VER | UFS Version |
| 0Ch | 0Fh | EXT_CAP | EXT_CAP – Extended Controller Capabilities |
| 10h | 13h | HCPID | Host Controller Identification Descriptor – Product ID |
| 14h | 17h | HCMID | Host Controller Identification Descriptor – Manufacturer ID |
| 18h | 1Bh | AHIT | Auto-Hibernate Idle Timer |
| 1Ch | 1Fh | Reserved | Reserved |
|  |  |  |  |
| 20h | 23h | IS | Interrupt Status |
| 24h | 27h | IE | Interrupt Enable |
| 28h | 2Bh | Reserved | Reserved |
| 2Ch | 2Fh | HCSEXT | Host Controller Status Extended |
| 30h | 33h | HCS | Host Controller Status |
| 34h | 37h | HCE | Host Controller Enable |
| 38h | 3Bh | UECPA | Host UIC Error Code PHY Adapter Layer |
| 3Ch | 3Fh | UECDL | Host UIC Error Code Data Link Layer |
| 40h | 43h | UECN | Host UIC Error Code Network Layer |
| 44h | 47h | UECT | Host UIC Error Code Transport Layer |
| 48h | 4Bh | UECDME | Host UIC Error Code DME |
| 4Ch | 4Fh | UTRIACR | UTP Transfer Request Interrupt Aggregation Control Register |
|  |  |  |  |
| 50h | 53h | UTRLBA | UTP Transfer Request List Base Address |
| 54h | 57h | UTRLBAU | UTP Transfer Request List Base Address Upper 32-Bits |
| 58h | 5Bh | UTRLDBR | UTP Transfer Request List DoorBell Register |
| 5Ch | 5Fh | UTRLCLR | UTP Transfer Request List CLear Register |
| 60h | 63h | UTRLRSR | UTP Transfer Request Run-Stop Register |
| 64h | 67h | UTRLCNR | UTP Transfer Request List Completion Notification Register |
| 68h | 6Fh | Reserved | Reserved |
|  |  |  |  |
| 70h | 73h | UTMRLBA | UTP Task Management Request List Base Address |
| 74h | 77h | UTMRLBAU | UTP Task Management Request List Base Address Upper 32-Bits |
| 78h | 7Bh | UTMRLDBR | UTP Task Management Request List DoorBell Register |
| 7Ch | 7Fh | UTMRLCLR | UTP Task Management Request List CLear Register |
| 80h | 83h | UTMRLRSR | UTP Task Management Run-Stop Register |
| 84h | 8Fh | Reserved | Reserved |
|  |  |  |  |
| 90h | 93h | UICCMD | UIC Command Register |
| 94h | 97h | UCMDARG1 | UIC Command Argument 1 |
| 98h | 9Bh | UCMDARG2 | UIC Command Argument 2 |
| 9Ch | 9Fh | UCMDARG3 | UIC Command Argument 3 |
| A0h | AFh | Reserved | Reserved |
|  |  |  |  |
| B0h | BFh | Reserved | Reserved for Unified Memory Extension |
|  |  |  |  |
| C0h | FFh |  | Vendor Specific Registers |
|  |  |  |  |
| 100h | 103h | CCAP | Crypto Capability |
| 104h | 2FFh | x-CRYPTOCAP | Crypto Capability X |
|  |  |  |  |
| 300h | 303h | Config | Global Configuration |
| 304h | 307h | Reserved | Reserved |
| 308h | 30Fh | Reserved | Reserved |
|  |  |  |  |
| 380h |  | MCQConfig | MCQ Config Register |
| 380h+04h |  | ESILBA | Event Specific Interrupt Lower Base Address |
| 380h+08h |  | ESIUBA | Event Specific Interrupt Upper Base Address |
|  |  | Reserved | Reserved |
|  |  | Reserved | Reserved |


|  | Start | End | Symbol | Description |
|---|---|---|---|---|
| Submission and Completion Queue related registers starts at address A = MCQCAP.QCFGPTR*200h [where y = 0..31] |  |  |  |  |
|  | A+40h*y |  | SQATTRy | Submission Queue y Attributes |
|  | A+40h*y+04 |  | SQLBAy | Submission Queue y Lower Base Address |
|  | A+40h*y+08 |  | SQUBAy | Submission Queue y Upper Base Address |
|  | A+40h*y+0C |  | SQDAOy | Submission Queue y Doorbell Address Offset |
|  | A+40h*y+10 |  | SQISAOy | Submission Queue y Interrupt Status Register Address offset |
|  | A+40h*y+14 |  | SQCFGy | Submission Queue y Configuration |
|  | A+40h*y+18 |  | Reserved | Reserved |
|  | A+40h*y+1C |  | Reserved | Reserved |
|  |  |  |  |  |
|  | A+40h*y+20h |  | CQATTRy | Completion Queue y Attributes |
|  | A+40h*y+24h |  | CQLBAy | Completion Queue y Lower Base Address |
|  | A+40h*y+28h |  | CQUBAy | Completion Queue y Upper Base Address |
|  | A+40h*y+2Ch |  | CQDAOy | Completion Queue y Doorbell Address Offset |
|  | A+40h*y+30h |  | CQISAOy | Completion Queue y Interrupt Status Register Address offset |
|  | A+40h*y+34h |  | CQCFGy | Completion Queue y Configuration |
|  | A+40h*y+38h |  | Reserved | Reserved |
|  | A+40h*y+3Ch |  | Reserved | Reserved |
|  |  |  |  |  |
| Following register are positioned configurably [y = 0..31] |  |  |  |  |
|  | SQDAOy |  | SQHPy | Submission Queue y Head Pointer Doorbell |
|  | SQDAOy+4 |  | SQTPy | Submission Queue y Tail Pointer Doorbell |
|  | SQDAOy+8h |  | SQRTCy | Submission Queue y Run Time Command |
|  | SQDAOy+0Ch |  | SQCTIy | Submission Queue y Cleanup Task Information |
|  | SQDAOy+10h |  | SQRTSy | Submission Queue y Run Time Status |
|  | SQISAOy |  | SQISy | Submission Queue y Interrupt Status |
|  | SQISAOy+4 |  | SQIEy | Submission Queue y Interrupt Enable |
|  | CQDAOy |  | CQHPy | Completion Queue y Head Pointer Doorbell |
|  | CQDAOy+4 |  | CQTPy | Completion Queue y Tail Pointer Doorbell |
|  | CQISAOy |  | CQISy | Completion Queue y Interrupt Status |
|  | CQISAOy+4 |  | CQIEy | Completion Queue y Interrupt Enable |
|  | CQISAOy+8 |  | MCQIACRy | Interrupt Aggregation Control Register y |

