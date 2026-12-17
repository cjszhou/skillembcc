---
spec: UniPro
spec_version: "v1.8"
section: "A.1"
title: "A.1 PowerMode Change"
parent_sections: ["Annex A Lane Management and Link Errors"]
pdf_pages: "328-335"
printed_pages: "306-313"
has_tables: true
figures: ["110", "111", "112", "113", "114", "115", "116", "117"]
---

# A.1 PowerMode Change


| BURST | SLEEP/STALL | PMC BURST |  |  | ACTIVATE LRST SLEEP |  |
|---|---|---|---|---|---|---|
| (activated) GEAR U MODE U RCT HIBERN8 ACTIVATE |  |  |  |  | Save PACP_PWR Config req(X,1;Y,1) PWM-G1 MK0,MK1 LRST SLEEP |  |
|  |  | PACP_PWR req(X,1;Y,1) MK0,MK1 |  | PACP_PWR req(X,1;Y,1) | TActivate |  |
|  |  |  | MK2,FLR DUMMY BURST |  | ACTIVATE |  |
| TActivate DIF-Z (inactive) GEAR U MK0,FLR MODE U HIBERN8 BURST SLEEP/STALL NoConfig M-RX 0 Time (activated) GEAR V MODE V HIBERN8 ACTIVATE TActivate M-RX 1 DIF-Z (inactive) GEAR V MODE V |  |  |  |  | Save Config MK2,FLR MK0,FLR PWM-G1 |  |
|  |  |  | FLR sequence |  |  |  |
|  |  |  | PMC BURST corrupted PACP_ corrupted PACP_ PWR_cnf PWR_cnf MK0,MK1 MK2,FLR DUMMY BURST |  |  | ACTIVATE TActivate |
|  |  |  |  |  |  |  |
|  |  |  |  |  |  | M-RX Save state, mismatching configuration |
|  |  |  | FLR sequence MK0,FLR MK2,FLR |  |  |  |
|  |  |  |  |  |  |  |


| SLEEP | RCT PMC BURST SLEEP/STALL DIF-Z |  |  |  |  |  | BURST GEAR X MODE X |
|---|---|---|---|---|---|---|---|
|  | PACP_PWR req(X,1;Y,1) MK0,MK1 configure (X) M-Ctrl-CfgReady.request RCT DUMMY BURST |  |  |  | SaveConfig |  |  |
| Save Config |  |  |  |  |  |  |  |
| SLEEP Save |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |
|  |  | FLR sequence GEAR X |  |  |  |  |  |
| Config MK0,FLR PWM-G1 ACTIVATE LRST SLEEP TActivate LRST M-RX Save state, mismatching configuration |  |  |  |  |  |  | HIBERN8 BURST GEAR Y MODE Y MODE X configure (X, H8) M-Ctrl-CfgReady.request RCT |
|  |  |  |  | PMC BURST PACP_PWR cnf(OK) MK2,FLR MK0,MK1 configure (Y) M-Ctrl-CfgReady.request DUMMY BURST |  | SLEEP/ STALL |  |
|  |  |  | Save Config |  |  | SaveConfig |  |
|  |  |  | PWM-G1 |  |  | RCT THibern8_ |  |
|  |  |  | Save Config | FLR sequence MK0,FLR MK2,FLR configure (Y, H8) |  | Enter_RX DIF-Z | GEAR Y MODE Y |
|  |  |  | PWM-G1 |  |  |  |  |


| BURST | SLEEP/STALL | PMC BURST |  |  | RCT ACTIVATE |  | LRST PWM-G1 | SLEEP Save RCT |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| (activated) GEAR U MODE U HIBERN8 ACTIVATE |  | PACP_PWR req(X,1;Y,1) MK0,MK1 |  |  | TActivate |  |  |  | PACP_PWR req(X,1;Y,1) MK0,MK1 | PMC BURST |  |  |
|  |  |  |  | PACP_PWR req(X,1;Y,1) |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | Config |  |  |  |  |
|  |  |  | MK2,FLR configure (X) M-Ctrl-CfgReady.request DUMMY BURST |  | RCT |  |  |  |  | configure (X) M-Ctrl-CfgReady.request RCT M-RX configured to HIBERN8, mismatching configuration |  |  |
| TActivate DIF-Z (inactive) GEAR U MK0,FLR MODE U HIBERN8 BURST SLEEP/STALL NoConfig M-TX 0 Time (activated) GEAR V MODE V HIBERN8 ACTIVATE TActivate M-TX 1 DIF-Z (inactive) GEAR V MODE V |  |  | configure (X,H8) M-Ctrl-CfgReady.request |  | MK2,FLR RCT |  |  | MK0,FLR PWM-G1 |  | configure (X, H8) M-Ctrl-CfgReady.request RCT LRST SLEEP ACTIV LRST |  |  |
|  |  |  | FLR sequence |  |  |  |  |  |  |  |  |  |
|  |  |  | PMC BURST PACP_ PACP_ PWR_cnf(OK) PWR_cnf(OK) MK0,MK1 MK2,FLR configure (Y) M-Ctrl-CfgReady.request DUMMY BURST |  |  | ACTIVATE |  |  |  |  |  | PMC BURST PACP_PWR cnf(OK) MK2,FLR MK0,MK1 configure (Y) M-Ctrl-CfgReady.request RCT DUMMY BURST |
|  |  |  |  |  |  |  |  |  |  |  | Save Config |  |
|  |  |  |  |  |  | RCT HIBERN8 |  |  |  |  | PWM-G1 |  |
|  |  |  | FLR sequence MK0,FLR MK2,FLR configure (Y, H8) |  |  |  |  |  |  | ATE TActiv ate PWM-G1 | Save Config | FLR sequence MK0,FLR MK2,FLR configure (Y, H8) |
|  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 110 — Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.61)](images/fig-110.png)

**Figure 110 — Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.61)**

306


| SLEEP/STALL | PMC BURST |  |  |  | ACTIVATE |
|---|---|---|---|---|---|
|  |  |  |  |  | TActivate |
|  |  | PACP_PWR req(X,1;Y,1) |  | PACP_PWR req(X,1;Y,1) |  |
|  |  |  |  |  |  |
|  |  |  | MK0,MK1 MK2,FLR HIBERN8 ACTIVATE GEAR U MK0,MK1 MODE U |  |  |


|  |
|---|
| FLR Sequence |


|  |  | PMC BURST | ACTIVATE TActivate |
|---|---|---|---|
| PACP_ PWR_cnf(OK) | PACP_ PWR_cnf(OK) |  |  |
|  |  |  | ACTIVATE MK0,MK1 MK2,FLR configure (Y) M-Ctrl-CfgReady.request |
|  |  |  | TActivate DIF-Z |


![Figure 111 — Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.8)](images/fig-111.png)

**Figure 111 — Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.8)**

307

| BURST | SLEEP/STALL | PMC BURST |  |  | ACTIVATE LRST SLEEP Save Config PWM-G1 LRST SLEEP Save Config MK2,FLR MK0,FLR PWM-G1 |  |  |  |  | SaveConfig RCT | BURST GEAR X MODE X BURST GEAR X MODE X BURST GEAR Y MODE Y BURST GEAR Y MODE Y |
|---|---|---|---|---|---|---|---|---|---|---|---|
| (activated) GEAR U MODE U RCT HIBERN8 ACTIVATE |  |  | PACP_PWR req(X,2;Y,2) |  | TActivate |  | PMC BURST PACP_PWR req(X,2;Y,2) MK0,MK1 configure (X) M-Ctrl-CfgReady.request DUMMY BURST |  |  |  |  |
|  |  | PACP_PWR req(X,2;Y,2) MK0,MK1 |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | DUMMY BURST | MK2,FLR | ACTIVATE |  |  |  | RCT | SaveConfig |  |
| TActivate DIF-Z (inactive) GEAR U MK0,FLR MODE U HIBERN8 BURST SLEEP/STALL NoConfig M-RX 0 Time (activated) GEAR V MODE V HIBERN8 ACTIVATE TActivate M-RX 1 DIF-Z (inactive) GEAR V MODE V |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | FLR sequence |  |  |  |  | FLR sequence |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | configure (X) M-Ctrl-CfgReady.request RCT LRST SLEEP PMC BURST Save PACP_PWR SaveConfig Config cnf(OK) PWM-G1 MK0,MK1 MK2,FLR configure (Y) M-Ctrl-CfgReady.request RCT DUMMY BURST LRST Save SaveConfig FLR sequence Config PWM-G1 MK2,FLR MK0,FLR configure (Y) |  |  |  |
|  |  |  | PMC BURST corrupted PACP_ corrupted PACP_ PWR_cnf PWR_cnf MK0,MK1 MK2,FLR DUMMY BURST |  |  | ACTIVATE TActivate |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  | ACTIVATE |  |  |  |  |  |
|  |  |  | FLR sequence MK0,FLR MK2,FLR |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |


| BURST | SLEEP/STALL | RCT PMC BURST configure (X) M-Ctrl-CfgReady.request |  |  |  | ACTIVATE LRST SLEEP Save Config PWM-G1 LRST SLEEP Save Config MK2,FLR MK0,FLR PWM-G1 RCT |  |  |  |  | BURST SaveConfig RCT | GEAR X MODE X BURST GEAR X MODE X BURST GEAR Y MODE Y BURST GEAR Y MODE Y |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| (activated) GEAR U MODE U HIBERN8 ACTIVATE |  | PACP_PWR req(X,2;Y,2) MK0,MK1 |  |  |  | TActivate |  | PMC BURST PACP_PWR req(X,2;Y,2) MK0,MK1 configure (X) M-Ctrl-CfgReady.request DUMMY BURST |  |  |  |  |
|  |  |  |  | PACP_PWR req(X,2;Y,2) |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | configure (X) M-Ctrl-CfgReady.request DUMMY BURST | configure (X) M-Ctrl-CfgReady.request | MK2,FLR RCT | ACTIVATE |  |  |  | RCT |  |  |
| TActivate DIF-Z (inactive) GEAR U MK0,FLR MODE U configure (X) HIBERN8 M-Ctrl-CfgReady.request BURST SLEEP/STALL NoConfig M-TX 0 Time (activated) GEAR V MODE V HIBERN8 ACTIVATE TActivate M-TX 1 DIF-Z (inactive) GEAR V MODE V |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | FLR sequence |  |  |  |  |  | FLR sequence |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  | SaveConfig |  |
|  |  |  |  |  |  |  |  |  | configure (X) M-Ctrl-CfgReady.request RCT LRST SLEEP PMC BURST Save PACP_PWR SaveConfig Config cnf(OK) PWM-G1 MK2,FLR MK0,MK1 configure (Y) M-Ctrl-CfgReady.request RCT DUMMY BURST LRST Save SaveConfig FLR sequence Config PWM-G1 MK2,FLR MK0,FLR configure (Y) |  |  |  |
|  |  |  | PMC BURST PACP_ PACP_ PWR_cnf(OK) PWR_cnf(OK) MK0,MK1 MK2,FLR configure (Y) M-Ctrl-CfgReady.request DUMMY BURST |  |  |  | ACTIVATE TActivate |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  | RCT ACTIVATE |  |  |  |  |  |
|  |  |  | FLR sequence MK0,FLR MK2,FLR configure (Y) |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 112 — Single Lane to Dual Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.61)](images/fig-112.png)

**Figure 112 — Single Lane to Dual Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.61)**

308

| BURST | SLEEP/STALL | PMC BURST configure (H8Exit) M-Ctrl-CfgReady.request |  |  | ACTIVATE LRST SLEEP Save Config PWM-G1 LRST SLEEP Save TActivate Config PWM-G1 MK0,FLR |  |  |  |  | SaveConfig RCT | BURST/ ADAPT GEAR X MODE X GEAR X MODE X BURST/ ADAPT GEAR Y MODE Y BURST/ ADAPT GEAR Y MODE Y |
|---|---|---|---|---|---|---|---|---|---|---|---|
| PACP_PWR req(X,2;Y,2) (activated) GEAR U MK0,MK1 MODE U DIF-Z |  |  |  |  | TActivate |  | PMC BURST PACP_PWR req(X,2;Y,2) MK0,MK1 configure (X) M-Ctrl-CfgReady.request DUMMY BURST |  |  |  |  |
|  |  |  |  | PACP_PWR req(X,2;Y,2) |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | MK2,FLR MK0,MK1 HIBERN8 ACTIVATE |  |  |  |  |  | RCT |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | FLR Sequence |  |  |  |
| (inactive) HIBERN8 BURST SLEEP/STALL NoConfig M-RX 0 GEAR V Time (activated) MODE V DIF-Z M-RX 1 DIF-Z (inactive) HIBERN8 HIBERN8 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | configure (X) M-Ctrl-CfgReady.request RCT LRST SLEEP PMC BURST Save PACP_PWR SaveConfig Config cnf(OK) PWM-G1 MK0,MK1 MK2,FLR configure (Y) M-Ctrl-CfgReady.request RCT LRST SLEEP DUMMY BURST Save SaveConfig FLR Sequence Config PWM-G1 MK0,FLR MK2,FLR configure (Y) M-Ctrl-CfgReady.request |  |  |  |
|  |  |  | PMC BURST corrupted PACP_ corrupted PACP_ PWR_cnf PWR_cnf MK0,MK1 MK2,FLR MK0,MK1 HIBERN8 |  |  | ACTIVATE TActivate |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  | TActivate |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |


| RCT BURST SLEEP/STALL PMC BURST ACTIVATE LRST SLEEP Save PACP_PWR PACP_PWR PACP_PWR TActivate Config req(X,2;Y,2) req(X,2;Y,2) req(X,2;Y,2) (activated) GEAR U PWM-G1 MK0,MK1 MK2,FLR MK0,MK1 MK0,MK1 MODE U configure (X) configure (X) M-Ctrl-CfgReady.request M-Ctrl-CfgReady.request Save DIF-Z TActivate DIF-Z Config (inactive) PWM-G1 configure (X) MK0,FLR configure (X) HIBERN8 HIBERN8 M-Ctrl-CfgReady.request M-Ctrl-CfgReady.request RCT BURST SLEEP/STALL PMC BURST ACTIVATE NoConfig M-TX 0 PACP_ GEAR V PACP_ TActivate Time PWR_cnf(OK) PWR_cnf(OK) (activated) MODE V MK0,MK1 MK0,MK1 MK2,FLR configure (Y) configure (Y) M-Ctrl-CfgReady.request M-Ctrl-CfgReady.request HIBERN8 RCT DIF-Z TActivate configure (Y, H8Exit) configure (Y, H8Exit) M-TX 1 HIBERN8 M-Ctrl-CfgReady.request M-Ctrl-CfgReady.request (inactive) | RCT PMC BURST | SaveConfig | BURST/ ADAPT GEAR X MODE X GEAR X MODE X BURST/ ADAPT GEAR Y MODE Y BURST/ ADAPT GEAR Y MODE Y |
|---|---|---|---|
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  | configure (X) M-Ctrl-CfgReady.request DUMMY BURST | BURST/ ADAPT |  |
|  | RCT |  |  |
|  | FLR Sequence |  |  |
|  | configure (X) M-Ctrl-CfgReady.request RCT LRST SLEEP PMC BURST Save PACP_PWR SaveConfig Config cnf(OK) PWM-G1 MK2,FLR MK0,MK1 configure (Y) M-Ctrl-CfgReady.request RCT LRST SLEEP DUMMY BURST Save SaveConfig Config PWM-G1 MK2,FLR MK0,FLR configure (Y) |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |


| SLEEP/STALL | RCT PMC BURST |  |  | ACTIVATE |
|---|---|---|---|---|
|  |  |  |  | TActivate |
|  |  | PACP_PWR req(X,2;Y,2) | PACP_PWR req(X,2;Y,2) |  |
|  |  |  |  |  |


![Figure 113 — Single Lane to Dual Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.8)](images/fig-113.png)

**Figure 113 — Single Lane to Dual Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.8)**

309

| BURST (activated) GEAR U MODE U BURST | SLEEP/STALL | PMC BURST |  |  |  |  | ACTIVATE |
|---|---|---|---|---|---|---|---|
|  | NoConfig Time |  |  |  |  |  |  |
|  |  | PACP_PWR req(X,1;Y,1) MK0,MK1 |  |  | PACP_PWR req(X,1;Y,1) |  | TActivate |
|  | SLEEP/STALL |  |  | MK0,MK1 PMC Burst |  | MK2,FLR | ACTIVATE |
|  | NoConfig Time (activated) |  |  |  |  |  |  |
|  |  |  | PACP_PWR req(X,1;Y,1) |  | PACP_PWR req(X,1;Y,1) |  |  |


| SLEEP | RCT PMC BURST SaveConfig PACP_PWR req(X,1;Y,1) MK0,MK1 configure (X) M-Ctrl-CfgReady.request RCT DUMMY BURST HIBERN8 |  |  | BURST/ ADAPT GEAR X MODE X |
|---|---|---|---|---|
|  |  |  |  |  |
| Save Config |  |  |  |  |
| PWM-G1 SLEEP |  |  |  |  |
|  |  |  |  |  |
| Save Config PWM-G1 |  | MK0,FLR ACTIVATE | FLR sequence configure (X, H8) RCT LRST SLEEP PMC BURST Save TActivat PACP_PWR Config e cnf(OK) PWM-G1 MK0,MK1 MK2,FLR configure (Y) RCT ACTIV SLEEP DUMMY BURST M-RX SAVE, mismatching configuration LRST ATE Save FLR sequence | HIBERN8 BURST/ ADAPT GEAR Y MODE Y DIF-Z M-Ctrl-CfgReady.request SaveConfig M-Ctrl-CfgReady.request THibern8_ Enter_RX |
|  |  |  |  | DIF-Z GEAR Y MODE Y HIBERN8 Config PWM-G1 MK0,FLR MK2,FLR configure (Y, H8) M-Ctrl-CfgReady.request |


| SLEEP/STALL NoConfig Time | PMC BURST corrupted PACP_ corrupted PACP_ PWR_cnf PWR_cnf MK0,MK1 MK0,MK1 MK2,FLR PMC BURST |  |  | ACTIVATE | TActivat |
|---|---|---|---|---|---|
|  |  |  |  |  |  |
|  |  |  |  |  | e |
| SLEEP/STALL |  |  |  | M-RX SAVE, mismatching configuration | ACTIV ATE |
| NoConfig Time |  | corrupted PACP_ PWR_cnf | corrupted PACP_ PWR_cnf |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  | PWM-G1 MK2,FLR MK0,MK1 MK0,MK1 |


|  |  |
|---|---|
|  | SaveConfig |
|  | RCT THibern8_ Enter_RX |
| FLR sequence DIF-Z |  |


| BURST M-RX 0 (activated) GEAR U MODE U BURST | SLEEP/STALL | RCT PMC BURST |  |  |  |  | ACTIVATE |  | LRST PWM-G1 | SLEEP | RCT PMC BURST SaveConfig PACP_PWR req(X,1;Y,1) MK0,MK1 configure (X) M-Ctrl-CfgReady.request RCT M-RX configured to HIBERN8, mismatching configuration |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  | NoConfig Time | PACP_PWR req(X,1;Y,1) MK0,MK1 |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  | PACP_PWR req(X,1;Y,1) |  | TActivate |  |  | Save Config |  |  |
|  | SLEEP/STALL |  | configure (X) M-Ctrl-CfgReady.request | MK0,MK1 configure (X) M-Ctrl-CfgReady.request PMC BURST |  | MK2,FLR RCT |  |  |  |  |  |  |
| NoConfig Time M-RX 1 PACP_PWR req(X,1;Y,1) (activated) MK0,MK1 GEAR U configure (X, H8) MODE U M-Ctrl-CfgReady.request BURST SLEEP/STALL NoConfig M-TX 0 Time (activated) GEAR V MODE V HIBERN8 ACTIVATE TActivate M-TX 1 DIF-Z (activated) GEAR V MODE V |  |  | M-Ctrl-CfgReady.request |  |  | configure (X, H8) | MK2,FLR RCT |  |  | MK0,FLR PWM-G1 |  | DIF-Z HIBERN8 configure (X, H8) M-Ctrl-CfgReady.request RCT LRST SLEEP PMC BURST Save TActivat PACP_PWR SaveConfig Config e cnf(OK) PWM-G1 GEAR Y MK0,MK1 MK2,FLR configure (Y) MODE Y M-Ctrl-CfgReady.request RCT ACTIV LRST SLEEP DUMMY BURST THibern8_ ATE Enter_TX Save DIF-Z FLR sequence Config MK0,FLR MK2,FLR HIBERN8 configure (Y, H8) |
|  |  |  |  |  | PACP_PWR req(X,1;Y,1) MK0,MK1 |  |  |  |  |  |  | FLR sequence |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | PMC BURST PACP_ PACP_ PWR_cnf(OK) PWR_cnf(OK) MK0,MK1 MK2,FLR configure (Y) M-Ctrl-CfgReady.request |  |  |  |  | ACTIVATE |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | RCT |  |  |  |  |
|  |  |  | PMC BURST PACP_ PACP_ PWR_cnf(OK) PWR_cnf(OK) MK0,FLR MK2,FLR configure (Y, H8) |  |  |  |  | HIBERN8 THibern8_ Enter_TX |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 114 — Dual to Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.8)](images/fig-114.png)

**Figure 114 — Dual to Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.8)**

310

| BURST (activated) GEAR U MODE U BURST | SLEEP/STALL | PMC BURST |  |  |  |  |  | ACTIVATE |
|---|---|---|---|---|---|---|---|---|
|  | NoConfig Time |  |  | PACP_PWR req(X,1;Y,1) |  |  |  |  |
|  |  | PACP_PWR req(X,1;Y,1) MK0,MK1 |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | TActivate |
|  | SLEEP/STALL |  |  |  | PMC Burst |  | MK2,FLR | ACTIVATE |
|  | NoConfig Time (activated) |  |  |  |  |  |  |  |
|  |  |  | PACP_PWR req(X,1;Y,1) |  |  | PACP_PWR req(X,1;Y,1) |  |  |


| SLEEP Save | RCT PMC BURST SaveConfig PACP_PWR req(X,1;Y,1) MK0,MK1 configure (X) M-Ctrl-CfgReady.request RCT DUMMY BURST HIBERN8 |  |  | BURST GEAR X MODE X |
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
| Config |  |  |  |  |
| PWM-G1 SLEEP |  |  |  |  |
|  |  |  |  |  |
| Save Config PWM-G1 |  | MK0,FLR ACTIVATE | FLR sequence configure (X, H8) RCT LRST SLEEP PMC BURST Save TActivat PACP_PWR Config e cnf(OK) PWM-G1 MK0,MK1 MK2,FLR configure (Y) RCT ACTIV SLEEP DUMMY BURST M-Rx SAVE, mismatching configuration LRST ATE Save FLR sequence | BURST GEAR Y MODE Y DIF-Z HIBERN8 M-Ctrl-CfgReady.request SaveConfig M-Ctrl-CfgReady.request THibern8_ Enter_RX |
|  |  |  |  | DIF-Z HIBERN8 Config PWM-G1 MK0,FLR MK2,FLR configure (Y, H8) M-Ctrl-CfgReady.request |


| SLEEP/STALL NoConfig Time | PMC BURST corrupted PACP_ corrupted PACP_ PWR_cnf PWR_cnf MK0,MK1 MK2,FLR PMC BURST |  |  | ACTIVATE | TActivat |
|---|---|---|---|---|---|
|  |  |  |  |  |  |
|  |  |  |  |  | e |
| SLEEP/STALL |  |  |  | M-Rx SAVE, mismatching configuration | ACTIV ATE |
| NoConfig Time |  | corrupted PACP_ PWR_cnf | corrupted PACP_ PWR_cnf |  |  |
|  |  |  |  |  |  |
|  |  |  |  |  | PWM-G1 MK2,FLR MK0,MK1 |


| BURST M-RX 0 (activated) GEAR U MODE U BURST | SLEEP/STALL | RCT PMC BURST |  |  |  |  | ACTIVATE |  | LRST PWM-G1 | SLEEP RCT |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  | NoConfig Time | PACP_PWR req(X,1;Y,1) MK0,MK1 |  |  |  |  |  |  |  |  | PMC BURST PACP_PWR req(X,1;Y,1) MK0,MK1 configure (X) M-Ctrl-CfgReady.request RCT M-RX configured to HIBERN8, mismatching configuration |  |
|  |  |  |  |  | PACP_PWR req(X,1;Y,1) |  | TActivate |  |  | Save Config |  |  |
|  | SLEEP/STALL |  | configure (X) M-Ctrl-CfgReady.request | configure (X) M-Ctrl-CfgReady.request PMC BURST |  | MK2,FLR RCT |  |  |  |  |  |  |
| NoConfig Time M-RX 1 PACP_PWR req(X,1;Y,1) (activated) MK0,MK1 GEAR U configure (X, H8) MODE U M-Ctrl-CfgReady.request BURST SLEEP/STALL NoConfig M-TX 0 Time (activated) GEAR V MODE V HIBERN8 ACTIVATE TActivate M-TX 1 DIF-Z (activated) GEAR V MODE V |  |  | M-Ctrl-CfgReady.request |  |  | configure (X, H8) | MK2,FLR RCT |  |  | MK0,FLR PWM-G1 |  | configure (X, H8) M-Ctrl-CfgReady.request LRST SLEEP PMC BURST Save TActivat PACP_PWR Config e cnf(OK) PWM-G1 MK0,MK1 configure (Y) M-Ctrl-CfgReady.request ACTIV LRST SLEEP DUMMY BURST ATE Save FLR sequence Config MK0,FLR configure (Y, H8) |
|  |  |  |  |  | PACP_PWR req(X,1;Y,1) |  |  |  |  |  |  | FLR sequence |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | PMC BURST PACP_ PACP_ PWR_cnf(OK) PWR_cnf(OK) MK0,MK1 MK2,FLR configure (Y) M-Ctrl-CfgReady.request |  |  |  |  | ACTIVATE |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | RCT |  |  |  |  |
|  |  |  | PMC BURST PACP_ PACP_ PWR_cnf(OK) PWR_cnf(OK) MK0,FLR MK2,FLR configure (Y, H8) |  |  |  |  | HIBERN8 THibern8_ Enter_TX |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 115 — Dual to Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.61)](images/fig-115.png)

**Figure 115 — Dual to Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.61)**

311

| BURST (activated) GEAR U MODE U | SLEEP/STALL NoConfig Time | PMC BURST PACP_PWR req(U,1;V,1) MK0,MK1 MK2,FLR HIBERN8 | ACTIVATE |
|---|---|---|---|
|  |  |  | TActivate |
|  |  |  |  |
|  |  |  |  |
|  |  |  | ACTIVATE |
|  | DIF-Z (inactive) |  |  |


|  |  |  |
|---|---|---|
|  | RCT HIBERN8 |  |
|  |  | DIF-Z |
| FLR sequence |  |  |
|  |  | BURST/ ADAPT GEAR V MODE V MK0,FLR HIBERN8 configure (U, H8) M-Ctrl-CfgReady.request RCT ACTIVATE LRST SLEEP PMC BURST Save TActivat PACP_PWR SaveConfig Config e cnf(OK) PWM-G1 MK0,MK1 MK2,FLR configure (V) M-Ctrl-CfgReady.request RCT ACTIV SLEEP DUMMY BURST THibern8_ LRST ATE Enter_RX Save FLR sequence |
|  |  | DIF-Z HIBERN8 Config PWM-G1 MK2,FLR MK0,FLR configure (V, H8) M-Ctrl-CfgReady.request |



| SLEEP/STALL NoConfig Time | RCT PMC BURST |  |  | ACTIVATE |
|---|---|---|---|---|
|  | PACP_PWR req(U,1;V,1) MK0,MK1 HIBERN8 |  |  |  |
|  |  |  |  | TActivate |
| GEAR U MODE U |  | configure (U) M-Ctrl-CfgReady.request | MK2,FLR RCT | ACTIVATE |
| DIF-Z |  |  |  |  |


|  |  |  |
|---|---|---|
|  |  | RCT HIBERN8 |
|  |  |  |
| FLR sequence | DIF-Z |  |


![Figure 116 — PA_INIT Single Lane (UniPro v1.8 <-> v1.8)](images/fig-116.png)

**Figure 116 — PA_INIT Single Lane (UniPro v1.8 <-> v1.8)**

312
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
