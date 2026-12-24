---
spec: UniPro
spec_version: "v1.8"
section: "9.3.1-9.3.3"
title: "9.3.1 UniPro Cold Reset ... 9.3.3 EndPointReset"
parent_sections: ["9 Device Management Entity (DME)", "9.3 DME Service Functionality and Features"]
pdf_pages: "287-288"
printed_pages: "265-266"
has_tables: true
figures: []
---

# 9.3.1 UniPro Cold Reset

| Reset Type | Reset Scope |  |  | Local Trigger | Remote Trigger | Results in Boot Procedure |
|---|---|---|---|---|---|---|
| UniPro Cold Reset | YES | YES | NO | POR, Application | – | YES |
| UniPro Warm Reset | YES | NO | NO | Application | – | YES |
| EndPointReset | NO | NO | YES | – | TRG_EPR | NO |

UniPro Cold Reset is the fundamental UniPro reset. It shall be triggered by any power-on reset (POR) event, or by the local Endpoint Application. It cannot be directly triggered by a Link Startup Sequence. The Cold Reset shall return all layers to their initial condition. All protocol state machines, timers, all Attributes including statistics, error counters and error flags shall be reset to their reset states and all data buffers shall be cleared. When the DME receives a DME_RESET.req from the DME User it shall reset the entire UniPro stack using the <layer-identifier>_LM_RESET.req primitives. The DME shall address the layers in bottom up order (L1.5 to L4). At the end of the Reset procedure the Link reaches the Disabled state. In the Disabled state the DME User can invoke the Boot procedure using the DME_ENABLE.req primitive (see Section 9.11.2), or move to the Off State using the DME_POWEROFF.req primitive. The Cold Reset is not intended to reset the local Application.

#### 9.3.2 UniPro Warm Reset

UniPro Warm Reset has a very similar effect as the Cold Reset, but shall not be triggered by a POR event. A UniPro Warm Reset may be triggered by the local Endpoint Application when an unrecoverable UniPro stack failure was detected. It may also be triggered by the DME User on reception of a DME_LINKLOST.ind, indicating that the peer Device has undergone a reset and has initiated the Link Startup Sequence (see Section 5.4.2.7). The Warm Reset shall return all layers to their initial condition. All protocol state machines, timers, and Attributes shall be reset to their reset states and all data buffers shall be cleared. The difference from Cold Reset is that status fields including statistics, error counters and error flags shall not be cleared. The Warm Reset is not intended to reset the local Application.

#### 9.3.3 EndPointReset

The EndPointReset is a means for the local Application to request the peer Endpoint Application to reset itself. It is essentially a remote trigger event (TRG_EPR) transferred across a UniPro Link. Sending this trigger event may be requested by the local Endpoint Application using the DME_ENDPOINTRESET.req primitive. The peer UniPort shall indicate the reception of this trigger event to its Endpoint Application. The resulting action performed by the peer Endpoint Application is optional. It may reset itself or may refuse to react to the trigger. If the Endpoint Application resets itself, it shall also apply a Warm Reset to its UniPort. If this action is not performed, the EndPointReset has no further effect on the UniPro stack. Mapping of ‘TRG_EPR’ to the PHY is defined in the PHY-specific Section 5.7.6.
