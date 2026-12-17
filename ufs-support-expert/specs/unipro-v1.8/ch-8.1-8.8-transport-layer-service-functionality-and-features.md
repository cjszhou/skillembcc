---
spec: UniPro
spec_version: "v1.8"
section: "8.1-8.8"
title: "8.1 Transport Layer Service Functionality and Features ... 8.8 T_CO_SAP"
parent_sections: ["8 Transport Layer (L4)"]
pdf_pages: "233-237"
printed_pages: "211-215"
has_tables: false
figures: ["81", "82"]
---

# 8.1 Transport Layer Service Functionality and Features

The Transport Layer shall provide the following features and services for the transfer of user-data between Transport Layer users.
- Addressing
- Segmentation and Reassembly
- Segment Composition and Segment Decomposition
- Segment format recognition
- Connections
- End-to-End flow-control
- Error handling
The Transport Layer shall not limit the user-data with regard to its content and its representation.

### 8.2 Transport Layer Addressing


![Figure 81 — T_SAPs, Transport Address and CPortID](images/fig-81.png)

**Figure 81 — T_SAPs, Transport Address and CPortID**

A Transport address identifies one Transport Layer Connection-oriented SAP (T_CO_SAP[x]) by means of a unique address (refer to Figure 81) which is referred to as CPortID. The CPortID number (‘x’ in the SAP notation) shall range from 0 to T_MaxCPortID (defined in Table 93). Note: CPortID values above 31 should only be used if necessary. This is because each destination Device’s use of CPortID values above 31 will reduce the number of Network Layer Device addresses: if the highest CPortID value is greater or equal to 32 and less than x*32-1 (with x = 1 to 64), the number of available Network Layer Device addresses is reduced by x-1. For example, if a Device uses CPortID values up to 100 (implying x = 4), this will reduce the maximum number of addressable Devices by three units. The corresponding address translation process is described in Section 8.10.4.

### 8.3 Connection-Oriented (CO) Data Communication

Connections in UniPro are used to distinguish data streams to, for example, qualify Connections with various properties such as QoS information. Data is passed between the Transport Layer and its users by means of Transport Service Data Units (T_SDUs) qualified by certain parameters via SAPs by means of Service Primitives, defined later on. The Transport Service provides and maintains Connections for the data transmission between two CPorts, respectively between two CPorts Users (see Figure 82). A Connection describes a bidirectional, logical communication channel between two CPorts. Each Connection owns a set of certain properties qualifying different service characteristics, e.g. Traffic Class and End-to-End Flow-control, and parameters identifying the peer CPort, e.g. the T_PeerDeviceID and T_PeerCPortID. A CPort shall not be able to support multiple simultaneous Connections. A CPort is not bound to a single Traffic Class, but the association is made on a per-connection basis. The transport is performed by means of Transport Protocol Data Units (T_PDUs), which are also referred to

![Figure 82 — Concept of a Transport-Level Connection](images/fig-82.png)

**Figure 82 — Concept of a Transport-Level Connection**


### 8.4 Segmentation and Reassembly

In UniPro, T_SDUs, also referred to as Messages, are used by the CPort Users to communicate. The Transport Layer supports T_SDUs of arbitrary length. Due to payload length, multiple T_PDUs might be needed to carry one T_SDU from peer-to-peer over a Connection. For that reason, segmenting of T_SDUs into T_PDUs and reassembling of T_PDUs into T_SDUs shall be supported. For controlling the reassembly process at the receiving side, an End-Of-Message (EOM) indication bit is carried within every T_PDU. The maximum payload a Segment can carry is referred to as Transport Layer Maximum Transfer Unit (T_MTU), and is defined in Table 93. The maximum Segment size (T_MaxSegmentSize) is also defined in Table 93. These values represent the largest sizes defined for the protocol. A UniPro stack may support a smaller Segment payload size than T_MTU. The maximum transmit payload size per Segment for TC0 supported by a UniPro stack is held in T_TC0TxMaxSDUSize. Similarly, T_TC1TxMaxSDUSize holds the maximum transmit payload size per Segment for TC1. The values of T_TC0TxMaxSDUSize and T_TC1TxMaxSDUSize shall not exceed (N_TC0TxMaxSDUSize – T_MaxHdrSize) and (N_TC1TxMaxSDUSize – T_MaxHdrSize), respectively. See Table 66 and Table 93 for the Attribute and constant values. It is assumed by the Transport Layer that Segments, which are carried by means of L3 Packets, belonging to the same Traffic Class and going to the same Device are not re-ordered.

### 8.5 End-to-End Flow Control (E2E FC)

The E2E FC feature is intended to regulate the flow of T_PDUs independently of the flow control of other layers. It is assumed by the Transport Layer that the underlying services provide reliable link-level data transmission. The Transport Layer also assumes that the underlying Data Link Layer provides link-level flow control. An additional configurable End-to-End Flow Control (E2E FC) mechanism shall be provided and enabled upon reset, but can be disabled after reset on a per-Connection basis. This E2E Flow Control is intended to prevent interactions between Connections due to congestion caused by shared L2 resources, also known as Head of Line blocking (HOL). The E2E FC can also prevent certain types of deadlock situations. Note: The E2E FC feature described in this chapter is normative optional. If a UniPro implementation chooses to support E2E FC, it shall implement it as described in this chapter.

### 8.6 Services Assumed From the Network Layer

The Network Layer provides its services to the Transport Layer via the N_SAP (refer to Figure 81). The N_SAP is defined in Section 7.6. The Transport Layer requires the following services and properties provided by the Network and lower layers:
- Reliable data transmission
- In-order delivery of data belonging to the same Traffic Class
Data transmission and reception by means of Segments are supported by the exchange of requests and indications between the Transport Layer and the Network Layer. These parameters and indications allow the Transport Layer to control, and be informed of, the data transmission and reception.

### 8.7 Limitations and Compatibility Issues

Conceptually, the Transport Layer supports T_SDUs (Messages) of arbitrary length. In the current version of UniPro a standardized Connection management protocol is not provided. Instead, Connections shall be statically opened by setting CPort Attributes, either during initial configuration using the DME or at design-time. The DME-based Connection configuration is described in Section 8.10.3.

### 8.8 T_CO_SAP

The T_CO_SAPs provide the services for basic data transmission. The data transfer Service Primitives shall be used to transfer user-data called Transport Service Data Units (T_SDUs) or Messages, in either direction or in both directions simultaneously on a Connection. The Transport Service shall preserve the content, the order and the boundaries of the T_SDUs passed through the T_CO_SAP. The T_CO_SAP offers primitives to transfer Message Fragments. There is no guarantee that the received Message Fragment boundaries are the same as the transmitted Message Fragment boundaries. The user may transmit a zero size Message. The user shall not transmit a zero size Message Fragment if the EOM is set to FALSE. The user may transmit a zero size Message Fragment if the EOM is set to TRUE. Note that internally, the Transport Layer may transmit a T_PDU with zero length payload to transmit a FCT token or an EOM. A receiver shall be able to correctly process zero length payload Segments. Even though the T_CO_SAP allows the transfer of Message Fragments, a CPort User may still communicate using full messages by providing the whole Message to the T_CO_DATA.req and setting the EOM to TRUE. Data transmission is supported by flow-control services governing the exchange of Segments, either locally or in an end-to-end manner. Prior to any data-transmission between two users, a Connection needs to be opened as described in Section 8.10.3. T_CO_SAP primitives shall not be called when the UniPro stack is in Hibernate. While the UniPro stack is in Hibernate, T_CO_SAP primitives have undefined behavior.
