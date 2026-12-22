---
spec: UniPro
spec_version: "v1.8"
section: "7.8.2"
title: "7.8.2 N_PDU Fields"
parent_sections: ["7 Network Layer (L3)", "7.8 Structure and Encoding of Network Protocol Data Units"]
pdf_pages: "226-228"
printed_pages: "204-206"
has_tables: true
figures: []
---

# 7.8.2 N_PDU Fields



**Table 58 — User-Data Network Layer PDU Types**
| N_PDU Name | Mnemonic | Overall Header Size | Remarks/Limitations | Section |
|---|---|---|---|---|
| Data N_PDU with short L3 header | DT SH N_PDU | 8-bit | Payload length shall be in the range from 1 to N_MTU | 7.8.1.1 |


| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
| L3s=1 | DestDeviceID_Enc |  |  |  |  |  |  |
| Payload – Byte 0 |  |  |  |  |  |  |  |
| . . . |  |  |  |  |  |  |  |
| Payload – Byte n-1 (n <= N_MTU) |  |  |  |  |  |  |  |

Table 59 lists the N_PDU fields.


**Table 59 — Network Layer N_PDU Header Fields**
| Field Name | Field Description | Field Size | Remarks/Limitations | Section |
|---|---|---|---|---|
| L3s | L3 Header type field | 1-bit | Identifies the N_PDU | 7.8.2.1 |
| DestDeviceID_Enc | Address identifying the destination of aPacket | 7-bit | Note, value also encodes parts of L4 DestPeerCPortID, refer toSection 8.10.4 | 7.8.2.2 |
| Payload (N_SDU) | User-data (Network Service Data Unit) | 1 to N_MTU bytes | Carries the payload of a Packet | 7.8.2.3 |


##### 7.8.2.1 L3 Header Type Field (L3s)

The L3s header field serves as a header type bit. The value is determined by the Service Primitive used. The N_DATA_SHDR Service Primitive shall set the L3s header field to ‘1’. The N_DATA_LHDR_TRAP Service Primitive carries an existing N_PDU in which the L3s bit is set to '0' (see Section 7.12). Upon reception of an N_PDU with the L3s bit set to ‘1’, the N_PDU is processed by the Network Layer and the payload forwarded to Transport Layer via N_DATA_SHDR.ind (see Section 7.6.1.3). A received N_PDU with L3s set to '0' is forwarded unmodified to the Network Layer extension via N_DATA_LHDR_TRAP.ind (see Section 7.12). Table 60 shows the supported settings.


**Table 60 — Settings of the L3s Field**
| Field Name | Size | Value | Meaning | Remarks |
|---|---|---|---|---|
| L3s | 1-bit | 0 | Long Header Data N_PDU is used | The Long Header Data N_PDU will be defined in a future version of UniPro Currently, N_PDUs with L3=0 are received from or forwarded to the Network Layer extension via the Long Header Trap (see Section 7.12) |
|  |  | 1 | Short Header Data N_PDU (DT SH N_PDU) is used | Caused by N_DATA_SHDR primitive use |


##### 7.8.2.2 Destination Device ID

The DestDeviceID_Enc field shall encode the DestPeerDeviceID and DeviceIDOffset parameters provided via the N_DATA_SHDR.req primitive. The encoding shall follow the formula below: DestDeviceID_Enc = DestPeerDeviceID + DeviceIDOffset Any integral number in the range from 0 to N_MaxDeviceID shall be supported. Table 61 shows the supported settings.


**Table 61 — Settings of the DestDeviceID_Enc Field**
| Field Name | Size | Value | Meaning | Remarks |
|---|---|---|---|---|
| DestDeviceID_Enc | 7-bit | 0 to N_MaxDeviceID | Encoded DeviceID value of targeted Device | – |


##### 7.8.2.3 Payload – Network Service Data Unit

The N_SDU field carries the payload data given by the Service User and can therefore carry any value.


**Table 62 — Settings of the Payload Field**
| Field Name | Size | Value | Meaning | Remarks |
|---|---|---|---|---|
| Payload | 1 to N_MTU bytes | Any byte string | Payload | Size depends on the configured maximum payload size of the sending N_TCx entity (N_TCxTxMaxSDUSize) |

