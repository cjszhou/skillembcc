---
spec: UniPro
spec_version: "v1.8"
section: "9.6.1-9.6.3"
title: "9.6.1 Issuing the Request ... 9.6.3 Completion"
parent_sections: ["9 Device Management Entity (DME)", "9.6 DME Power Mode Change"]
pdf_pages: "293-294"
printed_pages: "271-272"
has_tables: false
figures: []
---

# 9.6.1 Issuing the Request



The power mode configuration shall be given to the local PA Layer via LM SAP. All power mode related Attributes shall be set before activating the power mode change request, which is done by setting PA_PWRMode. The procedure in brief:
- Set the parameter values of the PA Layer Attributes using the PA_LM_SET.req primitive as
follows:
- for TX: PA_ActiveTxDataLanes, PA_TxGear, and PA_TxTermination
- for RX: PA_ActiveRxDataLanes, PA_RxGear, and PA_RxTermination
- PA_HSSeries
- If the return value of any PA_LM_SET.cnf_L primitive was not SUCCESS, the request has failed,
e.g. due to capability mismatch
- Set the PA_PWRMode using the PA_LM_SET.req primitive, where parameter TxPowerMode is
mapped to PA_PWRMode[b3:b0] and parameter RxPowerMode is mapped to PA_PWRMode[b7:b4].
- If the return values is SUCCESS, then the local PA Layer has accepted the request
- Wait for the PA_LM_PWR_MODE_CHANGED.ind primitive (see Section 5.4.1.7)

#### 9.6.2 Updating L2 Timer Values

The local PA Layer is informed with the PA_LM_PWR_MODE.ind primitive when the timer values in the L2 Layer can be updated. At that point, the L2 timers are stopped due to a request by the local PA Layer. There are two parameters in the PA_LM_PWR_MODE.ind primitive, PAResult and PAPowerModeUserData. Two scenarios are defined by the value of PAResult:
- PAResult is set to TRUE. This indicated that the power mode change request was created by the
local DME. In this case the second parameter is discarded, and the LocalL2TimerData parameter of the DME_POWERMODE.req primitive shall be used to program the L2 timers.
- PAResult is set to FALSE. This indicates that the power mode change request was created by a
peer DME. In this case the second parameter, PAPowerModeUserData, contains the content of the peer DME’s PA_PWRModeUserData Attribute and shall be used to program the L2 timers. The DME shall update the local L2 timer values using the DL_LM_SET.req primitives. When the DME has finished updating the local L2 timer values, it informs the local PA Layer to resume using the PA_LM_PWR_MODE.rsp_L primitive. This primitive contains a parameter, which carries the PA_PWRModeUserData information to the peer DME. In the current version of UniPro, the PAPowerModeUserData parameter in the PA_LM_PWR_MODE.rsp_L primitive shall be set to the reserved value. The local PA Layer informs the local L2 layer internally when the L2 timers can be re-started.

#### 9.6.3 Completion

If the power mode change request was accepted, the DME shall wait until the local PA Layer returns with the PA_LM_PWR_MODE_CHANGED.ind primitive. When the peer DME initiates the request, the local DME shall receive the primitive even though it did not issue the power mode change request. The PA_LM_PWR_MODE_CHANGED.ind primitive has a parameter indicating the result of the power mode change operation. Parameter values are defined in Table 9.
