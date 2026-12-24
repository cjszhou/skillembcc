---
spec: UniPro
spec_version: "v1.8"
section: "9.14"
title: "9.14 DME Attributes for QoS Measurement"
parent_sections: ["9 Device Management Entity (DME)"]
pdf_pages: "324-327"
printed_pages: "302-305"
has_tables: true
figures: []
---

# 9.14 DME Attributes for QoS Measurement

Table 107 shows the DME QoS Attributes. All DME QoS Attributes shall be gettable, and some shall be settable. At Cold Reset or Warm Reset, each DME Attribute shall be reset to its corresponding static value, if one exists or to its Reset Value otherwise. During Hibernate, all QoS Attributes shall be retained.


**Table 107 — DME QoS Attributes**
| Attribute | Attribute ID | Unit | Description | Reset Value |
|---|---|---|---|---|
| DME_TX_DATA_OFL (settable, gettable) | 0x5100 | Int | [5:0] TX_DATA_OFL Defines upper count range for TX QoS counter counting transmitted PHY symbols to 2**(TX_DATA_OFL+10) Valid range: 0 to 32 | 0x00 |
| DME_TX_NAC_RECEIVED (settable, gettable) | 0x5101 | Int | [5:0] TX_NAC_RECEIVED Threshold for number of NAC_RECEIVED to trigger DME_QoS.ind(TX) during TX QoS counter counts from 0 to 2**(TX_DATA_OFL+10) Valid range: 0x01 to 0x3F | 0x3F |
| DME_TX_QoS_COUNT (gettable) | 0x5102 | Int | [31:0] TX QoS counter value latched at time of last DME_QoS.ind(TX) Indicates the number of transmitted PHY symbols until QoS problem is flagged Resolution is 2**10 Symbols A value of 1 means that between 1024 and 2047 PHY symbols have been transmitted | 0 |
| DME_TX_DL_LM_ERROR (gettable) | 0x5103 | Int | [5:0] Actual counter value of DL_LM_ERROR.ind (NAC_RECEIVED) events | 0x00 |
| DME_RX_DATA_OFL (settable, gettable) | 0x5110 | Int | [5:0] RX_DATA_OFL Defines upper count range for RX QoS counter counting received valid PHY symbols to 2**(RX_DATA_OFL+10) Valid range: 0 to 32 | 0x00 |
| DME_RX_CRC_ERROR (settable, gettable) | 0x5111 | Int | [5:0] RX_CRC_ERROR Threshold for number of CRC_ERRORs required to trigger DME_QoS.ind(RX) during RX QoS counter counts from 0 to RX_DATA_OFL Valid range: 0x01 to 0x3F | 0x3F |
| DME_RX_QoS_COUNT (gettable) | 0x5112 | Int | [31:0] RX QoS counter value latched at time of last DME_QoS.ind(RX) Indicates the number of received PHY Symbols until QoS problem is flagged Resolution is 2**10 Symbols | 0 |


| DME_RX_DL_LM_ERROR (gettable) | 0x5113 | Int | [5:0] Actual counter value of DL_LM_ERROR.ind (CRC_ERROR) events | 0x00 |
|---|---|---|---|---|
| DME_TXRX_DATA_OFL (settable, gettable) | 0x5120 | Int | [5:0] TXRX_DATA_OFL Defines upper count range for TXRX counter counting the sum of transmitted and received symbols to 2**(TXRX_DATA_OFL+10) Valid range: 0 to 32 | 0x00 |
| DME_TXRX_PA_INIT_REQUEST (settable, gettable) | 0x5121 | Int | [5:0] Threshold for number of PA_INIT requests required to trigger DME_QoS.ind(PA_INIT) during TXRX QoS counter counts from 0 to TXRX_DATA_OFL Valid range: 0x01 to 0x3F | 0x3F |
| DME_TXRX_QoS_COUNT (gettable) | 0x5122 | Int | [31:0] TXRX QoS counter value latched at time of last DME_QoS.ind(PA_INIT) Indicates the sum of transmitted and received PHY symbols until QoS problem is flagged Resolution is 2**10 PHY Symbols | 0 |
| DME_TXRX_DL_LM_ERROR (gettable) | 0x5123 | Int | [5:0] Actual counter value of DL_LM_ERROR.ind (PA_INIT) events | 0x00 |
| DME_QoS_ENABLE (settable, gettable) | 0x5130 | 3-bit word | [0]: TX QoS monitoring enabled [1]: RX QoS monitoring enabled [2]: PA_INIT monitoring enabled Only enabled bits shall generate a DME_QoS.ind QoS counters are reset when the corresponding enable bit is set to b0 | 0x00 |
| DME_QoS_STATUS (gettable) | 0x5131 | 3-bit word | [0]:DME_QoS.ind(TX) detected [1]:DME_QoS.ind(RX) detected [2]:DME_QoS.ind(PA_INIT) detected Reading the QoS_Status resets this attribute | 0x00 |

This page intentionally left blank.
