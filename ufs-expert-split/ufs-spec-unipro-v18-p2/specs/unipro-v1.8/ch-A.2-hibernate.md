---
spec: UniPro
spec_version: "v1.8"
section: "A.2"
title: "A.2 Hibernate"
parent_sections: ["Annex A Lane Management and Link Errors"]
pdf_pages: "335-337"
printed_pages: "313-315"
has_tables: true
figures: ["117", "118"]
---

# A.2 Hibernate

A.2

| BURST | SLEEP/STALL | PMC BURST |  |  | ACTIVATE RCT LRST SLEEP PMC BURST |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|
| (activated) GEAR U MODE U RCT HIBERN8 ACTIVATE |  |  |  |  | TActivate Save PACP_PWR DIF-Z Config req(H8,1,H8,1) PWM-G1 PWM-G1 MK0,MK1 HIBERN8 configure (H8) M-Ctrl-CfgReady.request RCT LRST SLEEP DUMMY BURST |  |  |  |  |  |
|  |  | PACP_PWR req(H8,1;H8,1) MK0,MK1 |  | PACP_PWR req(H8,1;H8,1) |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | MK2,FLR DUMMY BURST |  | ACTIVATE |  |  |  |  |  |
| TActivate DIF-Z (inactive) GEAR U MK0,FLR MODE U HIBERN8 BURST SLEEP/STALL NoConfig M-RX 0 Time (activated) GEAR V MODE V HIBERN8 ACTIVATE TActivate M-RX 1 DIF-Z (inactive) GEAR V MODE V |  |  |  |  | Save DIF-Z FLR sequence Config PWM-G1 MK2,FLR MK0,FLR PWM-G1 HIBERN8 configure (H8) M-Ctrl-CfgReady.request RCT LRST SLEEP TActiva te DIF-Z PWM-G1 HIBERN8 LRST THibern8_ |  |  |  |  |  |
|  |  |  | FLR sequence |  |  |  |  |  |  |  |
|  |  |  | PMC BURST corrupted PACP_ corrupted PACP_ PWR_cnf PWR_cnf MK0,MK1 MK2,FLR DUMMY BURST |  |  | M-RX Save state, mismatching configuration |  |  | PMC BURST PACP_PWR cnf(OK) MK2,FLR MK0,MK1 configure (H8) M-Ctrl-CfgReady.request RCT DUMMY BURST |  |
|  |  |  |  |  |  |  |  | Save Config |  |  |
|  |  |  |  |  |  | M-RX Save state, mismatching configuration |  | PWM-G1 |  |  |
|  |  |  | FLR sequence MK0,FLR MK2,FLR |  |  |  | PWM-G1 | Save Config | FLR sequence MK2,FLR MK0,FLR configure (H8) | Enter_RX DIF-Z PWM-G1 HIBERN8 |
|  |  |  |  |  |  |  |  |  |  |  |


| BURST | SLEEP/STALL | PMC BURST |  |  | RCT |  | RCT |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| (activated) GEAR U MODE U HIBERN8 ACTIVATE |  | PACP_PWR req(H8,1;H8,1) MK0,MK1 |  |  |  |  |  | PACP_PWR req(H8,1;H8,1) MK0,MK1 | M-RX configured to HIBERN8, mismatching configuration DIF-Z HIBERN8 RCT |  |  |  |  |
|  |  |  |  | PACP_PWR req(H8,1;H8,1) |  |  |  |  |  |  |  |  |  |
|  |  |  | MK2,FLR configure (H8) M-Ctrl-CfgReady.request DUMMY BURST |  | RCT |  |  |  | configure (H8) M-Ctrl-CfgReady.request M-RX configured to HIBERN8, mismatching configuration |  |  |  |  |
| TActivate DIF-Z (inactive) GEAR U MK0,FLR MODE U HIBERN8 BURST SLEEP/STALL NoConfig M-TX 0 Time (activated) GEAR V MODE V HIBERN8 ACTIVATE TActivate M-TX 1 DIF-Z (inactive) GEAR V MODE V |  |  | configure (H8) M-Ctrl-CfgReady.request |  | MK2,FLR RCT |  | MK0,FLR |  | DIF-Z HIBERN8 configure (H8) M-Ctrl-CfgReady.request RCT LRST SLEEP THibern8_ LRST |  |  |  |  |
|  |  |  | FLR sequence |  |  |  |  |  | FLR sequence |  |  |  |  |
|  |  |  | PMC BURST PACP_ PACP_ PWR_cnf(OK) PWR_cnf(OK) MK0,MK1 MK2,FLR configure (H8) M-Ctrl-CfgReady.request DUMMY BURST |  |  | HIBERN8 RCT HIBERN8 |  |  | ACTIV ATE |  |  | PMC BURST PACP_PWR cnf(OK) MK0,MK1 MK2,FLR configure (H8) M-Ctrl-CfgReady.request DUMMY BURST |  |
|  |  |  |  |  |  |  |  |  | TActiv ate |  | Save Config |  | Enter_TX DIF-Z PWM-G1 HIBERN8 RCT THibern8_ |
|  |  |  |  |  |  |  |  |  | ACTIV ATE |  | PWM-G1 |  |  |
|  |  |  | FLR sequence MK0,FLR MK2,FLR configure (H8) |  |  |  |  |  | TActiv ate | PWM-G1 | Save Config | FLR sequence MK2,FLR MK0,FLR configure (H8) | Enter_TX DIF-Z PWM-G1 HIBERN8 |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 117 — Single Lane HIBERNATE Error Recovery (UniPro v1.8 <-> v1.61)](images/fig-117.png)

**Figure 117 — Single Lane HIBERNATE Error Recovery (UniPro v1.8 <-> v1.61)**

313

| BURST | SLEEP/STALL | PMC BURST |  | ACTIVATE |
|---|---|---|---|---|
| PACP_PWR req(H8,1;H8,1) (activated) GEAR U MK0,MK1 MODE U HIBERN8 |  |  |  | TActivate |
|  |  |  | PACP_PWR req(H8,1;H8,1) |  |
|  |  |  |  |  |
|  |  |  |  | MK2,FLR ACTIVATE |
| DIF-Z (inactive) |  |  |  | TActivate |


| corrupted PACP_ PWR_cnf MK0,MK1 | MK0,MK1 | corrupted PACP_ PWR_cnf HIBERN8 | MK2,FLR | TActiva te PWM-G1 LRST TActi | Save Config | PACP_PWR cnf(OK) MK0,MK1 MK2,FLR configure (H8) M-Ctrl-CfgReady.request DUMMY BURST | Enter_RX DIF-Z PWM-G1 HIBERN8 RCT THibern8_ Enter_RX DIF-Z PWM-G1 HIBERN8 |
|---|---|---|---|---|---|---|---|
|  |  |  |  |  | Save |  |  |
|  |  |  |  | vate PWM-G1 |  | FLR sequence MK2,FLR MK0,FLR configure (H8) |  |
|  |  |  |  |  | Config |  |  |
|  |  |  |  |  |  |  |  |


| BURST | SLEEP/STALL | PMC BURST |  |  | RCT |  |  |
|---|---|---|---|---|---|---|---|
| PACP_PWR req(H8,1;H8,1) (activated) GEAR U MK0,MK1 MODE U HIBERN8 |  |  | configure (H8) M-Ctrl-CfgReady.request |  |  | PACP_PWR req(H8,1;H8,1) | configured to HIBERN8, configuration mismatch |
|  |  |  |  | PACP_PWR req(H8,1;H8,1) |  |  |  |
|  |  |  |  |  | MK2,FLR MK0,MK1 |  | configure (H8) M-Ctrl-CfgReady.request Save state |
|  |  |  |  |  | DIF-Z (inactive) |  |  |
|  |  |  |  |  |  |  | FLR sequence |


| ACTIV ATE LRST |  |  | PMC BURST PACP_PWR cnf(OK) MK2,FLR MK0,MK1 configure (H8) M-Ctrl-CfgReady.request DUMMY BURST SLEEP THibern8_ |  |
|---|---|---|---|---|
| TActiv ate |  | Save Config |  | Enter_TX DIF-Z PWM-G1 HIBERN8 RCT THibern8_ Enter_TX DIF-Z PWM-G1 HIBERN8 |
| configure (H8Exit) M-Ctrl-CfgReady.request ACTIV |  | Save |  |  |
| ATE TActiv | LRST |  | FLR sequence MK2,FLR MK0,FLR configure (H8) |  |
| ate configure (H8Exit) M-Ctrl-CfgReady.request |  | Config |  |  |
|  |  |  |  |  |


![Figure 118 — Single Lane HIBERNATE Error Recovery (UniPro v1.8 <-> v1.8)](images/fig-118.png)

**Figure 118 — Single Lane HIBERNATE Error Recovery (UniPro v1.8 <-> v1.8)**

314
