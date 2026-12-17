---
spec: UniPro
spec_version: "v1.8"
section: "6.8"
title: "6.8 Management Information Base and Protocol Constants"
parent_sections: ["6 Data Link Layer (L2)"]
pdf_pages: "202-209"
printed_pages: "180-187"
has_tables: true
figures: []
---

# 6.8 Management Information Base and Protocol Constants

|  |  |  |  |  | Remote end not ready to receive data Remote end not ready to receive data |  | Sending an AFC1 with the CReq bit set to ‘1’ starts the FC1_PROTECTION_TIMER |  |
|---|---|---|---|---|---|---|---|---|
|  | CReq TC1 #31 |  |  |  |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  | AFC |  |  |  |  |  |  |  |
|  | CReq TC0 #31 |  |  |  |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
| After receiving an AFC1 with the CReq bit set to ‘1’, a normal AFC1 is sent After receiving an AFC0 with the CReq bit set to ‘1’, a normal AFC0 is sent |  | PA_INIT.req PA_INIT.cnf_L Sending an AFC1 with the CReq bit set to ‘1’ starts the FC1_PROTECTION_TIMER Sending an AFC0 with the CReq bit set to ‘1’ starts the FC0_PROTECTION_TIMER |  |  |  |  |  |  |
|  | NAC |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  | AFC |  |  |  |  |  |  |  |
|  | CReq TC1 #31 |  |  |  |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  | AFC |  |  |  |  | AFC |  |  |
|  | CReq TC0 #31 |  |  |  |  | CReq TC1 #31 |  |  |
|  |  |  |  |  |  |  |  | AFC |
|  |  |  |  |  |  |  |  | CReq TC1 #31 |
|  | CRC |  |  |  |  | CRC |  |  |
|  |  |  |  |  |  | AFC |  |  |
|  |  |  |  |  |  | CReq TC0 #31 |  | CRC |
|  |  |  |  |  |  |  |  | AFC |
|  |  |  |  |  |  |  |  | CReq TC0 #31 |
|  |  |  |  |  |  | CRC |  |  |
|  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | CRC |
|  |  |  |  |  | Receiving credits ≥ DL_TC1TXFCThreshold stops the timer. Receiving credits ≥ DL_TC0TXFCThreshold stops the timer. L2 initialization complete. |  | Sending an AFC0 with the CReq bit set to ‘1’ starts the FC0_PROTECTION_TIMER |  |
|  | AFC |  |  |  |  |  |  |  |
|  | TC1 #31 |  |  |  |  |  |  |  |
|  |  |  |  | AFC |  |  |  |  |
|  |  |  |  | TC1 #31 |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  | AFC |  |  |  |  |  |  |  |
|  | TC0 #31 |  |  | CRC |  |  |  |  |
|  |  |  |  | AFC |  |  |  |  |
|  |  |  |  | TC0 #31 |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  | SOF |  |  |  |  |  |  |  |
|  | TC0 #0 |  |  | CRC |  |  |  |  |
|  |  |  |  | SOF |  |  |  |  |
|  |  |  |  | TC0 #0 |  |  |  |  |
|  | EOF |  |  |  |  |  |  |  |
|  | CRC |  |  |  |  |  |  |  |
|  |  |  |  | EOF |  |  |  |  |
|  |  |  |  | CRC |  |  |  |  |
|  |  |  |  |  |  |  |  |  |

Table 45 and Table 47 show the Data Link Layer Attributes. Table 46 lists the Protocol Constants used by the protocol specification and defines valid values for the Attributes. In the tables in this section all Attributes should be readable. A Data Link Layer Attribute that has more than one mandatory value should be settable. All UniPro Attributes shall reset to a default value specified in the Table 45. Some UniPro Attributes shall allow Attributes to load a persistent value instead. Persistent values may be stored and provisioned in a form of Non Volatile Memory, eFuse, etc. storage.


**Table 45 — Data Link Layer (gettable, settable) Attributes**
| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| TC0 Parameters |  |  |  |  |  |  |  |
| DL_TC0TXFCThreshold1 | 0x2040 | Threshold for triggering an AFC0 Frame with CReq bit set to ’1’ to request flow control update from peer This Attribute is retained during hibernate | Integer | DL_CreditUnitSize | 1 to DL_PeerTC0RxInit CreditVal – 1 | 9 | 9 |
| DL_FC0ProtectionTimeOutVal | 0x2041 | Expiration value of the FC0_PROTECTION_TIMER The actual duration of the timeout period shall be the value set in the Attribute ±10% A value of zero means “OFF” This Attribute is retained during hibernate | Integer | µs | 0 to 65535 |  | 8191 |
| DL_TC0ReplayTimeOutVal | 0x2042 | Expiration value of the TC0_REPLAY_TIMER The actual duration of the timeout period shall be the value set in the Attribute ±10% A value of zero means “OFF” This Attribute is retained during hibernate | Integer | µs | 0 to 65535 |  | 65535 |
| DL_AFC0ReqTimeOutVal | 0x2043 | Expiration value of the AFC0_REQUEST_TIMER The actual duration of the timeout period shall be the value set in the Attribute ±10% A value of zero means “OFF” This Attribute is retained during hibernate | Integer | µs | 0 to 65535 |  | 32767 |

181

| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| DL_AFC0CreditThreshold | 0x2044 | Threshold for AFC0 triggering based on available TC0 credits at receiver. This Attribute is retained during hibernate. | Integer | DL_CreditUnitSize | 0 to 127 | 0 to 8 | 0 |
| DL_TC0OutAckThreshold | 0x2045 | Number of outstanding acknowledgments for TC0 (number of TC0 Data Frames received before an AFC0 Frame is sent). This Attribute is retained during hibernate. | Integer | Frame | 0 to 15 |  | 0 |
| TC1 Parameters |  |  |  |  |  |  |  |
| DL_TC1TXFCThreshold1 | 0x2060 | Threshold for triggering an AFC1 Frame with CReq bit set to ’1’ to request flow control update from peer. This Attribute is retained during hibernate. | Integer | DL_CreditUnitSize | 1 to DL_PeerTC1RxInit CreditVal – 1 | 9 | 9 |
| DL_FC1ProtectionTimeOutVal | 0x2061 | Expiration value of the FC1_PROTECTION_TIMER The actual duration of the timeout period shall be the value set in the Attribute ±10%. A value of zero means “OFF” This Attribute is retained during hibernate. | Integer | µs | 0 to 65535 |  | 8191 |

182

| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| DL_TC1ReplayTimeOutVal | 0x2062 | Expiration value of the TC1_REPLAY_TIMER The actual duration of the timeout period shall be the value set in the Attribute ±10%. A value of zero means “OFF” This Attribute is retained during hibernate. | Integer | µs | 0 to 65535 |  | 65535 |
| DL_AFC1ReqTimeOutVal | 0x2063 | Expiration value of the AFC1_REQUEST_TIMER The actual duration of the timeout period shall be the value set in the Attribute ±10%. A value of zero means “OFF” This Attribute is retained during hibernate. | Integer | µs | 0 to 65535 |  | 32767 |
| DL_AFC1CreditThreshold | 0x2064 | Threshold for AFC1 triggering based on available TC1 credits at receiver. This Attribute is retained during hibernate. | Integer | DL_CreditUnitSize | 0 to 127 | 0 to 8 | 0 |
| DL_TC1OutAckThreshold | 0x2065 | Number of outstanding acknowledgments for TC1 (number of TC1 Data Frames received before an AFC1 Frame is sent). This Attribute is retained during hibernate. | Integer | Frames | 0 to 15 |  | 0 |

183


**Table 46 — Data Link Layer Protocol Constants**
| Attribute | Description | Type | Unit | Value |
|---|---|---|---|---|
| DL_MTU | Maximum Payload Length | Integer | Byte | 288 |
| DL_SYMBOL_MTU | Maximum number of symbols in a DL_MTU size payload (DL_SYMBOL_MTU = DL_MTU/2) | Integer | Symbol | 144 |
| DL_CreditValSizeBits | Number of bits used to represent Credit Value field in an AFC Frame | Integer | Bit | 8 |
| DL_CreditUnitSize | Size of one credit unit | Integer | Byte | 32 |



**Table 47 — Data Link Layer (gettable, static) Attributes**
| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) |
|---|---|---|---|---|---|
| DL_TxPreemptionCap | 0x2000 | Preemption capability on transmit side for both Traffic Classes | Bool |  | TRUE = 1, FALSE = 0 |
| TC0 |  |  |  |  |  |
| DL_TC0TxMaxSDUSize | 0x2001 | TC0 Transmitter Maximum SDU Size | Integer | Symbol | 1 to DL_SYMBOL_MTU |
| DL_TC0RxInitCreditVal1 | 0x2002 | TC0 Receiver Initial Credit Value (initial register A value) | Integer | DL_CreditUnitSize | 10 to 128 |
| DL_TC0TxBufferSize | 0x2005 | TC0 Transmitter Buffer Size | Integer | DL_CreditUnitSize | 10 to 128 |
| DL_PeerTC0Present | 0x2046 | Peer Device supports TC0 | Bool |  | TRUE = 1, FALSE = 0 |
| DL_PeerTC0RxInitCreditVal1 | 0x2047 | Peer TC0 Receiver Initial Credit Value (initial register A value) | Integer | DL_CreditUnitSize | 10 to 128 |
| TC1 |  |  |  |  |  |
| DL_TC1TxMaxSDUSize | 0x2003 | TC1 Transmitter Maximum SDU Size | Integer | Symbol | 1 to DL_SYMBOL_MTU |
| DL_TC1RxInitCreditVal1 | 0x2004 | TC1 Receiver Initial Credit Value (initial register A value) | Integer | DL_CreditUnitSize | 0, 10 to 128 |
| DL_TC1TxBufferSize | 0x2006 | TC1 Transmitter Buffer Size | Integer | DL_CreditUnitSize | 0, 10 to 128 |

184

| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) |
|---|---|---|---|---|---|
| DL_PeerTC1Present | 0x2066 | Peer Device supports TC1 | Bool |  | TRUE = 1, FALSE = 0 |
| DL_PeerTC1RxInitCreditVal1 | 0x2067 | Peer TC1 Receiver Initial Credit Value (initial register A value) | Integer | DL_CreditUnitSize | 0, 10 to 128 |

1. The maximum value depends on the receiver buffer size. 185
This page intentionally left blank.
