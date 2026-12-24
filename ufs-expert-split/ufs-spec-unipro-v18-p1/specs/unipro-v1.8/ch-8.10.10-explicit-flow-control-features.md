---
spec: UniPro
spec_version: "v1.8"
section: "8.10.10"
title: "8.10.10 Explicit Flow Control Features"
parent_sections: ["8 Transport Layer (L4)", "8.10 Structure and Encoding of Transport Protocol Data Units"]
pdf_pages: "260-267"
printed_pages: "238-245"
has_tables: true
figures: ["88", "89", "90", "91", "92"]
---

# 8.10.10 Explicit Flow Control Features

The UniPro L4 Explicit Flow Control is a feature used to regulate the flow of T_PDUs between two CPorts on one Connection. A Connection between a pair of CPorts can be configured either with the End-to-End Flow Control (E2E FC) feature enabled or with the E2E FC feature disabled. E2E FC ensures the transmitting CPort knows how much buffer space at the receiving CPort is currently available for its T_PDUs. The transmitting CPort uses E2E FC to prevent overflowing the receiving CPort buffer (see Section 8.10.10.1). If a CPort provides support for E2E FC, it shall default to this mode after reset. The E2E FC feature provides an effective means to prevent Head of Line (HOL) blocking and potential deadlock situations. Any Connection-oriented T_PDU arriving at the destination Device should be able to progress to a buffer that is reserved for that Connection. A CPort should use E2E FC for all Connections. Alternatively, E2E FC may be disabled, allowing the transmitting CPort to send data without knowing how much buffer space at the receiving CPort is currently available for its T_PDUs. To prevent congestion when the receiving CPort buffer is full, incoming data Segments should be discarded (dropped) using the Controlled Segment Dropping (CSD) feature (see Section 8.10.10.2). Note: The E2EFC and CSD features described in this section are normative optional. If a UniPro implementation chooses to support E2EFC and CSD, it shall implement it as described in this section. When the E2E FC feature is disabled, there is no guarantee that CPort-specific buffer space is available. The CPort User shall ensure that at any time a Message or Message Fragment indicated by the CPort is immediately consumed. This requirement serves to prevent HOL blocking and resulting congestion or deadlocks. The CSD feature is provided to achieve this goal. Although CSD helps ensure system-level integrity, using CSD leads to data corruption of the received data stream. This corruption is signaled to the Application.
A receiving CPort shall also support the CPort Safety Valve (CSV) feature (see Section 8.10.11). The CSV feature protects system-level integrity by avoiding HOL blocking. CSV discards one or more Segments when an Application stops accepting data. CSV works independently of the E2E FC or CSD. E2E FC and CSD prevent Application RX buffer overflow, while CSV protects against an Application stopping receiving data, even when Application RX buffer space is known to be available for the data supplied by the CPort.

##### 8.10.10.1 End-to-End Flow Control Feature

The point-to-point (P2P) reliability provided by the Data Link Layer guarantees that every Segment injected into the Network is correctly and reliably delivered to the destination. This does not automatically provide E2E reliability as there is a possibility to lose data at the destination, due to lack of resources for processing incoming data. Use of E2E FC ensures that the transmitting CPort does not send more data than the Transport user at the receiving CPort is capable of accepting and provides E2E reliability by that means. T_CPortFlags, T_TxTokenValue and T_RxTokenValue are associated with a particular CPort and in turn apply to the single Connection this CPort is involved in. These Attributes shall be set during Connection setup. T_CPortFlags consists of 3 bits (E2EFC, CSD_n and CSV_n). T_CPortFlags.E2EFC shall indicate whether E2E FC is enabled ('1') or not ('0'). T_CPortFlags.CSD_n and T_CPortFlags.CSV_n are specified in Section 8.10.10.2 and Section 8.10.11, respectively. T_RxTokenValue shall determine the value of a Token received, measured in bytes. T_TxTokenValue shall determine the value of a Token transmitted, also measured in bytes. T_TxTokenValue shall be equal to T_RxTokenValue of the connected peer CPort and vice versa. T_RxTokenValue and T_TxTokenValue shall not exceed the size of the receiver buffer as this would prevent the receiver from sending a token to the transmitter. T_PeerBufferSpace and T_CreditsToSend shall track the current values related to E2E FC. T_PeerBufferSpace holds the actual number of bytes a transmitter is allowed to send. It shall be incremented by T_RxTokenValue upon any received Flow Control Token. A Token is signaled by the FCT header field of a DT T_PDU. Whether a Token was received shall be determined and signaled by the header format analysis feature. The CPort shall transmit Segments if and only if the contained payload size is smaller or equal to the T_PeerBufferSpace value. The T_PeerBufferSpace counter shall be decremented by the amount of data sent. T_CreditsToSend identifies how many Credits are to be sent to the peer CPort by means of FCTs. This counter shall be incremented with the parameter Credits provided with the T_CO_FLOWCONTROL.req Service Primitive and shall be decremented by T_TxTokenValue whenever a DT T_PDU with FCT header field set to ‘1’ has been transmitted. The amount of T_PeerBufferSpace shall not exceed the amount of data the Transport user at the peer CPort can consume.
The following sections and the subsequent Message Sequence Charts (MSCs) exemplify the E2E FC procedure. The MSCs provided are not meant to be exhaustive.


**Table 85 — E2E Flow Control Steps**
| Step | Description |
|---|---|
| 1 | The receiving CPort User should indicate that it can process new portions of data by invoking the T_CO_FLOWCONTROL.req Service Primitive with the appropriate parameter value set, which causes incrementing the T_CreditsToSend counter by the value confirmed by T_CO_FLOWCONTROL.cnf_L. |
| 2 | In case the T_CreditsToSend counter value is greater than or equal to T_TxTokenValue, the receiving CPort shall either: Trigger the transmission of one or more DT T_PDUs with FCT set to ‘1’ to the peer CPort if no data transfer is scheduled by the transmitter and decrement the T_CreditsToSend counter by T_TxTokenValue per FCT sent orSet the FCT field to one (‘1’) for the next, and potentially subsequent, DT T_PDUs scheduled by the transmitter and decrement the T_CreditsToSend by T_TxTokenValue per FCT sent Step 2 shall be repeated until the T_CreditsToSend counter value is less than T_TxTokenValue. |
| 3 | Upon reception of a DT T_PDU with FCT header field set to ‘1’, the transmitting CPort shall increment the T_PeerBufferSpace counter by T_RxTokenValue. |
| 4 | In case T_PeerBufferSpace is greater than zero, the sending CPort shall send as much data as indicated by T_PeerBufferSpace. The CPort shall ensure that any Segment transmission can be completed without running out of credits. The amount of data sent shall be subtracted from T_PeerBufferSpace. |

Note: Step 1 to step 3 may be performed at any time in parallel to the execution of step 4.
In Figure 88 the principal usage of E2E FC and a subsequent data transmission is outlined. Note the CPortID

![Figure 88 — Data Transmission using E2E FC](images/fig-88.png)

**Figure 88 — Data Transmission using E2E FC**

Figure 89 depicts a data transmission procedure where the sending side experiences a situation where the remaining credits are not enough to continue with the transmission of the next scheduled Segment. The sending Transport Layer interrupts the process for this particular CPort and Connection until new credits are

|  |  |
|---|---|
|  |  |
|  |  |
| T_CreditsToSend=32 T_PeerBufferSpace=496 DT SH T_PDU (EOM=1,FCT=0,Message[272 to 519]) |  |
|  |  |
|  | T_PeerBufferSpace=248 |


![Figure 89 — Interrupted Data Transmission Using E2E FC](images/fig-89.png)

**Figure 89 — Interrupted Data Transmission Using E2E FC**

Note: the E2E FC procedure does not need to acknowledge FCT signals, and FCT signals do not contain synchronization information, which is possible due to P2P reliability of the underlying Network.

##### 8.10.10.2 Controlled Segment Dropping Feature

In case the E2E FC is disabled (T_CPortFlags.E2EFC = '0'), T_CPortFlags.CSD_n shall indicate whether Controlled Segment Dropping (CSD) is enabled ('0') or not ('1'). The Transport Layer does not use CSD on a connection with E2E FC enabled. As a result, when T_CPortFlags.E2EFC is '1', T_CPortFlags.CSD_n shall be ignored. When CSD is enabled, the CPort User uses the. T_CO_FLOWCONTROL.req Service Primitive to indicate the RX buffer space associated to the CPort. CSD support may be omitted for cases where E2E FC cannot be disabled. When CSD is enabled, T_LocalBufferSpace shall hold the actual number of bytes a receiver is allowed to receive and forward to the CPort User. T_LocalBufferSpace shall be incremented by the value of the Credits
parameter upon any invocation of the T_CO_FLOWCONTROL.req Service Primitive and decremented by the amount of data received and forwarded to the receiving CPort User. If CSD is disabled, the CPort shall do no checks on the Segment payload size. If CSD is enabled, the CPort shall process and forward the received Segment payload only if the T_LocalBufferSpace value is greater or equal than the size of the payload of the T_PDU currently indicated by the underlying Network service. Otherwise, the received Segment payload shall be discarded after ensuring that the T_PDU header is processed to be able to decode and indicate a potentially signaled EOM. The Reassembly process shall be informed in case a Segment payload was discarded to be able to determine whether a Message could be delivered completely or incompletely. The receiving User of a CSD-enabled CPort indicates that it can process new portions of data by invoking the T_CO_FLOWCONTROL.req Service Primitive with the appropriate parameter value set, which causes incrementing the T_LocalBufferSpace counter with that value. In case T_LocalBufferSpace is greater than zero, the receiving CSD-enabled CPort is entitled to receive as much payload data as indicated by T_LocalBufferSpace, provided that it is ensured that any Segment received can be completed in order to forward it to the receiving CPort User without running out of credits. Otherwise, the payload of the current Segment is discarded. The amount of data received is subtracted from T_LocalBufferSpace. The MSC in Figure 90 shows the situation where the payload of all incoming Segments are discarded due to a lack of Credits. Loss of Segment payload is marked with a black circle at the end of an arrow. CPortID
the sending side

![Figure 90 — Discard of Segment Payload Due to Lack of Credits](images/fig-90.png)

**Figure 90 — Discard of Segment Payload Due to Lack of Credits**

Figure 91 illustrates the data transmission procedure using Controlled Segment Dropping to allow reception

|  |
|---|
|  |
| T_LocalBufferSpace=200 |
|  |


![Figure 91 — Successful Data Transmission With Controlled Segment Dropping](images/fig-91.png)

**Figure 91 — Successful Data Transmission With Controlled Segment Dropping**

The MSC depicted in Figure 92 exemplifies a situation where, due to interim lack of credits, parts of the overall Message are lost. According to the Service Primitive definitions and the reassembling feature this is signaled to the receiving CPort User by tagging the delivered Message with FRAGMENT_AFTER_GAP. Loss of Segment payload is marked with a black circle at the end of an arrow. CPortID parameters are omitted in the figure to enhance readability.


![Figure 92 — Unsuccessful Data Transmission Due to Interim Lack of Credits](images/fig-92.png)

**Figure 92 — Unsuccessful Data Transmission Due to Interim Lack of Credits**

