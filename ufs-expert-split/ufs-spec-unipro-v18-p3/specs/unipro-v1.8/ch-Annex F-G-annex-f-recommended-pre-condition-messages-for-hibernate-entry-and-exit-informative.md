---
spec: UniPro
spec_version: "v1.8"
section: "Annex F-G"
title: "Annex F Recommended Pre-condition Messages for Hibernate Entry and Exit (informative) ... Annex G Alternative High Level Power Mode Change Control (informative)"
parent_sections: []
pdf_pages: "385-388"
printed_pages: "363-366"
has_tables: true
figures: []
---

# Annex F Recommended Pre-condition Messages for Hibernate Entry and Exit (informative)

Annex F Recommended Pre-condition Messages for Hibernate Entry and Exit (informative) This annex provides an informative description of the pre-condition Messages that are exchanged at the Application level during Hibernate Entry Phase 1 flow. The pre-condition Messages ensure that no additional Messages are transmitted and received by the UniPro stack and all potential Links are identified to hibernate between the two UniPro Devices. There are two types of pre-condition Messages initiated by an Application, inactivity Messages and Link information Messages. Inactivity pre-condition Messages allow Applications to exchange inactivity states of the local and peer Applications. The protocol for detecting inactivity or idleness should be defined by the Application. This Message might be detected by using an inactivity timer to detect idleness of the Application. When the inactivity timer expires, an Application Attribute is set to TRUE indicating that the Application is in an idle state. The inactivity pre-condition Message can read this Attribute and use it to detect inactivity in the Application. The initial value of an inactivity timer might be restored once an Application exits hibernate. An inactivity pre-condition Message is intended to allow easier entry into hibernate. Once inactivity of a Link is detected, the Application strengthens its confidence that no additional Segments, Packets or Frames are outstanding in the UniPro stack. Link information-related pre-condition Messages might be used to communicate which Links need to be hibernated for hibernate Links between two Devices. For example, Device B in Section 9.5 sent a pre- condition Message commanding Device A to initiate hibernate between Device A and Device B. The protocol for sharing Link information should be defined by the Application.
This page intentionally left blank.
Annex G Alternative High Level Power Mode Change Control (informative) This annex provides an informative description of an alternative way for implementing high level Power Mode Change using only the DME_SET primitive. An implementation that wants to change the power mode of the UniPro stack using DME_SET, rather than DME_POWERMODE, requires additional DME Attributes to hold the L2 timer values for the new power mode. These Attributes are used to set the L2 timer values during the power mode change process at the time PA_LM_PWR_MODE.ind is received. If DME_POWERMODE is used as described in Section9, the parameters for DME_POWERMODE need to be provided as configurable items at the Application Layer. The solution presented in this annex is for the case where changing the power mode is done using only DME_SET Service Primitives in order to simplify the controlling Application. In such a case, the proposed solution can be utilized to avoid proprietary DME_SET-based mechanisms. The Attributes shown in Table 110 are used for L2 timers of the local UniPro stack in a locally initiated power mode change. In a remote power mode change, the value of the Attributes are received through the PA Layer during the power mode change process.


**Table 110 — DME Attributes for DME_SET-based High Level Power Mode Control**
| Attribute | Attribute ID1 | Description | Type | Unit | Valid Attribute Values | Mandatory Values | Reset Value |
|---|---|---|---|---|---|---|---|
| DME_LocalFC0ProtectionTimeOutVal | 0xD041 | Stores the FC protection timeout value for TC0 applied with the next power mode change | Integer | µs | 0 (OFF), 1 to 65535 |  | 8191 |
| DME_LocalTC0ReplayTimeOutVal | 0xD042 | Stores the Replay timeout value for TC0 applied with the next power mode change | Integer | µs | 0 (OFF), 1 to 65535 |  | 65535 |
| DME_LocalAFC0ReqTimeOutVal | 0xD043 | Stores the request timeout value for TC0 applied with the next power mode change | Integer | µs | 0 (OFF), 1 to 65535 |  | 32767 |
| DME_LocalFC1ProtectionTimeOutVal | 0xD044 | Stores the FC protection timeout value for TC1 applied with the next power mode change | Integer | µs | 0 (OFF), 1 to 65535 |  | 8191 |
| DME_LocalTC1ReplayTimeOutVal | 0xD045 | Stores the Replay timeout value for TC1 applied with the next power mode change | Integer | µs | 0 (OFF), 1 to 65535 |  | 65535 |
| DME_LocalAFC1ReqTimeOutVal | 0xD046 | Stores the request timeout value for TC1 applied with the next power mode change | Integer | µs | 0 (OFF), 1 to 65535 |  | 32767 |

1. Recommended vendor-specific values.
366
