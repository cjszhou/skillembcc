---
spec: UniPro
spec_version: "v1.8"
section: "Annex A"
title: "Annex A Lane Management and Link Errors"
parent_sections: []
pdf_pages: "327-328"
printed_pages: "305-306"
has_tables: true
figures: ["110"]
---

# Annex A Lane Management and Link Errors

The following sections depict informative examples for the Lane Management of an attached M-Port in case of a Link Error. It is assumed that two Lanes are connected in every direction of the Link. The nomenclature of the PACP_PWR_req shown in all diagram is defined as PACP_PWR_req (X,n;Y,m) where X represents the new Link Gear, Mode, Termination, etc. request of the PowerMode change in the outbound direction, n is the number of Lanes in outbound direction, Y is the Link Gear, Mode, Termination, etc. request of the PowerMode change in the inbound direction, and m is the number of Lanes in inbound direction. Please note that for Figure 116, the Gear and Mode parameters and the number of Lanes set by PACP_PWR_req are identical to the initial Link state before PA_INIT. In all demonstrated cases, the assumed underlying Link Error is failed reception of a PACP_PWR_cnf frame from the peer. After a first M-PHY Burst with a failing PACP_PWR_req or PACP_PWR_cnf exchange, the local M-TX and the peer M-RX of a Link may leave the Burst being configured into different Modes or/and Gears. The subsequent Line-Reset exchange aims to break up that deadlock and repair the link. However, since M-PHY only responds to Line-Reset during M-PHY ACTIVE states, and not during HIBERN8, there is no guarantee that the Link can be recovered. The ability to recover depends in general on the robustness of the peer M-RX implementation to respond to unmatched local M-TX line states or unexpected M-TX Line signaling.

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
