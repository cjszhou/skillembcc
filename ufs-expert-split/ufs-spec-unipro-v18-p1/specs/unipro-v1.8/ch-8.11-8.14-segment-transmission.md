---
spec: UniPro
spec_version: "v1.8"
section: "8.11-8.14"
title: "8.11 Segment Transmission ... 8.14 UniPro Test Feature"
parent_sections: ["8 Transport Layer (L4)"]
pdf_pages: "268-271"
printed_pages: "246-249"
has_tables: true
figures: ["93"]
---

# 8.11 Segment Transmission

A source Device shall transmit T_SDUs in the order in which they arrived at the local T_CO_SAP. For the transmission of Segments the following operations shall be performed in the order listed below:
- The correct T_PDU type shall be determined according to the rules defined in Section 8.10.2.1.
- The T_SDU shall be segmented according to the procedure defined in Section 8.10.5
- The selected T_PDU shall be composed by means of the T_PDU composition feature
(Section 8.10.7) and in accordance to the encoding rules defined in Section 8.10.2
- The present header fields shall be set with the values
- provided and maintained by the protocol features involved
- provided by the Service Primitive invoked
- The payload field shall be filled with the current Message Segment of the given Message or
Message Fragment
- The resulting T_PDU shall be transmitted in accordance to the E2E FC procedure defined in
Section 8.10.10.1 if the E2E FC is enabled for the particular Connection

### 8.12 Segment Reception

Upon the reception of a Segment the following operations shall be performed in the order listed below:
- The received T_PDU shall be decomposed by means of the T_PDU decomposition feature
(Section 8.10.8) involving the header format analysis feature (Section 8.10.9) and in accordance to Section 8.10.2
- The type of the T_PDU shall be recovered
- The present header fields shall be recovered and the resulting values shall be made available
to the corresponding protocol features
- The user-data (or Segments of user-data) shall be obtained from the payload field
- The T_SDU shall be reassembled according to the procedure defined in Section 8.10.6
- The T_PDU should be received and processed in accordance to the Controlled Segment Dropping
procedure defined in Section 8.10.10.2 if the E2E FC is disabled for the particular Connection
- If the receiving Application cannot accept the data, the Segment is dropped according to the Safety
Valve procedure defined in Section 8.10.11.
- The user-data shall be indicated to the CPort User by means of the corresponding Service
Primitives according to Section 8.8.1 and with accordingly set parameters after the T_SDU has been reassembled. In case of interim Segment loss, this error shall be indicated to the receiving CPort User. Upon any exception listed in Section 8.10.13 the Discard T_PDU feature shall be performed.

### 8.13 CPort Arbitration

The Transport Layer provides support for multiple CPorts. As a result, the Transport Layer may have multiple connections simultaneously open. When opened, the connections are mapped to one of the available Traffic Classes, which is then used for the entire connection duration. For segment transmission, the Transport Layer shall use segment-level round robin as a default arbitration scheme between CPorts mapped to the same Traffic Class. Additional arbitration schemes may also be provided. For an implementation that supports multiple Traffic Classes, and requires Transport Layer arbitration across CPorts mapped on different Traffic Classes, the CPorts mapped to the higher-priority Traffic Classes shall have precedence over CPorts mapped on lower-priority Traffic Classes. The Traffic Class priority shall be determined according to the Data Link Layer definition in Section 6.6.4.

### 8.14 UniPro Test Feature

The UniPro Test Feature consists of two components, TstSrc and TstDst, as described in Table 86. TstSrc is a traffic generator and TstDst is a traffic analyzer. Both components are configurable and can be controlled via Attributes manipulated by the DME. TstSrc and TstDst shall be used together and thus any usage of the term “Test Feature” refers to a TstSrc and TstDst pair as shown in Figure 93.

![Figure 93 — Test Feature Location Within the Transport Layer](images/fig-93.png)

**Figure 93 — Test Feature Location Within the Transport Layer**

The Test Feature is located below the LA and within the L4 as shown in Figure 93. A Device can contain multiple Test Feature instances. The number of instances depends on the number of implemented CPorts in the Device. If the Device contains one CPort, then the Device shall contain at least one instance of the Test Feature. If the Device contains two or more CPorts, then the Device shall contain at least two instances of the Test Feature. These requirements are summarized in Table 87. The previous conditions are needed to be able to test arbitration at L4.


**Table 87 — Determining the Number of Test Feature Instances in a DUT**
| Number of CPorts in the DUT | Minimum Number of Test Feature instances in the DUT | Minimum Number of CPorts Available for Testing |
|---|---|---|
| 1 | 1 | 1 |
| 2 or more | 2 | 2 |

The number of Test Feature instances in a Device shall be available through a static, gettable-only Attribute at L4 DME called T_NumTestFeatures. The interconnection between the Test Feature instances and the CPorts shall be implemented via two intermediate components, TF_Dispatcher and CP_Adapter. TF_Dispatcher specifies the actual interconnection between the CPorts and Test Feature instances. It is worth noting that the TF_Dispatcher is not configurable and thus it is an implementation-specific block. CP_Adapter performs the multiplexing and demultiplexing of the SAP primitives directed to and received from the CPort. The CP_Adapter shall be controlled via T_CPortMode, which sets the CPort either in the Application mode or test mode. T_CPortMode shall be maintained by every CPort regardless of whether or not it can be tested by the Test Features. The assignment of a specific Test Feature instance to a given CPort is controlled via T_TstCPortID, which shall be maintained by every Test Feature instance. T_TstCPortID specifies the CPort which shall be tested by the Test Feature instance. If the Tester attempts to set T_TstCPortID to a CPort ID which cannot be associated with the Test Feature instance for any reason, e.g. the CP_Adapter is not connected to the TF_Dispatcher, then the Test Feature instance shall report this as an error to the requester. The CP_Adapter shall be locked, i.e. not settable, when the CPort is connected to the Test Feature instance. Similarly, the Test Feature instance Attributes shall be locked if the TstSrc or TstDst are enabled. The Application Layer (LA) is expected to be configured into a safe state before closing the Connection and establishing the Connection with the Test Feature instance.
