---
spec: UniPro
spec_version: "v1.8"
section: "8.10.2"
title: "8.10.2 T_PDU Fields"
parent_sections: ["8 Transport Layer (L4)", "8.10 Structure and Encoding of Transport Protocol Data Units"]
pdf_pages: "254-256"
printed_pages: "232-234"
has_tables: true
figures: []
---

# 8.10.2 T_PDU Fields

Table 79 describes the T_PDU fields.


**Table 79 — T_PDU Header Fields**
| Field Name | Field Description | Field Size | Remarks/Limitations |
|---|---|---|---|
| L4s | L4 Header type field | 1-bit | Identifies the used T_PDU type; this field is fixed to ‘1’ indicating a DT SH T_PDU |
| DestCPortID_Enc Least significant | bits of destination CPortID | 5-bit | Contains the five least significant bits of the addressed CPort |
| FCT | Flow Control Token | 1-bit | Signals a new Flow Control Token |
| EOM | End Of Message | 1-bit | Identifies the last Segment of a Message |
| Payload | Message Fragment | 0 to T_MTU bytes | Carries a Message chunk with a maximum size that depends on the configured maximum payload size of the used Traffic Class x (T_TC[x]TxMaxSDUSize) There is no relation enforced between the Segment Payload and the TX and RX Message Fragments as transferred through T_CO_DATA SAP |


##### 8.10.2.1 L4 Header Type Field (L4s)

The L4s header field serves as a header type bit. In the current version of UniPro, a Segment created as a result of T_CO_DATA.req Service Primitive shall have the L4s header bit set to ‘1’. Upon reception of a Segment with the L4s bit set to ‘0’, the T_PDU shall be discarded (see Section 8.10.13) and a notification according to Section 8.9.3.1 shall be given. Table 80 shows the supported settings.


**Table 80 — Settings of the L4s Field**
| Field Name | Size | Value | Meaning | Remarks |
|---|---|---|---|---|
| L4s | 1-bit | 0 | Reserved | Not allowed; no corresponding Service Primitive supported |
|  |  | 1 | Short Header Data T_PDU (DT SH T_PDU) is used | Caused by the use of the T_CO_DATA primitive |


##### 8.10.2.2 DestCPortID_Enc

The DestCPortID_Enc field shall contain the five least significant bits of the CPortID of the targeted CPort. The destination CPort value is a fixed property of a Connection and all T_PDUs sent within a Connection shall have the same value for DestCPortID_Enc. In various cases a 5-bit CPortID may be enough. If a Device supports more than thirty-two CPorts, only the least significant bits of the destination CPortID shall be encoded into the DestCPortID_Enc header field according to the definitions in Section 8.10.4. Table 81 shows the supported settings.


**Table 81 — Settings of the DestCPortID_Enc Field**
| Field Name | Size | Value | Meaning | Remarks |
|---|---|---|---|---|
| DestCPortID_Enc | 5-bit |  | 0 to 31 Least significant bits of PeerCPortID | Least Significant bits and remaining most significant bits are determined by the formulas given in Section 8.10.4 |


##### 8.10.2.3 Flow Control Token (FCT)

The FCT field is used to signal a Flow Control Token to support the E2E Flow-control service (refer to Section 8.10.10.1).


**Table 82 — Settings of the FCT Field**
| Field Name | Size | Value | Meaning | Remarks |
|---|---|---|---|---|
| FCT | 1-bit | 0 | No Flow Control Token received/sent | – |
|  |  | 1 | Flow Control Token is carried by T_PDU | – |

This bit is set to ‘1’ by the sending CPort in case the end-to-end control feature is enabled and the CPort has to signal a Flow Control Token to the receiving peer CPort. The conditions when a FCT is signaled are specified in Section 8.10.10.1.

##### 8.10.2.4 End of Message (EOM)

The EOM field is used to mark the final Segment of a Message. Note that short Messages may be carried by a single Segment. When the EOM bit is set to ‘1’, the first payload byte of any subsequent Segment shall be considered the first byte of a new Message.


**Table 83 — Settings of the EOM Field**
| Field Name | Size | Value | Meaning | Remarks |
|---|---|---|---|---|
| EOM | 1-bit | 0 | The End of Message has not been reached | – |
|  |  | 1 | The last byte of the most recent received or transmitted Fragment contains the last byte of the potentially segmented Message | – |

As already introduced in Section 8.4, the segmentation process takes care of splitting Messages so that each resulting Segment does not exceed the T_MTU size. The Transport Layer sender ensures that the reassembly process on the receiving side merges the received Segments into exactly the same Message by asserting the End of Message (EOM) flag to indicate the end of a Message. The order of the intermediate Segments is preserved by means of the required Network properties, i.e. in-order delivery.
Upon reception of a Segment with the EOM bit set to ‘1’, the Transport Layer shall notify the receiving Application after the last Segment has been processed by means of a T_CO_DATA.ind. The Transport Layer may also notify the receiving Application when parts of a Message are available, e.g., one or more Segments with the EOM bit set to ‘0’ have been received.

##### 8.10.2.5 Payload

The payload field carries the Message given by the CPort User and is potentially segmented by the CPort. The payload may carry any value.


**Table 84 — Settings of the Payload Field**
| Field | Size | Value | Meaning | Remarks |
|---|---|---|---|---|
| Payload | 0 to T_MTU bytes | Any byte string | A complete Message or a portion of a Message | – |

Protocol Features
