---
spec: UniPro
spec_version: "v1.8"
section: "8.10.11-8.10.13"
title: "8.10.11 CPort Safety Valve ... 8.10.13 Discard T_PDU Feature"
parent_sections: ["8 Transport Layer (L4)", "8.10 Structure and Encoding of Transport Protocol Data Units"]
pdf_pages: "267-268"
printed_pages: "245-246"
has_tables: false
figures: []
---

# 8.10.11 CPort Safety Valve

The receiver part of a CPort has a “CPort Safety Valve” mechanism that becomes active when the receiving Application, for whatever reason, cannot accept the payload of incoming Segments at the rate at which the corresponding Data Frames are received across the Network. For example, if a software Application crashes, it would be undesirable if the “misbehaving” Application would cause backpressure and impact other (generally unrelated) traffic on the UniPro Network, which otherwise could impact performance and possibly cause deadlocks. In a well-designed system, the CPort Safety Valve mechanism (CSV) should never trigger. This means that when E2E FC is turned on, Connections are still reliable. The price one pays for the CSV mechanism is that the CPort’s received data stream will be corrupted due to dropped data whenever the CSV mechanism is triggered. This loss of data integrity is signaled to the Application, which can decide how to handle this. Full recovery is unlikely because the problem is essentially a design issue within the receiving Device. A correct operation of the CPort Safety Valve implies that a CPort shall accept a stream of Segments without causing any throttling of the incoming stream through backpressure – regardless of how slowly the Application accepts the incoming data. The CPort shall discard any incoming Segment payload that cannot be delivered immediately. T_CPortFlags.CSV_n shall indicate whether CPort Safety Valve is enabled ('0') or not ('1'). CSV works independently of E2E FC and CSD, and can be used in conjunction with both E2E FC and CSD, or without any of them being turned on.

#### 8.10.12 Error Reporting for CSD and CSV

When the payload of one or more data Segments is discarded due to Controlled Segment Dropping or the CPort Safety Valve mechanisms, this shall be indicated to the Application when a next Message Fragment is passed up to the Application by setting the FragmentStatus parameter to a non-zero value. This indicates that the Message Fragment and the Message the Fragment belongs to are corrupt, that one or more Message Fragments were lost, or both. The dropping of one or more Segment payloads due to the CSV mechanism shall be signaled to the DME using the T_LM_DISCARD indication with L4DiscardReasonCode set to SAFETY_VALVE_DROPPING. The dropping of one or more Segment payloads due to the CSD mechanism shall also be signaled to the DME using the T_LM_DISCARD indication with L4DiscardReasonCode set to CONTROLLED_SEGMENT_DROPPING. If, with E2E FC enabled, one or more Segment payloads had to be dropped because the CPort received more data than could fit into T_LocalBufferSpace, this shall be signaled to the DME using the T_LM_DISCARD indication with L4DiscardReasonCode set to E2E_CREDIT_OVERFLOW. This is not supposed to happen in a well-designed system and might indicate a conformance issue within either endpoint, or a system configuration error.

#### 8.10.13 Discard T_PDU Feature

In case of any occurrences of the situations listed in Table 77, the Transport Layer shall perform all actions necessary to free up any resources used for the particular affected process. On every invocation of the Discard T_PDU feature the T_LM_DISCARD.ind shall be given with the corresponding L4DiscardReasonCode.
