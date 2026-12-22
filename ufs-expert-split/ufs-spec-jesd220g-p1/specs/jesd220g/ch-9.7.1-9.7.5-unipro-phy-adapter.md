---
spec: JESD220G
spec_version: "UFS 4.1"
section: "9.7.1-9.7.5"
title: "9.7.1 UniPro PHY Adapter ... 9.7.5 UniPro Device Management Entity Transport Layer"
parent_sections: ["9 UFS UIC Layer: MIPI Unipro", "9.7 Options and Tunable Parameters of UniPro"]
pdf_pages: "85-88"
printed_pages: "65-68"
has_tables: true
figures: ["9.2"]
---

# 9.7.1 UniPro PHY Adapter

| UFS Port | UFS Port IDs |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  | 19 | 18 | 17 | 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Initiator Port Identifier (I) | Device ID = 000 0000b |  |  |  |  |  |  | CPort ID = 0 0000b |  |  |  |  | Initiator ID |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | EXT_IID |  |  |  | IID |  |  |  |
| Target Port Identifier (T) | Device ID = 000 0001b |  |  |  |  |  |  | CPort ID = 0 0000b |  |  |  |  | 0000b |  |  |  | 0000b |  |  |  |

For MIPI M-PHY related attribute values and implementation options as defined by UFS refer to 8.7, UFS PHY Attributes. In UFS system, host and device use the same reference clock, therefore skip symbol insertion functionality is not used and its implementation is optional.
9.6.1 UFS device shall support the following physical lane connections:
- 
One lane o Tx physical lane 0 connected to Rx physical lane 0
- 
Two lanes o Tx physical lane 0 connected to Rx physical lane 0 o Tx physical lane 1 connected to Rx physical lane 1

![Figure 9.2 — Physical Lane Connections](images/fig-9-2.png)

**Figure 9.2 — Physical Lane Connections**


#### 9.7.2 UniPro Data Link Layer

- 
Shall implement the Data Link Layer Traffic Class “Best Effort” (TC 0)
- 
Data Link Layer Traffic Class 1 (TC1: ‘Low Latency’) is not required
- 
TX preemption capability is not required
- 
Shall provide at least DL_MTU bytes of Data Link Layer RX and TX buffering
- 
Shall support transmission and reception of maximum sized L2 frames (DL_MTU)

#### 9.7.3 UniPro Network Layer

- 
Shall support transmission and reception of maximum sized L3 packets (N_MTU)

#### 9.7.4 UniPro Transport Layer

- 
UFS Hosts and UFS Devices shall implement at least 1 CPort NOTE This standard only requires and uses a single CPort on either side of the Link.
- 
UFS does not mandate any CPort arbitration scheme beyond the UniPro default if more than one CPort is implemented
- 
Shall support the UniPro Test Feature
- 
UFS does not require the UniPro End-to-End Flow Control mechanism o UFS will not use ‘Controlled Segment Dropping’ (CSD)
- 
Hence CSD shall be disabled
- 
UFS will not use "CPort Safety Valve" (CSV). Hence, CSV shall be disabled.
- 
Shall support transmission and reception of maximum sized L4 segments (T_MTU).

#### 9.7.5 UniPro Device Management Entity Transport Layer

DME service primitives provide the means to
- 
retrieve or set attributes,
- 
control the reset and run mode of the entire UniPro protocol stack. UFS Hosts and UFS Devices shall implement the following DME service primitives:
- 
DME_GET, DME_SET,
- 
DME_ENABLE,
- 
DME_RESET, DME_ENDPOINTRESET,
- 
DME_LINKSTARTUP, DME_LINKLOST,
- 
DME_HIBERNATE_ENTER, DME_HIBERNATE_EXIT,
- 
DME_POWERMODE,
- 
DME_ERROR. UFS Hosts
- 
shall implement DME_PEER_GET primitive and DME_PEER_SET primitive, which are optional in [MIPI-UniPro]. UFS Devices
- 
shall not use DME_SET primitive to modify the local PA_PWRMode attribute,
- 
shall use DME_RESET only in the following cases: at power-on or hardware reset, or after a DME_LINKLOST.ind,
- 
shall not use the following primitives o DME_PEER_GET.req, DME_PEER_SET.req, o DME_POWERON.req, DME_POWEROFF.req, o DME_ENDPOINTRESET.req, o DME_HIBERNATE_ENTER.req, DME_HIBERNATE_EXIT.req, o DME_POWERMODE.req, DME_TEST_MODE.req.
