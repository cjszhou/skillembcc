---
spec: UniPro
spec_version: "v1.8"
section: "4.10.1-4.10.5"
title: "4.10.1 L4 Connections ... 4.10.5 End-to-End Flow Control in L4"
parent_sections: ["4 Architecture Overview (informative)", "4.10 Transport Layer (L4)"]
pdf_pages: "49-51"
printed_pages: "27-29"
has_tables: true
figures: ["11"]
---

# 4.10.1 L4 Connections

The Transport Layer supports multiple bidirectional Connections (T_CO_SAP) between Endpoint Devices. Connections can span a single hop or multiple hops using Switches. A pair of Endpoint Devices can communicate via multiple Connections and, on a Network, an Endpoint can have multiple simultaneous Connections to multiple Devices. Connections can be regarded as virtual private wires between Devices on the shared Network. UniPro guarantees that data sent over a single Connection arrives in the order in which it was sent. All data sent over a single Connection has the same Traffic Class (TC0 or TC1). The latter is needed to ensure in- order delivery within a Connection.

#### 4.10.2 L4 Segments

The PDUs of the Transport Layer are called Segments. When a Segment is passed down to L3, the Segment is simply prefixed by an L3 header to form a single L3 Packet which is then encapsulated between an L2 header and an L2 trailer to form a single L2 Frame (see Figure 11). Segments belonging to one Connection are guaranteed to arrive in order; the exact order of Segments received over multiple Connections is undefined. In addition, Segments transmitted over a Connection need to adhere to the same Application-level protocol. For example, a UniPro-based display protocol may transmit its pixel stream and its command stream using two different Connections, each using a different Application-level protocol and potentially using a different Traffic Class. Segments belonging to both Connections can be distinguished at the destination (the display in this example) based on the DestCPortID_Enc field (see Section 4.10.3).

##### 4.10.2.1 Short Header Segments

A Short Header Segment (see Figure 11, L4s=1) consists of a single-byte L4 header followed by up to 272 bytes of payload. Most Segments are Short Header Segments. A Short Header Segment is typically used to carry L4 payload after an L4 Connection has been established. A Short Header Segment is always shipped inside a Short Header Packet.
| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | SOF |  |  | TC |  | Reserved |  |  |
| 0 | L3s=1 | DestDeviceID_Enc |  |  |  |  |  |  | L4s=1 | DestCPortID_Enc |  |  |  |  |  | FCT EOM |
| 0 | L4 Payload |  |  |  |  |  |  |  | L4 Payload |  |  |  |  |  |  |  |
| 0 | L4 Payload |  |  |  |  |  |  |  | L4 Payload |  |  |  |  |  |  |  |
| 1 | ESC_DL |  |  |  |  |  |  |  | EOF_EVEN |  |  | Frame Seq. Number |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 11 — Example of a Short Header Segment in a Short Header Packet in an L2 Frame](images/fig-11.png)

**Figure 11 — Example of a Short Header Segment in a Short Header Packet in an L2 Frame**


#### 4.10.3 Communicating between L4 CPorts

The interface between the Transport Layer and the Application Layer is structured as a collection of CPorts (Connection-oriented Ports). Each CPort corresponds to a single SAP. CPorts within a Device are identified using integer values between 0 and 2047 (although values above 31 should be used sparingly because they reduce the number of addressable L3 Devices). CPorts can be considered as sub-addresses within a Device: the Device is identified by an L3 DeviceID while its CPorts, e.g. CPort 0, CPort 3 and CPort 4, are internal sub-addresses that distinguish between the different Connections and thus different data streams to the same Device. Every Connection connects exactly one CPort in one Device to a CPort in another Device. A Connection can therefore connect CPort 1 of Device 2 to CPort 3 of Device 7. Every CPort can be associated with at most one Connection at any time. In other words, a Device with four CPorts can support up to four simultaneous Connections. CPorts are thus in principle a scarce resource within an Endpoint because every CPort has an independent state which needs to be maintained.

#### 4.10.4 The L4 SAP and Messages

An Application can submit data for transmission to L4 in the form of arbitrary-length data units known as Messages. L4 is responsible for splitting, or “segmenting”, the Messages into Segments. UniPro thus does not impose a size limit on Messages; a Message can range from a command consisting of only a few bytes to an entire multi-MByte data stream transported over the Connection. Although the Application data unit is a Message, the T_SAP offers the option to also transfer Message Fragments. This option can be useful when specifying Applications on top of a UniPro stack that need to interrupt the Message creation based on information from the UniPro stack, e.g., incoming Messages, or backpressure. There is no guarantee that the received Message Fragments have the same size as the transmitted Message Fragments or L4 Segments. In an implementation, the granularity at which Message (Fragments) are transmitted may have any arbitrary small granularity, as also illustrated in Annex D. The signaling of Message boundaries also provides options for resynchronizing the higher protocol layers if needed. This is possible because the End-of-Message flag always coincides with the end of a Segment, the end of a Packet and the end of a Frame. Message-based resynchronization can be relevant in special cases such as when Segments are discarded, or “dropped”, at the receiving Endpoint. UniPro does not define the size of a data Fragment passed between UniPro Transport Layer (L4) and the Application that uses it. The data Fragment can be the size of a single T_PDU (Data Segment) received by L4 or an assembly of several Data Segments. Fragment size may be decided depending on the needs of UniPro L4 implementation or maybe depending on the needs of the Application.

#### 4.10.5 End-to-End Flow Control in L4

In addition to providing the resources that are needed to support Connections and multiplex their traffic onto a shared Link, L4 also provides an end-to-end flow control (E2E FC) feature. This mechanism ensures that
the transmitting CPort never sends more data over a Connection than can be absorbed by the destination CPort’s buffer. Although E2E FC can be disabled, the feature is enabled on reset and disabling it is not generally recommended if the Application protocol using this CPort does not implement a E2E FC mechanism. If E2E FC is turned off, L4 may need to discard Segments, leading to data corruption. This loss of data occurs if the destination CPort does not have enough buffer space to store the incoming stream of Segments. With E2E FC disabled, the source CPort cannot know how much buffer space is free at the destination, and thus risks overflow and, therefore, data loss.
