---
spec: UniPro
spec_version: "v1.8"
section: "8.10.3-8.10.9"
title: "8.10.3 Connection Management Feature ... 8.10.9 Header Format Analysis Feature"
parent_sections: ["8 Transport Layer (L4)", "8.10 Structure and Encoding of Transport Protocol Data Units"]
pdf_pages: "256-260"
printed_pages: "234-238"
has_tables: true
figures: ["84", "85", "86", "87"]
---

# 8.10.3 Connection Management Feature

| Field | Size | Value | Meaning | Remarks |
|---|---|---|---|---|
| Payload | 0 to T_MTU bytes | Any byte string | A complete Message or a portion of a Message | – |

Prior to any data transmission, Connections shall be opened to ensure that the CPorts defining a Connection are correctly configured. When the Connection is not needed anymore, the Connection may be closed to allow the involved CPorts to be used by a different Connection As already stated, UniPro does not yet support a standardized Connection management protocol, i.e. Connection opening and closing via protocol data units (PDUs) across the Link. In the current Specification, Connection opening is supported either based on a non-volatile Attribute reset values or using DME-based local and peer Attribute setting. A Connection is opened between two peer CPorts. The Connection parameter Attributes listed in Table 92 shall be set during Connection opening. The Attributes are set via the DME, using the DME_SET and DME_PEER_SET primitives. The Connection parameter Attributes shall be set according to the following rules:
- The T_PeerDeviceID Attribute of each CPort shall be set to the N_DeviceID of the peer CPort.
- The T_PeerCPortID Attribute of each CPort shall be set to the CPortId of the peer CPort
- The T_TrafficClass Attribute shall be set to the same value for both CPorts.
- The T_ProtocolID Attribute shall be set to the same value for both CPorts.
- The T_CPortFlags.E2EFC shall be set to the same value for both CPorts.
- If E2E FC is enabled (T_CPortFlags.E2EFC = ‘1’), the T_TxTokenValue Attribute of each CPort
and the T_RxTokenValue Attribute of the peer CPort shall be set to the same value.
- The T_CPortMode Attribute for each CPort shall be set to CPORT_APPLICATION.
- If E2E FC is enabled (T_CPortFlags.E2EFC = ‘1’) or the E2E FC is disabled and CSD is enabled
(T_CPortFlags.E2EFC = ‘0’and T_CPortFlags.CSD_n = '0'), each of the two CPorts shall set the T_PeerBufferSpace Attribute of the local CPort to the same value as T_LocalBufferSpace Attribute of the peer CPort. These values represent the amount of data that the CPort where T_PeerBufferSpace is set can initially transmit, and, hence, its peer CPort can receive.
- The T_CreditsToSend Attribute for each CPort shall be set to 0.
- The T_ConnectionState Attribute for each CPort shall be set to CONNECTED.
- The T_ConnectionState Attribute shall be the last Attribute to be set at each CPort.

#### 8.10.4 Address Translation Feature

The Address translation feature provides the means to handle CPortIDs with more than 5-bits to enable addressing Devices with more than thirty-two CPorts. The remaining most significant bits of the T_PeerCPortID are translated to form the DeviceIDOffset, which is passed to the Network Layer, where, together with the T_PeerDeviceID, is used to compute the DestDeviceID_Enc field in the Network Layer Header. For received Segments the DestCPortID_Enc, which is extracted from the header, and the DeviceIDOffset, which is provided by the Network Layer, shall be translated to determine the targeted CPort. For the transmission the destination CPortID and destination DeviceIDOffset shall be determined as follows: DestCPortID_Enc = T_PeerCPortID & 0x1F DeviceIDOffset = T_PeerCPortID >> 5 The T_PeerDeviceID parameter shall be passed unchanged to the Network Layer: DestPeerDeviceID = T_PeerDeviceID For the reception the targeted CPortID shall be determined as follows: CPortID = DestCPortID_Enc + (DeviceIDOffset << 5)

#### 8.10.5 Segmentation Feature

Segmenting is the process of splitting Messages, or Message Fragments, into one or more ordered data chunks that are then composed into Segments on the transmitting side (refer to Section 8.10.7). Message boundaries are preserved as provided by the user of the Transport Layer, whereas Message Fragment boundaries, if any, may change. It shall be ensured that T_SDUs, i.e. Messages, are sent in sequence, i.e. a new segmenting process shall only take place after a previous one has finished. The EOM parameter of a DT T_PDU indicates whether or not there are subsequent DT T_PDUs in the sequence carrying parts of the T_SDU. The Segment payload may have any length, but shall not exceed T_TCxTxMaxSDUSize, where TCx corresponds to the Segment traffic class. If the Message, or Message Fragment, length is greater than T_TCxTxMaxSDUSize, the segmentation scheme should create Segments of T_TCxTxMaxSDUSize length except when special conditions occur, such as the last Segment of a Message, or when the Segment is sent due to a Flow Control Token transmitted request. If the Message, or Message Fragment, length is less than, or equal to, T_TCxTxMaxSDUSize, the segmentation scheme shall create only one Segment.

![Figure 84 — Transport Layer Segmentation Process](images/fig-84.png)

**Figure 84 — Transport Layer Segmentation Process**

In Figure 84, the Application hands over a Message (an A_PDU that then becomes a T_SDU) to the Transport Layer. The Transport Layer performs the segmenting process and the Segment containing the last portion of a Message shall be marked with EOM set to ‘1’, which is visualized in the figure by a flag symbol. The segmenting process is invoked on a given Message when the Message is larger than the payload a Segment can carry, as exemplified in Figure 84a. In contrast, in Figure 84b the original structure is retained since the T_SDU fits entirely into a single T_PDU and only the EOM bit is set to ‘1’. The segmenting state is maintained for each Connection. In exceptional cases, mainly encountered during error recovery, it might be necessary to signal an End of Message even after the last valid portion of the Message has been sent and there is no more data left to transmit. In this case, a Segment without any payload may be sent with the EOM bit set to ‘1’. The first payload byte of any subsequent Segment shall be considered the first byte of a new Message. Note that the preceding description does not imply that an implementation of the Transport Layer performs segmenting by buffering entire Messages so that they can be split into multiple Segments, it is merely a conceptual model. An implementation of the Transport Layer may accept Message Fragments or any other sized units of data from the Application Layer and thus avoid Message-sized buffers that are owned by the Transport Layer. The Transport Layer is however responsible for ensuring that a Segment payload never exceeds the T_MTU limit.

#### 8.10.6 Reassembly Feature

After the transmission to the destination the reassembly process takes place on the receiving side. This is the

![Figure 85 — Transport Layer Reassembly Process](images/fig-85.png)

**Figure 85 — Transport Layer Reassembly Process**

On reception of the first Segment that is determined either by reception of the very first Segment or by the first Segment following a completed reassembling process, the reassembly process starts and is continued as long as no further data T_PDUs with EOM bit set to ‘1’ are received. Whenever an EOM is received, the reassembling process ends and the receiving CPort User shall be notified by the CPort about that occurrence by setting the EOM parameter to TRUE when calling the T_CO_DATA.ind Service Primitive. The T_CO_DATA.ind Service Primitive offers the flexibility to provide either entire Messages or Message Fragments to the Application. As stated in Section 8.8.1.3, no relationship is specified between the received Message Fragment size and the transmitted Message Fragment size or the received Segment size. If the Segment contains a complete T_SDU the reassembly process is not required as shown in Figure 85b. The reassembling state shall be maintained for each Connection. Note that this description does not imply that an implementation of the Transport Layer performs reassembly by buffering multiple Segment payloads until an entire Message is available; it is merely a conceptual model. An implementation of the Transport Layer may hand off Message Fragments, or any other sized units of data, to the Application Layer and thus avoid Message-sized buffers that are owned by the Transport Layer.

#### 8.10.7 T_PDU Composition Feature

This feature is responsible for the composition of Transport Protocol Data Units (T_PDUs). As depicted in Figure 86, this feature constructs and adds a L4 header to the provided T_SDU to form a T_PDU. The header consists of different fields specified in Section 8.10.2. For the construction of the T_PDU additional control information is needed, called Protocol Control Information (PCI). The PCI is obtained from local layer- specific state information and parameters given by means of Service Primitive requests.

![Figure 86 — Transport Layer Composition Process](images/fig-86.png)

**Figure 86 — Transport Layer Composition Process**

In the Transport Layer, the composition process is performed on complete or portions of T_SDUs (expressed by T_SDU[x/y] in Figure 86). The current segmenting state shall set the EOM parameter in the accordant data T_PDU.

#### 8.10.8 T_PDU Decomposition Feature

This feature is responsible for the decomposition of the T_PDUs. The decomposition feature extracts header information of received Packets and uses additionally layer-specific local state information to form the Protocol Control Information.

![Figure 87 — Transport Layer Decomposition Process](images/fig-87.png)

**Figure 87 — Transport Layer Decomposition Process**

The user-data is obtained from the T_SDU field. The user-data and parts of the PCI shall be provided to the Transport Service User by means of the appropriate Service Primitive indications. For the construction of the PCI the header format analysis feature is used.

#### 8.10.9 Header Format Analysis Feature

The feature determines the incoming T_PDU type and extracts the T_PDU header fields present in the correspondent T_PDU structure. In addition it is identified whether or not a received T_PDU targets an existing CPort with an associated established Connection. The T_PDU type is determined by the L4s field and identifies the T_PDU header structure. In the current version of UniPro the L4s field shall be set to ‘1’. In the case where a T_PDU is received with the L4s bit set to '0', the T_PDU is discarded. Depending on the determined T_PDU structure, the header fields are extracted and the actual values are provided either to the corresponding subsequent protocol features or to the Service User by means of Service Primitive indications or confirmations. The fields to be extracted are specified in Section 8.10.2. The destination CPortID shall be determined by the Address translation protocol feature (Section 8.10.4). First, it shall be checked whether the CPort exists. If not, the discard T_PDU feature (Section 8.10.13) shall be performed. After that, it shall be checked whether a Connection exists for that CPort, i.e. T_ConnectionState of the particular CPort must be CONNECTED. If not, the discard T_PDU feature shall be performed. If T_ConnectionState is CONNECTED, the FCT shall be examined and if this parameter is set to ‘1’ this value shall be signaled to the E2E Flow Control protocol feature specified in Section 8.10.10.1. If T_ConnectionState is not CONNECTED, FCT shall not be processed. In this situation consistency between the T_PeerBufferSpace Attribute of the local CPort and the T_LocalBufferSpace of the peer CPort can no longer be guaranteed. Application should re-initialize following steps in Section 8.10.3, before re-opening the connection. If T_ConnectionState is CONNECTED, the EOM shall be extracted and the content shall be signaled to the Reassembling protocol feature. If T_ConnectionState is not CONNECTED, EOM shall not be processed.
