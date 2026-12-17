---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "5.6.1-5.6.2"
title: "5.6.1 Offset 90h: UICCMD – UIC Command ... 5.6.2 Offset 94h: UICCMDARG1 – UIC Command Argument 1"
parent_sections: ["5 UFS Host Controller Register Interface", "5.6  UIC Command Registers"]
pdf_pages: "54-56"
printed_pages: "44-46"
has_tables: true
figures: []
---

# 5.6.1 Offset 90h: UICCMD – UIC Command

| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:08 | RO | 0 | Reserved. |
| 07:00 | RW | 0h | Indicate the Opcode of a UIC Command to be Command Opcode (CMDOP): dispatched to local UIC layer. When this register is set, the host controller shall take the values of UICCMDARGx as the corresponding parameters (input and output) that are a part of the UIC Command. Opcode O/M UIC Command Configuration<br>01h M DME_GET<br>02h M DME_SET<br>03h M DME_PEER_GET<br>04h M DME_PEER_SET<br>05h – 0Fh Reserved Control<br>10h O DME_POWERON<br>11h O DME_POWEROFF<br>12h M DME_ENABLE<br>13h Reserved<br>14h M DME_RESET<br>15h M DME_ENDPOINTRESET<br>16h M DME_LINKSTARTUP<br>17h M DME_HIBERNATE_ENTER<br>18h M DME_HIBERNATE_EXIT<br>19h Reserved<br>1Ah O DME_TEST_MODE<br>1Bh - FFh Reserved O/M: O = Optional, M = Mandatory. |


| Opcode | O/M | UIC Command |
|---|---|---|
| Configuration |  |  |
| 01h | M | DME_GET |
| 02h | M | DME_SET |
| 03h | M | DME_PEER_GET |
| 04h | M | DME_PEER_SET |
| 05h – 0Fh |  | Reserved |
| Control |  |  |
| 10h | O | DME_POWERON |
| 11h | O | DME_POWEROFF |
| 12h | M | DME_ENABLE |
| 13h |  | Reserved |
| 14h | M | DME_RESET |
| 15h | M | DME_ENDPOINTRESET |
| 16h | M | DME_LINKSTARTUP |
| 17h | M | DME_HIBERNATE_ENTER |
| 18h | M | DME_HIBERNATE_EXIT |
| 19h |  | Reserved |
| 1Ah | O | DME_TEST_MODE |
| 1Bh - FFh |  | Reserved O/M: O = Optional, M = Mandatory. |


#### 5.6.2 Offset 94h: UICCMDARG1 – UIC Command Argument 1


| Bit | Type | Reset | Description |
|---|---|---|---|
| 31:00 | RW | 0 | Argument 1 (ARG1): This register contains the value for 1st argument of the UIC command if applicable. The content of this field varies with the UIC Command (UICCMD). Value UIC Command Bit[31:24] Bit[23:16] Bit[15:08] Bit[07:00] DME_GET MIBattribute GenSelectorIndex DME_SET MIBattribute GenSelectorIndex DME_PEER_GET MIBattribute GenSelectorIndex DME_PEER_SET MIBattribute GenSelectorIndex DME_POWERON Reserved DME_POWEROFF Reserved DME_ENABLE Reserved DME_RESET Reserved ResetMode ResetLevel DME_ENDPOINTRESET Reserved DME_LINKSTARTUP Reserved DME_HIBERNATE_ENTER Reserved DME_HIBERNATE_EXIT Reserved Reserved DME_TEST_MODE |


| UIC Command | Value |  |  |  |
|---|---|---|---|---|
|  | Bit[31:24] | Bit[23:16] | Bit[15:08] | Bit[07:00] |
| DME_GET | MIBattribute |  | GenSelectorIndex |  |
| DME_SET | MIBattribute |  | GenSelectorIndex |  |
| DME_PEER_GET | MIBattribute |  | GenSelectorIndex |  |
| DME_PEER_SET | MIBattribute |  | GenSelectorIndex |  |
| DME_POWERON | Reserved |  |  |  |
| DME_POWEROFF | Reserved |  |  |  |
| DME_ENABLE | Reserved |  |  |  |
| DME_RESET | Reserved |  | ResetMode | ResetLevel |
| DME_ENDPOINTRESET | Reserved |  |  |  |
| DME_LINKSTARTUP | Reserved |  |  |  |
| DME_HIBERNATE_ENTER | Reserved |  |  |  |
| DME_HIBERNATE_EXIT | Reserved |  |  |  |
| DME_TEST_MODE | Reserved |  |  |  |

MIBattribute: Indicates the ID of the attribute of the requested. See MIPI UniPro Specification for the details of the MIBattribute parameter. GenSelectorIndex: Indicates the targeted M-PHY data lane or CPort or Test Feature when relevant. See MIPI UniPro Specification for the details of the GenSelectorIndex parameter.

| Layer | Valid Range |
|---|---|
| L1 | 0 to 2*PA_MaxDataLanes – 1 |
| L4 / CPort | 0 to T_NumCPorts – 1 |
| L4 / Test Feature | 0 to T_NumTestFeatures – 1 |

ResetMode: Indicates the link startup mode. See MIPI UniPro Specification for the details of the ResetMode parameter.

| Value | Definition |
|---|---|
| 00h | LS Mode |
| 01h | HS Mode |
| 02h-FFh | Reserved |

ResetLevel: Indicates the reset type. See MIPI UniPro Specification for the details of the ResetLevel parameter.

| Value | Definition |
|---|---|
| 00h | Cold Reset |
| 01h | Warm Reset |
| 02h-FFh | Reserved |

