---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "7.4"
title: "7.4 UIC Power Mode Change"
parent_sections: ["7 Theory of Operation"]
pdf_pages: "106-107"
printed_pages: "96-97"
has_tables: false
figures: ["24"]
---

# 7.4 UIC Power Mode Change

The UIC power mode change is performed using the DME_SET command to set UIC attributes. The UIC power mode change is an atomic operation, which means that these attributes need to be set according to certain rules as described subsequently in this sub-clause. One or more of the following attributes can be set as necessary:
- 
PA_ActiveTxDataLanes
- 
PA_ActiveRxDataLanes
- 
PA_TxGear
- 
PA_RxGear
- 
PA_TxTermination
- 
PA_RxTermination
- 
PA_HSSeries
- 
PA_PWRModeUserData
- 
PA_TxHsAdaptType
- 
DME_ Local_FC0ProtectionTimeOutVal
- 
DME_ Local_TC0ReplayTimeOutVal
- 
DME_ Local_ AFC0ReqTimeOutVal
- 
DME_ Local_FC1ProtectionTimeOutVal
- 
DME_ Local_TC1ReplayTimeOutVal
- 
DME_ Local_ AFC1ReqTimeOutVal
- 
PA_PWRMode Currently, UFS uses TC0 only. Therefore, setting the following values are not needed:
- 
DME_ Local_FC1ProtectionTimeOutVal
- 
DME_ Local_TC1ReplayTimeOutVal
- 
DME_ Local_ AFC1ReqTimeOutVal Setting the PA_PWRMode attribute triggers the UIC power mode change. Therefore, PA_PWRMode shall be the last attribute to be set. The other attributes can be set in any order before PA_PWRMode. The UIC power mode change operation completes when IS.UPMS is set to ‘1’. If the IE.UPMSE is set, the UIC power mode change completion is also signaled by an interrupt. The status of the UIC power mode change is given by the value of HCS.UPMCRS. If HCS.UPMCRS is set to PWR_LOCAL, the UIC power mode change has completed with success. If HCS.UPMCRS is set to PWR_ERROR_CAP or PWR_FATAL_ERROR, the UIC power mode change has failed. HCS.UPMCRS cannot be set to PWR_REMOTE or PWR_BUSY, as these are associated to UIC power mode change requests from the UFS Device, which are not permitted in JESD220B. To guarantee the atomicity of the UIC power mode change operation, between the PA_PWRMode attribute is set with DME_SET and the Host Controller Interface sets IS.UPMS, the software shall not set the attributes listed above. Otherwise, the behavior is undefined as the Host Controller Interface is not required to prevent these attributes from being set during the UIC power mode change.

![Figure 24 — UIC Power Mode Change](images/fig-24.png)

**Figure 24 — UIC Power Mode Change**

