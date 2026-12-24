---
spec: UniPro
spec_version: "v1.8"
section: "7.6.1"
title: "7.6.1 Data Transfer Primitives"
parent_sections: ["7 Network Layer (L3)", "7.6 N_TCx_SAP"]
pdf_pages: "213-217"
printed_pages: "191-195"
has_tables: true
figures: []
---

# 7.6.1 Data Transfer Primitives

The primitives covered in this section are listed in Table 48.


**Table 48 — N_TCx_SAP Primitives**
| Name | Request | Indication | Local | Response Response | Local Confirm | Confirm |
|---|---|---|---|---|---|---|
| N_DATA_SHDR | 7.6.1.1 | 7.6.1.3 | 7.6.1.4 | – | 7.6.1.2 | – |
| N_DATA_LHDR_TRAP | 7.6.1.5 | 7.6.1.7 | 7.6.1.8 | – | 7.6.1.6 | – |

Table 49 lists the parameters that appear in the N_TCx_SAP primitives.


**Table 49 — N_TCx_SAP Primitive Parameters**
| Name | Type | Valid Range | Value | Description |
|---|---|---|---|---|
| DestPeerDeviceID | Integer | 0 to N_MaxDeviceID |  | Specifies the DeviceID of the destination Device of the N_SDU |
| DeviceIDOffset | Integer | 0 to N_MaxDeviceIDOffset |  | Specifies the DeviceID offset that is used for the encoding and decoding of CPortIDs. See Section 8.2 |
| Payload | byte string |  |  | Specifies the data passed by N_DATA_SHDR.req from Layer 4 and by N_DATA_SHDR.ind toLayer 4. The length of the payload shall be in the range from 1 to N_MTU |
| L3ResultCode | Enumeration | SUCCESS | 0 | Indicates the result of the request |
|  |  | NO_PEER_TC | 1 |  |
| L2Payload | byte string |  |  | Specifies the data passed by N_DATA_LHDR_TRAP.req and N_DATA_LHDR_TRAP.ind between the L3 extension and Layer 3. The length of the payload shall be in the range from 1 to DL_MTU |
| LhdrTrapStatus | Enumeration | OK | 0 | Indicates whether received data has been lost in Layer 3 due to a slow Application |
|  |  | LOST_DATA | 1 |  |


##### 7.6.1.1 N_DATA_SHDR.req

This primitive requests the transfer of user payload to a peer Network Layer by means of a DT SH N_PDU (Refer to Section 7.8.1.1), i.e. no source DeviceID or other L3-specific information will be transferred. The provided DestPeerDeviceID shall identify the recipient of the payload. The DeviceIDOffset parameter shall be in the range [0, N_MaxDeviceIDOffset], which is derived from Transport Layer protocol constants, and is defined in Table 65. The user may transmit any integral number of bytes that shall be greater than zero up to the N_TCxTxMaxSDUSize. The value of N_TCxTxMaxSDUSize depends on the value of DL_TCxTxMaxSDUSize and the value of N_MaxHdrSize. The semantics of this primitive are: N_DATA_SHDR.req( DestPeerDeviceID, DeviceIDOffset, Payload ) When Generated The Network Service User shall generate a N_DATA_SHDR.req primitive to send user payload to the specified recipient. Effect on Receipt The instructed Network Layer shall initiate the transmission of the given payload.

##### 7.6.1.2 N_DATA_SHDR.cnf_L

This primitive informs the Service User that the Service Provider, so L3 in this case, is ready to accept a new N_DATA_SHDR.req primitive. The semantics of this primitive are: N_DATA_SHDR.cnf_L( L3ResultCode ) When Generated This primitive shall be generated when the Network Service Provider is ready to accept a new request to transfer user payload. If the Network Service Provider is ready to accept a new N_DATA_SHDR.req primitive, which implies that the TCx Traffic Class is present in the peer Device, the returned L3ResultCode shall be SUCCESS. All other L3ResultCode values should indicate a failure. If the peer Device does not implement the TCx Traffic Class, the value of the L3ResultCode shall be NO_PEER_TC. The Network Layer learns about the peer Device not implementing the TCx Traffic Class when it receives DL_DATA.cnf_L with L2ResultCode set to NO_PEER_TC. Effect on Receipt Following the emission of a N_DATA_SHDR.req primitive and prior to the reception of a N_DATA_SHDR.cnf_L primitive, the Network Layer Service User shall not emit a new N_DATA_SHDR.req primitive. The Network Service User may emit a new N_DATA_SHDR.req primitive immediately following a reset or after the reception of the N_DATA_SHDR.cnf_L primitive corresponding to a previously emitted N_DATA_SHDR.req primitive. This primitive is invoked by the L3_TC_tx process, prior to return to the Idle state, when leaving the WaitDLCnfL state. The L3_TC_tx process defines the behavior associated with the handshake between N_DATA_SHDR.req and N_DATA_SHDR.cnf_L.

##### 7.6.1.3 N_DATA_SHDR.ind

This primitive shall report the reception of user payload, carried by a DT SH N_PDU; no sender is identified. The DeviceIDOffset shall be provided to the Service User for Transport Layer decoding purposes (see Section 8.10.4). The payload may consist of any integral number of bytes greater than zero up to the N_MTU. The semantics of this primitive are: N_DATA_SHDR.ind( DeviceIDOffset, Payload ) When Generated This primitive shall be generated when the Network Service Provider has successfully processed a received DL SH N_PDU. Effect on Receipt Upon reception of a N_DATA_SHDR.ind primitive, the Network Layer Service User should consume the payload.

##### 7.6.1.4 N_DATA_SHDR.rsp_L

This primitive informs the Network Layer that the Transport Layer is ready to accept a new N_DATA_SHDR.ind primitive. The semantics of this primitive are: N_DATA_SHDR.rsp_L( ) When Generated This primitive shall be generated when the Transport Layer is ready to accept and process a new N_PDU. Effect on Receipt Following the emission of a N_DATA_SHDR.ind primitive and prior the reception of a N_DATA_SHDR.rsp_L primitive, the Network Layer shall not emit a new N_DATA_SHDR.ind primitive. The Network Layer may emit a new N_DATA_SHDR.ind primitive only just after reset, or after the reception of N_DATA_SHDR.rsp_L primitive corresponding to a previously emitted N_DATA_SHDR.ind primitive. This primitive is invoked by the L3_TC_rx process, prior to return to the Idle state, when leaving the WaitDLRspL state. The L3_TC_rx process defines the behavior associated with the handshake between N_DATA_SHDR.ind and N_DATA_SHDR.rsp_L.

##### 7.6.1.5 N_DATA_LHDR_TRAP.req

The N_DATA_LHDR_TRAP.req primitive is used to provide a Long Header Packet for transmission to the Data Link Layer. The semantics of this primitive are: N_DATA_LHDR_TRAP.req( L2Payload ) When Generated A Network Layer extension shall generate a N_DATA_LHDR_TRAP.req primitive to send a Long Header Packet to Data Link Layer. The specification of the Network Layer extension is outside the scope of this document. Effect on Receipt The received Data Link Layer payload shall be transmitted to the Data Link Layer without any processing.

##### 7.6.1.6 N_DATA_LHDR_TRAP.cnf_L

This primitive informs the Network Layer extension that Network Layer is ready to accept a new N_DATA_LHDR_TRAP.req primitive. The semantics of this primitive are: N_DATA_LHDR_TRAP.cnf_L( L3ResultCode ) When Generated This primitive shall be generated when the Network Layer is ready to accept a new request from the Network Layer extension. If the Network Layer is ready and TCx is present in the peer Device, the returned L3ResultCode shall be SUCCESS. All other L3ResultCode values should indicate a failure. If the peer Device does not implement the TCx Traffic Class, the value of the L3ResultCode shall be NO_PEER_TC. The Network Layer learns about the peer Device not implementing the TCx Traffic Class when it receives DL_DATA.cnf_L with L2ResultCode set to NO_PEER_TC. Effect on Receipt Following the emission of a N_DATA_LHDR_TRAP.req primitive and prior to the reception of a N_DATA_LHDR_TRAP.cnf_L primitive, the Network Layer extension shall not emit a new N_DATA_LHDR_TRAP.req primitive. The Network Layer extension may emit a new N_DATA_LHDR_TRAP.req primitive immediately following a reset or after the reception of the N_DATA_LHDR_TRAP.cnf_L primitive corresponding to a previously emitted N_DATA_LHDR_TRAP.req primitive.

##### 7.6.1.7 N_DATA_LHDR_TRAP.ind

This N_DATA_LHDR_TRAP.ind primitive reports the reception of user-data to the Network Layer extension. The semantics of this primitive are: N_DATA_LHDR_TRAP.ind( L2Payload, LhdrTrapStatus ) When Generated The primitive shall be generated when the Data Link Layer payload received from the Data Link Layer has the L3s bit set to ‘0’ indicating a Long Header. Long Headers cannot be interpreted in the current version of UniPro, and, therefore, are forwarded to the Network Layer extension, which implements future features of UniPro. The Data Link Layer payload shall be forwarded without modification to the Network Layer extension. The primitive shall indicate in LhdrTrapStatus whether any data has been dropped from the previous generation of the primitive. An LhdrTrapStatus value of OK shall indicate that no data has been dropped, and a value of LOST_DATA shall indicate that data was dropped. Effect on Receipt The Network Layer extension processes the Long Header Packet.

##### 7.6.1.8 N_DATA_LHDR_TRAP.rsp_L

The N_DATA_LHDR_TRAP.rsp_L primitive indicates that the Network Layer extension is ready to accept a new N_DATA_LHDR_TRAP.ind primitive. The semantics of this primitive are: N_DATA_LHDR_TRAP.rsp_L( ) When Generated This primitive shall be generated when the Network Layer extension is ready to accept and process a new Data Link Layer payload. Effect on Receipt Following the emission of a N_DATA_LHDR_TRAP.ind primitive and prior to reception of a N_DATA_LHDR_TRAP.rsp_L primitive, the Network Layer shall not emit a new N_DATA_LHDR_TRAP.ind primitive. The Network Layer may emit a new N_DATA_LHDR_TRAP.ind primitive only just after reset, or after reception of the N_DATA_LHDR_TRAP.rsp_L primitive corresponding to a previously issued N_DATA_LHDR_TRAP.ind primitive.
