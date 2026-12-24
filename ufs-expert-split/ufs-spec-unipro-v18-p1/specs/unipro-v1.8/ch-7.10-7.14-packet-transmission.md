---
spec: UniPro
spec_version: "v1.8"
section: "7.10-7.14"
title: "7.10 Packet Transmission ... 7.14 Management Information Base and Protocol Constants"
parent_sections: ["7 Network Layer (L3)"]
pdf_pages: "230-233"
printed_pages: "208-211"
has_tables: true
figures: []
---

# 7.10 Packet Transmission

A source Device shall transmit N_SDUs in the order in which they arrived at the local TCx N_SAP. For the transmission of Packets the following operations shall be performed in the order listed below:
- The correct N_PDU type shall be determined according to the rules defined in Section 7.8.3
- The selected N_PDU shall be composed by means of the N_PDU composition feature and in
accordance to the encoding rules defined in Section 7.8.2
- The present header fields shall be computed and shall be set accordingly
- The Payload field shall be filled with the given user-data

### 7.11 Packet Reception

Upon the reception of a Packet the following operations shall be performed in the following order:
- The received N_PDU shall be decomposed by means of the N_PDU decomposition feature
involving the header format analysis feature and in accordance to Section 7.8.2
- The type of the N_PDU shall be recovered
- The present header fields shall be recovered
- The DeviceIDOffset shall be decoded according to the formula given in Section 7.9.3
- The user-data shall be obtained from the Payload field
- If N_DeviceID_valid is TRUE, the DestDeviceID_Enc shall be checked against the N_DeviceID
to ensure that the Packet arrived at the correct destination. If the DestDeviceID_Enc is greater than or equal to N_DeviceID, the Packet shall be accepted, otherwise it shall be discarded. If N_DeviceID_valid is FALSE, this check is not performed.
- The user-data shall be indicated to the Network Service User by means of the corresponding
Service Primitives according to Section 7.6.1 and with accordingly set parameters. Upon any exception listed in Section 7.9.4 the Discard N_PDU feature shall be performed.

### 7.12 Long Header Trap

Currently, UniPro provides support for Layer 3 short headers. In future releases, Layer 3 Long Header support will be added. The Long Header Trap is a feature that allows a UniPro implementation to be extended, e.g., in software, to support future Layer 3 Long Header Packets and the features based on them, such as Configuration. The Long Header Trap will be discontinued when Layer 3 Long Header support is added to the UniPro Specification. The Long Header Trap transmitter forwards Packets from the Layer 3 extension to Layer 2 without modification. A Packet received from a Layer 3 extension shall have the L3s bit set to ‘0’, and shall conform to the Layer 3 Long Header Packet format as defined in future versions of UniPro. The arbitration process between Short Header Packets and Long Header Packets is unspecified. However, the process shall guarantee Short Header progress. When the Long Header Trap receiver receives a L2 payload from Layer 2 with the L3s bit set to ‘0’, it shall forward the unmodified L2 payload to the Layer 3 extension. The flow of incoming Short Header Packets shall not be affected by the Long Header Trap. That is, if Layer 3 waits for the N_DATA_LHDR_TRAP.rsp_L from the Layer 3 extension, any incoming Short Header Packet, i.e., with L3s bit set to ‘1’, shall be processed immediately. Any incoming Long Header Packet, i.e., with L3s bit set to ‘0’, shall be either dropped or stored outside the Short Header Packet processing path. When a Long Header Packet is dropped, the N_LM_DISCARD.ind primitive is issued with L3DiscardCode equal to LHDR_TRAP_PACKET_DROPPING.

### 7.13 Network Layer and Data Link Layer Interaction

The generation of a N_DATA_SHDR.req results in the generation of a corresponding Data Link Layer- specific DL_DATA.req by the accordant Network Layer TCx Entity, in case:
- The Packet processing for transmission has been performed successfully
- The Service Primitives are called correctly, i.e. the parameters are in the defined valid range
The receipt of a Data Link Layer-specific DL_DATA.ind associated with delivery of a data unit shall cause the involved Network Layer TCx Entity, i.e. TC0 or TC1, to generate an N_DATA_SHDR.ind, in case:
- The Packet processing for reception has been performed successfully
- The discard N_PDU feature has not been performed

### 7.14 Management Information Base and Protocol Constants

Table 64 and Table 66 show the Network Layer Attributes. Table 65 lists the Protocol Constants used by the protocol specification and defines valid values for the Attributes. All Network Layer Attributes should be readable. At reset, a settable Attribute shall be reset to its corresponding static value, if one exists, or to its Reset Value otherwise. See Section 9 for more details.


**Table 64 — Network Layer (gettable, settable) Attributes**
| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value | Notes |
|---|---|---|---|---|---|---|---|---|
| N_DeviceID | 0x3000 | Local DeviceID used for checking the DestDeviceID_Enc field in the Network Layer Header (see Section 7.9.3 and Section 7.9.4 for more details). This Attribute is retained during hibernation. | Integer | – | 0 to N_MaxDeviceID |  | 0 | – |
| N_DeviceID_valid | 0x3001 | Specifies whether N_DeviceID Attribute value is valid, and turns on the checking of the DestDeviceID_Enc field in the Network Layer Header (see Section 7.9.3 and Section 7.9.4 for more details). This Attribute is retained during hibernation. | Boolean | – | TRUE=1 FALSE=0 |  | FALSE | – |



**Table 65 — Network Layer Protocol Constants**
| Attribute | Description | Type | Unit | Value | Notes |
|---|---|---|---|---|---|
| N_MaxPacketSize | Maximum Packet Size (PDU size) | Integer | Byte | N_MTU + N_MaxHdrSize | – |
| N_MaxHdrSize | Maximum L3 header size | Integer | Byte | 1 | – |
| N_MTU | Network Layer Maximum Transfer Unit | Integer | Byte | T_MaxSegmentSize | – |
| N_MaxDeviceIDOffset | Maximum DeviceID offset | Integer | – | 63 | – |
| N_MaxDeviceID | Maximum DeviceID | Integer | – | 127 | – |



**Table 66 — Network Layer (gettable, static) Attributes**
| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) |
|---|---|---|---|---|---|
| N_TC0TxMaxSDUSize | 0x3020 | Maximum transmit payload (SDU) size per Packet for TC0. | Integer | Byte | 1 to N_MTU |
| N_TC1TxMaxSDUSize | 0x3021 | Maximum transmit payload (SDU) size per Packet for TC1. | Integer | Byte | 1 to N_MTU |

210
