---
spec: JESD220G
spec_version: "UFS 4.1"
section: "5.4.1-5.4.3"
title: "5.4.1 UFS Physical Layer Signals ... 5.4.3 MIPI UniPro Related Attributes"
parent_sections: ["5 UFS Architecture Overview", "5.4 UFS Interconnect (UIC) Layer"]
pdf_pages: "33-34"
printed_pages: "13-14"
has_tables: true
figures: []
---

# 5.4.1 UFS Physical Layer Signals

The UFS physical layer defines the physical portion of the UFS interface that connects UFS device and UFS host. This is based on MIPI M-PHY specification. UFS interface can support multiple lanes in each direction. Each lane consists of a differential pair. Basic configuration is based on one transmit lane and one receive lane. Optionally, a UFS device may support two downstream lanes and two upstream lanes. An equal number of downstream and upstream lanes shall be provided in each link. Table 5.1 summarizes the signals required for a UFS device. Only the single lane, per direction, per link, configuration is shown. See clause 6 and clause 8 for full details about UFS signals.


**Table 5.1 — UFS Signals**
| Name | Type | Description |
|---|---|---|
| REF_CLK | Input | Reference clock Relatively low speed clock common to all UFS devices in the chain, used as a reference for the PLL in each device. |
| DIN_t DIN_c | Input | Downstream lane input Differential input true and complement signal pair. |
| DOUT_t DOUT_c | Output | Upstream lane output Differential output true and complement signal pair. |
| RST_n | Input | Reset UFS Device hardware reset signal |


#### 5.4.2 MIPI UniPro

In UFS, UniPro is responsible for management of the link, including the PHY. NOTE  Device management is outside the scope of the interconnect layer and is the responsibility of the upper layers. The basic interface to the interconnect layer is UniPro definition of a CPort. CPort is used for all data transfer as well as all control and configuration messages. In general, multiple CPorts can be supported on a device and the number of CPorts is implementation dependent. Traffic sent over UniPro link can be classified as TC0 or TC1 traffic class with TC1 as higher priority traffic class. This version of UFS standard only uses a single CPort and TC0 traffic class. UFS takes advantage of the basic types of UniPro services. These include data transfer service, and config/control/status service. For more details, please refer to clause 9, UIC layer: MIPI UniPro, and MIPI UniPro specification [MIPI- UniPro].

#### 5.4.3 MIPI UniPro Related Attributes

In general the UniPro related attributes, values and use of them are defined in the MIPI UniPro specification. The attributes may be generic for all UniPro applications and thus out of scope of this document. Following attributes are defined in this standard specifically for UFS application as indicated in Table 5.2.


**Table 5.2 — ManufacturerID and DeviceClass Attributes**
| Attribute | AttributeID(1) | Value | Description |
|---|---|---|---|
| DME_DDBL1_ManufacturerID | 0x5003 |  | MIPI manufacturer ID. MIPI MID shall be used in this Attribute also for UFS applications. The ID can be requested from MIPI. |
| DME_DDBL1_DeviceClass | 0x5002 | Memory = 0x02 Host = 0x03 | UniPro DeviceClass ID for UFS application |
| NOTE 1 Reference MIPI Alliance Specification for Device Descriptor Block [MIPI-DDB] |  |  |  |

