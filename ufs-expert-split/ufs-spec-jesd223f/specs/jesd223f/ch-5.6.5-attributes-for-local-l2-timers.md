---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.6.5"
title: "5.6.5 Attributes for Local L2 Timers"
parent_sections: ["5 UFS Host Controller Register Interface", "5.6  UIC Command Registers"]
pdf_pages: "57-58"
printed_pages: "47-48"
has_tables: true
figures: []
---

# 5.6.5 Attributes for Local L2 Timers


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:00 | RW | 0 | Argument 3 (ARG3): This register contains the value for 3rd argument of the UIC command if applicable. The content of this field vary with UIC Command. Value UIC Command Bit[31:24] Bit[23:16] Bit[15:08] Bit[07:00] DME_GET MIBvalue_R DME_SET MIBvalue_W DME_PEER_GET MIBvalue_R DME_PEER_SET MIBvalue_W DME_POWERON Reserved DME_POWEROFF Reserved DME_ENABLE Reserved DME_RESET Reserved DME_ENDPOINTRESET Reserved DME_LINKSTARTUP Reserved DME_HIBERNATE_ENTER Reserved DME_HIBERNATE_EXIT Reserved DME_TEST_MODE Reserved |


| UIC Command | Value |  |  |  |
|---|---|---|---|---|
|  | Bit[31:24] | Bit[23:16] | Bit[15:08] | Bit[07:00] |
| DME_GET | MIBvalue_R |  |  |  |
| DME_SET | MIBvalue_W |  |  |  |
| DME_PEER_GET | MIBvalue_R |  |  |  |
| DME_PEER_SET | MIBvalue_W |  |  |  |
| DME_POWERON | Reserved |  |  |  |
| DME_POWEROFF | Reserved |  |  |  |
| DME_ENABLE | Reserved |  |  |  |
| DME_RESET | Reserved |  |  |  |
| DME_ENDPOINTRESET | Reserved |  |  |  |
| DME_LINKSTARTUP | Reserved |  |  |  |
| DME_HIBERNATE_ENTER | Reserved |  |  |  |
| DME_HIBERNATE_EXIT | Reserved |  |  |  |
| DME_TEST_MODE | Reserved |  |  |  |

The UniPro specification [MIPI-UNIPRO] defines DME attributes necessary for performing the UIC power mode change using the DME_SET primitives only. These attributes are accessible via DME_SET command as any other UIC-defined attributes. In this sub-clause, these attributes are collectively named DME LocalL2TimerData attributes. The DME LocalL2TimerData and PA_PWRModeUserData attributes and their behavior are equivalent to the LocalL2TimerData and RemoteL2TimerData parameters in the DME_POWERMODE.req primitive, and define the local and remote Layer 2 timer values for the next UIC power mode, respectively. Neither the DME LocalL2TimerData attributes, nor the PA_PWRModeUserData attributes have an immediate effect on the UIC stack. They are solely used to store the local and remote L2 timer values for the next UIC power mode. These values are used by UIC during the UIC power mode change triggered by setting the PA_PWRMode attribute, and are only committed to UIC if the UIC power mode change is successful. If the UIC power mode change fails, the previous L2 timer values are still used. As a result, using the DME LocalL2TimerData, PA_PWRModeUserData and PA_PWRMode attributes for changing the UIC power mode has an identical behavior to changing the UIC power mode using the DME_POWERMODE.req primitive. These attributes are in fact a way to implement the DME_POWERMODE.req primitive. In case of the UFS application it is mandatory to implement the informative Annex H as specified by [MIPI- UNIPRO].
