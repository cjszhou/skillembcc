---
spec: UniPro
spec_version: "v1.8"
section: "9.12-9.13"
title: "9.12 DME DDB L1 ... 9.13 Quality of Service Monitoring"
parent_sections: ["9 Device Management Entity (DME)"]
pdf_pages: "321-322"
printed_pages: "299-300"
has_tables: true
figures: []
---

# 9.12 DME DDB L1

Table 106 shows the DME DDB L1 Attributes, which are copies of the DME User’s DDB L1 parameters. See [MIPI01] for the definition of these parameters. All DME DDB L1 Attributes shall be gettable, and may be settable. Parameters should be settable if functionality sharing is desired. If DME_DDBL1_Revision is read as zero, the DME_DDBL1 Attributes are unpredictable and invalid. If DME_DDBL1_Revision is read as a non-zero value, all DME_DDBL1 Attributes are valid and read-only. At reset, each settable DME Attribute shall be reset to its corresponding static value, if one exists or to its Reset Value otherwise.


**Table 106 — DDB L1 Attributes**
| Attribute | Attribute ID1 | Unit | Description | Reset Value |
|---|---|---|---|---|
| DME_DDBL1_Revision | 0x5000 | Int | The revision of the DDB Specification supported by this Device, encoded as major- version * 0x10 + minor-version The value shall be 0x10 (DDB v1.0) | 0x00 |
| DME_DDBL1_Level | 0x5001 | Int | Eight-bit field indicating the DDB support: b0: DDB Level 1 support. Shall be 0b1 b1: DDB Level 2 get support. Shall be 0b1 if, and only if, the GET-DDB-LEVEL2 Service is supported. If b1 is set to ‘1’, then b0 shall also be set to ‘1’ b2: DDB Level 2 set support. Shall be 0b1 if, and only if, the SET-DDB-LEVEL2 Service is supported. If b2 is set to ‘1’, both b0 and b1 shall also be set to ‘1’ b[7:3]: Reserved: Shall be 0b00000 | 0x1 (no support for DDB L2) Allow also the DDB L2 indications, with the limitation that it is up to the function-specific driver to fetch DDB L2. |
| DME_DDBL1_DeviceClass | 0x5002 | Int | The Device Class ID of the DME User, as specified by the MIPI Alliance If the Device does not conform to a specified Device class, the value shall be zero | N/A |
| DME_DDBL1_ManufacturerID | 0x5003 | Int | Manufacturer ID of the DME User, as specified by the MIPI Alliance | N/A |
| DME_DDBL1_ProductID | 0x5004 | Int | The Manufacturer's internal product ID of the DME User | N/A |
| DME_DDBL1_Length | 0x5005 | Int | The length of any DDB Level 2 data (see [MIPI01]) For Devices supporting only DDB Level 1, the value shall be zero | N/A |

1 Attributes 0x5000 to 0x5005 correspond to the DDB Level 1 fields and their offsets defined in [MIPI01]. The DME Attributes listed in Table 106 should be retained during Hibernation. Those Attributes are simple and do not cause any implicit action when set.

### 9.13 Quality of Service Monitoring

Typically, the UniPro stack manages to repair many potential Link problems without the need to notify the Application Layer. Repair mechanisms of the stack include L2 re-transmission and successful handling of PA_INIT.req. Nevertheless, any successful repair sequence requires Link bandwidth that is no longer available for the Application. Therefore, it may be useful for an Application to understand how often such repair attempts are made. The DME implements Quality of Service monitoring using a simple counting scheme, counting error events and comparing them against the number of correctly received or transmitted bytes. When the error counter exceeds a programmed threshold before the byte counter overflows, a DME_QoS.ind is issued to the Application and both counters are reset. When the byte counter overflows before the error counter has reached the programmed threshold, both counters are reset without triggering a DME_QoS.ind. The DME provides Link quality monitoring for the following purposes:
- Detection of re-occurring repaired fatal error conditions on the Link (PA_INIT loop). This kind of
detection is useful if capabilities exchanged between local and peer permit a potential operation at a higher M-PHY Gear, but the physical interconnect between local and peer Device does not, or, after Line quality degradation, no longer satisfies channel characteristics defined in [MIPI02].
- Detection of degraded inbound or outbound Link quality, to allow an Application to issue an
ADAPT sequence for a Link running in HS-G4. This kind of detection is used to monitor a slowly degrading Link quality, e.g. one being affected by temperature and voltage variations, against the expected M-PHY bit error rate. Inbound and Outbound Links may be monitored from both peers of the Link. An Application is responsible for devising a QoS monitoring scheme that avoids conflicts resulting from local and peer Device monitoring of the same Link. Applications that define Link control from only one side of the Link should apply QoS monitoring from the Device that controls the Link’s power modes. The implementation of a QoS monitoring is mandatory for any Device that actively controls the power mode of the Link. QoS monitoring is only available during LinkUp and LinkCfg. During all other states, QoS monitoring is inactive. During Hibernate QoS status is retained, and QoS monitoring is resumed when exiting Hibernate.
