---
spec: UniPro
spec_version: "v1.8"
section: "6.6.12"
title: "6.6.12 PHY Initialization Condition"
parent_sections: ["6 Data Link Layer (L2)", "6.6 Protocol Features"]
pdf_pages: "200-201"
printed_pages: "178-179"
has_tables: false
figures: []
---

# 6.6.12 PHY Initialization Condition

The PA_INIT.req shall be triggered if at least one of the following conditions is fulfilled:
- after reception of NAC Frame with the RReq bit set to ‘1’
- when FCx_PROTECTION_TIMER expires after being triggered by an AFCx Frame with CReq
bit set to ‘1’
- after TCx_REPLAY_TIMER expires
The PA_INIT.req may be triggered if at least one of the following conditions is fulfilled:
- before transmission of a NAC Frame with the RReq bit set to ‘0’
- after reception of a NAC Frame with the RReq bit set to ‘0’
If PA_INIT.req is successful, then a NAC Frame shall be sent, and the Data Link Layer continues operations. If PA_INIT.cnf_L with PAResult set to FALSE is received, autonomous error recovery is exhausted and a fatal error is assumed to have occurred. In this case, the DL should notify the DME using DL_LM_ERROR.ind( PA_INIT_ERROR ). Once this notification has been issued, the Data Link Layer is blocked and a NAC Frame cannot be sent.
Upon reception of the DL_LM_ERROR.ind the DME should notify the Application using DME_ERROR.ind( DL, PA_INIT_ERROR ). Upon reception of DME_ERROR.ind( DL, PA_INIT_ERROR ) by the Application, the Application should reset the UniPro stack as this condition is a fatal error.
