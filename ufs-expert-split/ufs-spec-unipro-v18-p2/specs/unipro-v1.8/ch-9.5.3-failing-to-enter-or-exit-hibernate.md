---
spec: UniPro
spec_version: "v1.8"
section: "9.5.3"
title: "9.5.3 Failing to Enter or Exit Hibernate"
parent_sections: ["9 Device Management Entity (DME)", "9.5 Hibernate"]
pdf_pages: "292-293"
printed_pages: "270-271"
has_tables: true
figures: []
---

# 9.5.3 Failing to Enter or Exit Hibernate


| DME_HIBERNATE_EXIT.cnf_L | WaitTActive WaitRxWake Idle PA_LM_HIBERNATE_EXIT.ind (PWR_LOCAL) |
|---|---|
|  |  |
| DL_LM_HIBERNATE_EXIT |  |
| N_LM_HIBERNATE_EXIT |  |
| T_LM_HIBERNATE_EXIT |  |


|  |  |
|---|---|
| WaitTActive Idle | PA_LM_HIBERNATE_EXIT.ind (PWR_REMOTE) |
|  |  |
|  | DL_LM_HIBERNATE_EXIT |
|  | N_LM_HIBERNATE_EXIT |
|  | T_LM_HIBERNATE_EXIT |

The DME sends confirmation of a hibernate or un-hibernate request to the Application. The Application is responsible for handling failures to hibernate or un-hibernate the Link. Upon failure, the Application should retry the request, or retry the request then perform a Link initialization. The Application can also only perform a Link initialization. In all cases, the DME should report persistent failure to the Application.
