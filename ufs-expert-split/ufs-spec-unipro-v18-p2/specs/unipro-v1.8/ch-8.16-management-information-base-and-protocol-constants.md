---
spec: UniPro
spec_version: "v1.8"
section: "8.16"
title: "8.16 Management Information Base and Protocol Constants"
parent_sections: ["8 Transport Layer (L4)"]
pdf_pages: "281-285"
printed_pages: "259-263"
has_tables: true
figures: []
---

# 8.16 Management Information Base and Protocol Constants

Table 92 and Table 94 show the Transport Layer Attributes. Table 93 lists the Protocol Constants used within the protocol specification and within the Configuration and Capability Attributes. All Transport Layer Attributes should be readable. At reset, a settable Attribute shall be reset to its corresponding static Attribute, if one exists, and to the Reset Value otherwise. See Section 9 for more details.


**Table 92 — Transport Layer (gettable, settable) Attributes**
| Attribute | Attribute ID | Description | Type | Units | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| Needed per CPort (Connection Parameters) |  |  |  |  |  |  |  |
| T_PeerDeviceID | 0x4021 | DeviceID of the peer CPort, which is used to compute the DestDeviceID_Enc field in the Network Layer Header | Integer | – | 0 to N_MaxDeviceID |  | Any |
| T_PeerCPortID | 0x4022 | CPortID of the peer CPort, which is used to compute the DestCPortID_Enc of the Transport Layer and the DestDeviceID_Enc field in the Network Layer Header | Integer | – | 0 to T_MaxCPortID |  | Any |

259

| Attribute | Attribute ID | Description | Type | Units | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| Needed per CPort (Connection Parameters) |  |  |  |  |  |  |  |
| T_ConnectionState | 0x4020 | State of the Connection IDLE: The connection is inactive in both di- rections CONNECTED: The connection is active in both directions PREPARE: The L4 behaves as if T_Connec- tionState==IDLE for service requests from the Application Layer, and acts as if T_Con- nectionState==CONNECTED for Service processing from the L3 to the Application CPort-related MIBattributes other than T_Connec- tionState can only be changed during T_Connec- tionState == IDLE, they are locked and cannot be changed, when T_ConnectionState==PREPARE or T_ConnectionState == CONNECTED | Enum | – | IDLE=0 CONNECTED =1 PREPARE=2 | IDLE=0 CONNECTED =1 | IDLE |
| T_TrafficClass | 0x4023 | Traffic Class of current Connection, which determines the value of the TC field in the Data Link Layer Header. | Integer | – | 0, 1 | Supported Traffic Class(es) | Any |
| T_ProtocolID1 | 0x4024 | ProtocolID value of the current Connection | Integer | – | 0 to 65535 |  | 0 |
| T_CPortFlags | 0x4025 | CPort control register: b0: End-to-End Flow Control (E2EFC) b1: Controlled Segment Dropping (CSD_n) b2: CPort Safety Valve (CSV_n) | 3-bit word | – | All | 6, 2 | Any |
| T_TxTokenValue | 0x4026 | Value of a E2E FC Token transmitted | Integer | Bytes | 32, 64, 128, … 16777216 (powers of 2 only) |  | 32 |
| T_RxTokenValue | 0x4027 | Value of a E2E FC Token received | Integer | Bytes | 32, 64, 128, … 16777216 (powers of 2 only) |  | 32 |
| T_LocalBufferSpace2 | 0x4028 | Amount of local buffer space as tracked by the local CPort | Integer | Bytes | 0 to T_MaxE2EFCCredits |  | 0 |
| T_PeerBufferSpace2 | 0x4029 | Conservative value of the amount of buffer space at the peer CPort | Integer | Bytes | 0 to T_MaxE2EFCCredits |  | 0 |

260

| Attribute | Attribute ID | Description | Type | Units | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| Needed per CPort (Connection Parameters) |  |  |  |  |  |  |  |
| T_CreditsToSend2 | 0x402A | Amount of space in the local buffer that has not been communicated to the peer destination port yet | Integer | Bytes | 0 to T_MaxE2EFCCredits |  | 0 |
| T_CPortMode | 0x402B | CPort Mode When set to CPORT_APPLICATION, the CPort is used by the Application. When set to CPORT_UNDER_TEST, the CPort is used by the Transport Layer Test Feature. | Enum |  | CPORT_APPLICATION = 1 CPORT_UNDER_TEST = 2 |  | CPORT_APPLI CATION |

1. Reserved for future use. 2. The value of this Attribute is dynamic. 261


**Table 93 — Transport Layer Protocol Constants**
| Attribute | Description | Type | Units | Value |
|---|---|---|---|---|
| T_MaxSegmentSize | Maximum Segment Size (T_PDU size) | Integer | Byte | T_MTU + T_MaxHdrSize |
| T_MaxHdrSize | Maximum L4 header size | Integer | Byte | 1 |
| T_MTU | Transport Layer Maximum Transfer Unit | Integer | Byte | 272 |
| T_MaxCPortID | Maximum value of CPortID | Integer | – | 2047 |
| T_MaxE2EFCCredits | Maximum number of E2E FC credits | Integer | Byte | 4294967295 |



**Table 94 — Transport Layer (gettable, static) Attributes**
| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) |
|---|---|---|---|---|---|
| T_NumCPorts | 0x4000 | Number of available CPorts | Integer | CPorts | 1 to T_MaxCPortID+1 |
| T_NumTestFeatures1 | 0x4001 | Number of available Test Feature instances | Integer | Test Features | 1 or 2 to T_NumCPorts |
| T_TC0TxMaxSDUSize | 0x4060 | Maximum transmit payload (SDU) size per Segment for TC0 | Integer | Byte | 1 to T_MTU |
| T_TC1TxMaxSDUSize | 0x4061 | Maximum transmit payload (SDU) size per Segment for TC1 | Integer | Byte | 1 to T_MTU |

1. The starting value depends on T_NumCPorts (see Table 87).
262
