---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.6.3-5.6.4"
title: "5.6.3 Offset 98h: UICCMDARG2 – UIC Command Argument 2 ... 5.6.4 Offset 9Ch: UICCMDARG3 – UIC Command Argument 3"
parent_sections: ["5 UFS Host Controller Register Interface", "5.6  UIC Command Registers"]
pdf_pages: "56-57"
printed_pages: "46-47"
has_tables: true
figures: []
---

# 5.6.3 Offset 98h: UICCMDARG2 – UIC Command Argument 2


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:00 | RW | 0 | Argument 2 (ARG2): This register contains the value for 2nd argument of the UIC command if applicable. The content of this field vary with UIC Command. Value UIC Command Bit[31:24] Bit[23:16] Bit[15:08] Bit[07:00] Reserved Reserved Reserved ConfigResultCode DME_GET DME_SET Reserved Reserved AttrSetType ConfigResultCode DME_PEER_GET Reserved Reserved Reserved ConfigResultCode Reserved Reserved AttrSetType ConfigResultCode DME_PEER_SET Reserved GenericErrorCode DME_POWERON Reserved GenericErrorCode DME_POWEROFF Reserved GenericErrorCode DME_ENABLE DME_RESET Reserved Reserved GenericErrorCode DME_ENDPOINTRESET Reserved GenericErrorCode DME_LINKSTARTUP Reserved GenericErrorCode DME_HIBERNATE_ENTER DME_HIBERNATE_EXIT Reserved GenericErrorCode Reserved GenericErrorCode DME_TEST_MODE |


| UIC Command | Value |  |  |  |
|---|---|---|---|---|
|  | Bit[31:24] | Bit[23:16] | Bit[15:08] | Bit[07:00] |
| DME_GET | Reserved | Reserved | Reserved | ConfigResultCode |
| DME_SET | Reserved | AttrSetType | Reserved | ConfigResultCode |
| DME_PEER_GET | Reserved | Reserved | Reserved | ConfigResultCode |
| DME_PEER_SET | Reserved | AttrSetType | Reserved | ConfigResultCode |
| DME_POWERON | Reserved |  |  | GenericErrorCode |
| DME_POWEROFF | Reserved |  |  | GenericErrorCode |
| DME_ENABLE | Reserved |  |  | GenericErrorCode |
| DME_RESET | Reserved |  |  |  |
| DME_ENDPOINTRESET | Reserved |  |  | GenericErrorCode |
| DME_LINKSTARTUP | Reserved |  |  | GenericErrorCode |
| DME_HIBERNATE_ENTER | Reserved |  |  | GenericErrorCode |
| DME_HIBERNATE_EXIT | Reserved |  |  | GenericErrorCode |
| DME_TEST_MODE | Reserved |  |  | GenericErrorCode |

AttrSetType: Indicates whether the attribute value (AttrSet = NORMAL) or the attribute non-volatile reset value (STATIC) setting is requested. See MIPI UniPro Specification for the details of the AttrSetType parameter. ConfigResultCode: Indicates the result of the UIC configuration command request. It is valid after host controller has set the IS.UCCS bit to ’1’. See MIPI UniPro Specification for the details of the ConfigResultCode parameter.

| Value | Definition |
|---|---|
| 00h | SUCCESS |
| 01h | INVALID_MIB_ATTRIBUTE |
| 02h | INVALID_MIB_ATTRIBUTE_VALUE |
| 03h | READ_ONLY_MIB_ATTRIBUTE |
| 04h | WRITE_ONLY_MIB_ATTRIBUTE |
| 05h | BAD_INDEX |
| 06h | LOCKED_MIB_ATTRIBUTE |
| 07h | BAD_TEST_FEATURE_INDEX |
| 08h | PEER_COMMUNICATION_FAILURE |
| 09h | BUSY |
| 0Ah | DME_FAILURE |
| 0Bh-FFh | Reserved |

GenericErrorCode: Indicates the result of the UIC control command request. It is valid after host controller has set the IS.UCCS bit to ’1’. See MIPI UniPro Specification for the details of the GenericErrorCode parameter.

| Value | Definition |
|---|---|
| 0h | SUCCESS |
| 1h | FAILURE |
| 2h-FFh | Reserved |


#### 5.6.4 Offset 9Ch: UICCMDARG3 – UIC Command Argument 3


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

MIBvalue_R: Indicates the value of the attribute as returned by the UIC command returned. It is valid after host controller has set the IS.UCCS bit to ’1’. See MIPI UniPro Specification for the details of the MIBvalue parameter. MIBvalue_W: Indicates the value of the attribute to be set. See MIPI UniPro Specification for details of the MIBvalue parameter.
