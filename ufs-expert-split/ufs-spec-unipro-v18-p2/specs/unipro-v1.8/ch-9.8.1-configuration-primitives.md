---
spec: UniPro
spec_version: "v1.8"
section: "9.8.1"
title: "9.8.1 Configuration Primitives"
parent_sections: ["9 Device Management Entity (DME)", "9.8 DME_SAP"]
pdf_pages: "295-301"
printed_pages: "273-279"
has_tables: true
figures: []
---

# 9.8.1 Configuration Primitives

The configuration primitives, GET and SET, of the DME provides the means to retrieve and store values, respectively, for the configuration Attributes found in the UniPro stack and in the underlying PHY Layer.


**Table 97 — DME_SAP Configuration Primitives**
| Name | Request | Indication | Local | Response Response | Local Confirm | Confirm |
|---|---|---|---|---|---|---|
| DME_GET | 9.8.1.1 | – | – | – | 9.8.1.2 | – |
| DME_SET | 9.8.1.3 | – | – | – | 9.8.1.4 | – |
| DME_PEER_GET | 9.8.1.5 | – | – | – | – | 9.8.1.6 |
| DME_PEER_SET | 9.8.1.7 | – | – | – | – | 9.8.1.8 |

After successful completion of the Link Startup procedure, or after entering PHY test mode, the DME shall have remote access to Attributes of the peer Device on the UniPro Link via the local PA Layer. Even if the capability to request the access to peer Device Attributes is optional for a single Device, at least one Device on each UniPro Link, usually the Host, needs this capability. Hence, a Host shall support the DME_PEER_GET.xxx and the DME_PEER_SET.xxx primitives. These primitives are optional for a Peripheral. Both Host and Peripheral shall support DME_GET.xxx and DME_SET.xxx. primitives.


**Table 98 — DME_SAP Configuration Primitive Parameters**
| Name | Type | Valid Range | Value | Description |
|---|---|---|---|---|
| AttrSetType | Enum | NORMAL | 0 | Select whether the actual value (NORMAL) or the Attribute’s non-volatile (STATIC) value is addressed |
|  |  | STATIC | 1 |  |
| MIBattribute | Integer | 0x0000 to 0xFFFF | – | The address of the MIBattribute |
| GenSelectorIndex | Integer | M-PHY: 0 to 2*PA_MaxDataLanes – 1 CPort: 0 to T_NumCPorts – 1 Test Feature: 0 to T_NumTestFeatures – 1 | – | Indicates the targeted M-PHY data lane orCPort or Test Feature when relevant |
| ConfigResultCode | Enum | SUCCESS | 0 | Indicates the result of the request (see further explanation in Table 99). |
|  |  | INVALID_MIB_ATTRIBUTE | 1 |  |
|  |  | INVALID_MIB_ATTRIBUTE_VALUE | 2 |  |
|  |  | READ_ONLY_MIB_ATTRIBUTE | 3 |  |
|  |  | WRITE_ONLY_MIB_ATTRIBUTE | 4 |  |
|  |  | BAD_INDEX | 5 |  |
|  |  | LOCKED_MIB_ATTRIBUTE | 6 |  |
|  |  | BAD_TEST_FEATURE_INDEX | 7 |  |
|  |  | PEER_COMMUNICATION_FAILURE | 8 |  |
|  |  | BUSY | 9 |  |
|  |  | DME_FAILURE | 10 |  |
| MIBvalue | Variable | – | –– | The value of the MIB Attribute. The MIB value size cannot exceed thirty-two bits |

Table 99 provides further explanation to the various Return Codes.


**Table 99 — ConfigResultCode Values**
| ConfigResultCode | Condition |
|---|---|
| SUCCESS | The request succeeds, i.e. the value or the reset value of the Attribute indicated by MIBattribute and SelectorIndex is set to the value of MIBvalue |
| INVALID_MIB_ATTRIBUTE | The MIBattribute value is invalid, or otherwise the Attribute indicated by MIBattribute and SelectorIndex is not implemented, or otherwise If AttrSetType is STATIC, the Attribute indicated by MIBattribute and SelectorIndex does not support setting its reset value |
| INVALID_MIB_ATTRIBUTE_VALUE | The Attribute indicated by MIBattribute and SelectorIndex exists and is settable (AttrSetType = NORMAL) or allows its reset value to be set (AttrSetType = STATIC), but the value of MIBvalue is outside of the implemented range, or outside of the valid value range, for the Attribute |
| READ_ONLY_MIB_ATTRIBUTE | The Attribute indicated by MIBattribute and SelectorIndex exists, but is not settable. This ConfigResultCode value shall only be used if AttrSetType is NORMAL |
| WRITE_ONLY_MIB_ATTRIBUTE | – |
| BAD_INDEX | The CPort indicated by T_LM_SET.req SelectorIndex is outside of the range of available CPorts |
| LOCKED_MIB_ATTRIBUTE | The Attribute indicated by MIBattribute and SelectorIndex exists and is settable, but it belongs to a CPort that is in the CONNECTED state. This ConfigResultCode value shall only be used if AttrSetType is NORMAL |
| BAD_TEST_FEATURE_INDEX | The value of T_LM_GET.req SelectorIndex is greater than, or equal to, T_NumTestFeatures |
| PEER_COMMUNICATION_FAILURE | PACP peer configuration protocol has encountered error |
| BUSY | Previous operation related to setting Attribute has not been completed, i.e. setting power mode or peer Device Attribute access |
| DME_FAILURE | This value shall be used if the DME fails to perform a GET or SET operation because the layer being addressed by the DME is in an inaccessible state |

The DME shall use a request/confirmation handshake for the GET and SET primitives. The DME User shall not issue a new request primitive before the previous one has terminated. Only the UniPro stack may delay a primitive processing and cause a BUSY condition. If not in PHY test mode, the Application shall complete DME configuration access into the local or peer PHY layer by issuing a DME Power Mode Change. If in PHY test mode, configuration follows the manual procedure described in Section 5.7.15.

##### 9.8.1.1 DME_GET.req

This primitive shall be used to request information from a specific Attribute identified by MIBattribute and, if relevant, the GenSelectorIndex. The GenSelectorIndex shall be interpreted either as a data PHY Lane index or CPort index or Test Feature index depending on the Attribute. For Attributes not associated with a GenSelectorIndex, the GenSelectorIndex shall be ignored. The semantics of this primitive are: DME_GET.req( MIBattribute, GenSelectorIndex ) When Generated This primitive is generated by the DME User to obtain information from a local Attribute of the UniPro stack. Effect on Receipt The DME determines which layer should be accessed and forwards the GET request to that layer. Addressing is done based on the MIBattribute and the GenSelectorIndex if relevant.

##### 9.8.1.2 DME_GET.cnf_L

This primitive reports the results of a GET request. The semantics of this primitive are: DME_GET.cnf_L( ConfigResultCode, MIBvalue ) When Generated This primitive is generated by the DME in response to the DME_GET.req primitive when the GET request is completed. If the ConfigResultCode is not SUCCESS, the MIBvalue shall be ignored, otherwise MIBvalue hold the value of the requested Attribute. The ConfigResultCode field includes a result code from the layer that was previously addressed using the DME_GET.req primitive (see Section 9.2.2). Effect on Receipt The DME User may generate a new DME_GET.req or DME_SET.req primitive.

##### 9.8.1.3 DME_SET.req

This primitive shall be used to set the value of a specific Attribute identified by MIBattribute and, if relevant, the GenSelectorIndex. The GenSelectorIndex shall be interpreted either as a data PHY Lane index or CPort index or Test Feature index depending of the Attribute. For Attributes not associated with a GenSelectorIndex, the GenSelectorIndex shall be ignored. The semantics of this primitive are: DME_SET.req( AttrSetType, MIBattribute, MIBvalue, GenSelectorIndex ) When Generated This primitive is generated by the DME User to set the value of a local Attribute of the UniPro stack or underlying PHY. Effect on Receipt The DME determines which layer should be accessed and forwards the SET request to that layer. Addressing is done based on the MIBattribute and GenSelectorIndex if relevant.

##### 9.8.1.4 DME_SET.cnf_L

This primitive shall be used to report the results of a SET request. The semantics of this primitive are: DME_SET.cnf_L( ConfigResultCode ) When Generated This primitive is generated when the layer has finished processing the SET request. The corresponding.cnf_L primitive serves to provide information on any errors that might have occurred, and also serves as a synchronizing handshake. The ConfigResultCode field includes a result code from the layer that was previously addressed using the DME_SET.req primitive (see Section 9.2.2). Effect on Receipt The DME User may generate a new DME_GET.req or DME_SET.req primitive.

##### 9.8.1.5 DME_PEER_GET.req

This primitive shall be supported by a Host and is optional for a Peripheral. However, if an implementation supports this primitive, it shall implement it as described in this section. This primitive shall be used to request information from a specific Attribute, in the peer Device, identified by MIBattribute and, if relevant, the GenSelectorIndex. The GenSelectorIndex shall be interpreted either as a data PHY Lane index or CPort index or Test Feature index depending of the Attribute. For Attributes not associated with a GenSelectorIndex, the GenSelectorIndex shall be ignored. The semantics of this primitive are: DME_PEER_GET.req( MIBattribute, GenSelectorIndex ) When Generated This primitive is generated by the DME User to obtain information from an Attribute located in the UniPro stack of the peer Device. Effect on Receipt The DME will forward the request to the local PA Layer by generating the PA_LM_PEER_GET.req primitive.

##### 9.8.1.6 DME_PEER_GET.cnf

This primitive shall be supported by a Host and is optional for a Peripheral. If the DME_PEER_GET.req primitive is supported by an implementation, it shall also support the DME_PEER_GET.cnf primitive as described in this section. This primitive reports the results of a GET request. The semantics of this primitive are: DME_PEER_GET.cnf( ConfigResultCode, MIBvalue ) When Generated This primitive is generated by the DME in response to the DME_PEER_GET.req primitive when the GET request is completed. If the ConfigResultCode is not SUCCESS, the MIBvalue shall be ignored, otherwise the MIBvalue hold the value of the requested Attribute.
Effect on Receipt The DME User may generate a new DME_PEER_GET.req or DME_PEER_SET.req primitive.

##### 9.8.1.7 DME_PEER_SET.req

This primitive shall be supported by a Host and is optional for a Peripheral. However, if an implementation supports this primitive, it shall implement it as described in this section. This primitive shall be used to set the MIBvalue value of a specific Attribute, of the peer Device, identified by MIBattribute and, if relevant, the GenSelectorIndex. The GenSelectorIndex shall be interpreted either as a data PHY Lane index or CPort index or Test Feature index depending of the Attribute. For Attributes not associated with a GenSelectorIndex, the GenSelectorIndex shall be ignored. The semantics of this primitive are: DME_PEER_SET.req( AttrSetType, MIBattribute, MIBvalue, GenSelectorIndex ) When Generated This primitive is generated by the DME User to set the value of an Attribute located in the UniPro stack or underlying PHY of the peer Device. Effect on Receipt The DME will forward the request to the local PA Layer by generating the PA_LM_PEER_SET.req primitive.

##### 9.8.1.8 DME_PEER_SET.cnf

This primitive shall be supported by a Host and is optional for a Peripheral. If the DME_PEER_SET.req primitive is supported by an implementation, it shall also support the DME_PEER_SET.cnf primitive as described in this section. This primitive shall be used to report the results of a PEER SET request. The semantics of this primitive are: DME_PEER_SET.cnf( ConfigResultCode ) When Generated This primitive is generated after the reception of the PA_LM_PEER_SET.cnf primitive. Effect on Receipt The DME User may generate a new DME_PEER_GET.req or DME_PEER_SET.req primitive.
