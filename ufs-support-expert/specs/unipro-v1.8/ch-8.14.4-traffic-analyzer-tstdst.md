---
spec: UniPro
spec_version: "v1.8"
section: "8.14.4"
title: "8.14.4 Traffic Analyzer (TstDst)"
parent_sections: ["8 Transport Layer (L4)", "8.14 UniPro Test Feature"]
pdf_pages: "275-280"
printed_pages: "253-258"
has_tables: true
figures: ["95"]
---

# 8.14.4 Traffic Analyzer (TstDst)

TstDst acts as a consumer and analyzer of the incoming T_SDUs. TstDst sits on top of the T_Core as shown in Figure 93. The analysis capability of TstDst is configurable and can be enabled and disabled as desired (see Section 8.14.4.4).

##### 8.14.4.1 Activation

TstDst shall be activated to start consuming the Messages from the associated CPort via an Attribute called T_TstDstOn. If T_TstDstOn is set to FALSE, then TstDst shall be deactivated and does not consume any Messages. If T_TstDstOn is TRUE, TstDst is active and shall consume Messages. TstDstOn shall automatically deactivate itself if any of the following conditions occur:
- T_TstDstOn is set to FALSE.
- A first error is discovered in the incoming Message stream.

##### 8.14.4.2 End-to-End Flow Control

TstDst, as long as it is on, shall use the Flow Control primitives to allow the associated CPort to track the local available buffer space. Three Attributes are available for controlling the flow control Service Primitives. The first Attribute is called T_TstDstFCCredits. It indicates the maximum number of credits that shall be passed by TstDst to the T_CO_FLOWCONTROL.req Service Primitive. The number of credits that the TstDst sends shall be less than or equal to the amount of received data. This means that the TstDst emulates normal Application behavior. If TstDst does not receive any incoming data, then it does not request a T_CO_FLOWCONTROL.req Service Primitive. TstDst tracks the amount of received data and generates an equal amount of end-to-end credits back. Initially, the TstDst end-to-end credits shall be set to 0. When data is received, the amount of data in bytes shall be added to the TstDst end-to-end credits. When T_CO_FLOWCONTROL.req is issued, its Credits parameter value shall be subtracted from the TstDst end-to-end credits. The second Attribute, called T_TstDstInterFCTokenGap defines the period in microseconds at which the T_CO_FLOWCONTROL.req Service Primitive may be issued. The T_CO_FLOWCONTROL.req Service Primitive shall be issued only when TstDst end-to-end credits are available. The Credits parameter of the issued T_CO_FLOWCONTROL.req Service Primitive shall be equal to the lesser of T_TstDstFCCredits and the available TstDst end-to-end credits. The third Attribute is called T_TstDstInitialFCCredits. It indicates the number of credits that shall be passed by the TstDst to T_CO_FLOWCONTROL.req Service Primitive immediately after enabling the TstDst. This Attribute is intended to ensure that the associated CPort tracks the local available buffer space after reset in the test mode which can be used either for issuing End-to-End Flow Control (E2EFC) tokens or Controlled Segment Dropping (CSD).
An example which illustrates the E2EFC behavior within TstDst is shown in Figure 95.
MSC TstDst_E2EFC_Example

![Figure 95 — E2EFC Behavior in TstDst Example](images/fig-95.png)

**Figure 95 — E2EFC Behavior in TstDst Example**


##### 8.14.4.3 Message Counting

When TstDst is on, it shall increment T_TstDstMessageCount every time T_CO_DATA.ind is called with the EOM flag set to TRUE, regardless of the correctness of the Message. When T_CO_DATA.ind is called with the EOM flag set to FALSE, T_TstDstMessageCount shall not be changed. The TstDst shall never automatically clear T_TstDstMessageCount. It is the responsibility of the Tester to set the T_TstDstMessageCount to a known value before TstDst is turned on.

##### 8.14.4.4 Message Analysis

Message analysis functionality is configurable and is controlled via the five Attributes T_TstDstErrorDetectionEnable, TstDstPattern, T_TstDstMessageSize, T_TstDstIncrement and T_TstDstMessageOffset. If T_TstDstErrorDetectionEnable is TRUE, TstDst shall check the size and payload of the incoming Messages based on T_TstDstIncrement and T_TstDstMessageSize. Otherwise, TstDst shall accept incoming Messages without generating any error Messages. T_TstDstPattern indicates the expected pattern for the incoming Messages. T_TstDstMessageSize specifies the expected Message size for the incoming Messages. If there is a mismatch between the incoming Message size and the value of this Attribute and T_TstDstErrorDetectionEnable is set to TRUE, then TstDst shall consider this an error, overwrite the Attribute value with the incoming Message length and follow the error handling procedure explained in Section 8.14.4.4.1. In the case of the sawtooth pattern, T_TstDstIncrement represents the expected increment between two consecutive bytes in the incoming Messages. If there is a mismatch between the actual increment between consecutive bytes and the value of this Attribute and T_TstDstErrorDetectionEnable is set to TRUE, then TstDst shall consider this an error, overwrite the Attribute value with the byte which has the incorrect increment, and follow the error handling procedure explained in Section 8.14.4.4.1. In the case of the sawtooth pattern, T_TstDstMessageOffset represents the index, starting from 1, of the byte which has the incorrect increment. This Attribute shall be set to zero after analyzing every incoming Message and finding no errors within it. If an error is found, then the index of the byte carrying the incorrect increment shall overwrite the Attribute. 8.14.4.4.1 Error Handling Procedure There are three sources of errors at TstDst as listed in Table 90.


**Table 90 — Possible Errors at TstDst**
| Error | Error Code | Description |
|---|---|---|
| FRAGMENT_CORRUPT | 1 | The incoming Message Fragment is labeled as “CORRUPT” by T_CO_DATA.ind |
| INVALID_MSG_SIZE | 2 | Mismatch between the incoming Message length and T_TstDstMessageSize |
| UNEXPECTED_BYTE_VALUE | 3 | In case of the Sawtooth pattern, this error code indicates a mismatch in the increment between the consecutive bytes in the incoming Message and T_TstDstIncrement |

When the TstDst detects any of the errors shown in Table 90, it shall perform the following actions in the given order:
- The TstDst de-activates itself by setting T_TstDstOn to FALSE.
- T_TstDstErrorDetectionEnable is set to FALSE, i.e. Message analyzing is disabled.
- The TstDst sets the T_TstDstErrorCode with the error code that generated the error.
T_TstDstMessageCount shall reflect the index of the faulty Message within the Message stream since T_TstDstMessageCount is incremented on every incoming Message with, or without, error.

##### 8.14.4.5 Summary of TstDst Attributes

At reset, a settable Attribute shall be reset to its corresponding static Attribute, if one exists, and to the Reset Value otherwise. See Section 9 for more details.


**Table 91 — TstDst (settable, gettable) Attributes**
| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| T_TstDstOn | 0x40A1 | The state of TstDst | Boolean | – | FALSE=0 TRUE=1 | FALSE=0 | FALSE |
| T_TstDstErrorDetectionEnable | 0x40A2 | Enable analyzing incoming Messages | Boolean | – | FALSE=0, TRUE=1 |  | FALSE |
| T_TstDstPattern | 0x40A3 | The expected pattern in the incoming Messages | Enum | – | Sawtooth=0 |  | Sawtooth |
| T_TstDstIncrement | 0x40A4 | The expected increment value between two consecutive bytes | Integer | – | 0 to 255 |  | 1 |
| T_TstDstMessageCount | 0x40A5 | Number of received Messages | Integer | Message | 0 to 65535 |  | 0 |
| T_TstDstMessageOffset | 0x40A6 | Offset of error from start of Message | Integer | Byte | 0 to 65535 |  | 0 |
| T_TstDstMessageSize | 0x40A7 | The expected size of incoming Message | Integer | Byte | 0 to 65535 |  | 256 |
| T_TstDstFCCredits | 0x40A8 | The amount of credits passed to the flow control Service Primitive | Integer | Byte | 1 to T_MaxE2EFCCredits |  | 256 |
| T_TstDstInterFCTokenGap | 0x40A9 | The interval in microseconds for which requesting T_CO_FLOWCONTROL.req is skipped The actual duration of the timeout period shall be the value set in the Attribute ±10% | Integer | µs | 0 to 65535 |  | 0 |
| T_TstDstInitialFCCredits | 0x40AA | The initial number of credits passed by the TstDst to T_CO_FLOWCONTROL.req after enabling the TstDst | Integer | Byte | 1 to T_MaxE2EFCCredits |  | 256 |
| T_TstDstErrorCode | 0x40AB | Error code that generated the TstDst disconnection | Enum | – | NO_ERROR=0 FRAGMENT_CORRUPT=1 INVALID_MSG_SIZE=2 UNEXPECTED_BYTE_VALUE=3 |  | NO_ERROR |

257
