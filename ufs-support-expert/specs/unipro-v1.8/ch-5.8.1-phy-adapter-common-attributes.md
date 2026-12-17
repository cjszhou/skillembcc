---
spec: UniPro
spec_version: "v1.8"
section: "5.8.1"
title: "5.8.1 PHY Adapter Common Attributes"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.8 Management Information Base and Protocol Constants"]
pdf_pages: "148-150"
printed_pages: "126-128"
has_tables: true
figures: []
---

# 5.8.1 PHY Adapter Common Attributes



**Table 23 — PHY Adapter Protocol Constants**
| Constant | Description | Type | Unit | Value |
|---|---|---|---|---|
| PA_MaxDataLanes | The maximum number of PHY data Lanes supported by the PA Layer | Integer | Lane | 4 |
| PA_PeerWakeTimeout | The maximum time allowed for the peer to complete hibernate exit | Integer | ms | 100 |



**Table 24 — PHY Adapter (gettable, settable) Common Attributes**
| Attribute | Attribute ID | Description | Type | Unit | Valid Attribute Value(s) | Mandatory Value(s) | Reset Value |
|---|---|---|---|---|---|---|---|
| PA_ActiveTxDataLanes | 0x1560 | Active TX Data Lanes | Integer | Lane | 1 to PA_AvailTxDataLanes | 1 | 1 |
| PA_TxTrailingClocks | 0x1564 | Number of PHY byte clock cycles forced without data before a mode change from FAST_STATE or SLOW_STATE to SLEEP_STATE | Integer | Symbol | 0 to 255 | 255 | 255 |
| PA_ActiveRxDataLanes | 0x1580 | Active RX Data Lanes | Integer | Lane | 1 to PA_AvailRxDataLanes | 1 | 1 |



**Table 25 — PHY Adapter (gettable, static) Common Attributes**
| Attribute | Attribute ID | Description | Unit | Valid Attribute Value(s) |
|---|---|---|---|---|
| PA_PHY_Type | 0x1500 | PHY Type | Enum | M-PHY = 1 |
| PA_AvailTxDataLanes | 0x1520 | Available TX Data Lanes | Integer | 1 to PA_MaxDataLanes |
| PA_AvailRxDataLanes | 0x1540 | Available RX Data Lanes | Integer | 1 to PA_MaxDataLanes |
| PA_MinRxTrailingClocks | 0x1543 | Minimum number of PHY byte clock cycles without data to receive before a mode change from FAST_STATE or SLOW_STATE to SLEEP_STATE, or before a pause in data transmission while in FAST_STATE or SLOW_STATE | Integer | 0 to 255 |

126


**Table 26 — PHY Adapter (gettable, dynamic) Common Attributes**
| Attribute | Attribute ID | Description | Unit | Valid Attribute Value(s) |
|---|---|---|---|---|
| PA_TxPWRStatus |  | 0x1567 TX Power State status | Enum | OFF_STATE = 0 FAST_STATE = 1 SLOW_STATE = 2 HIBERNATE_STATE = 3 SLEEP_STATE = 4 |
| PA_RxPWRStatus |  | 0x1582 RX Power State status | Enum | OFF_STATE = 0 FAST_STATE = 1 SLOW_STATE = 2 HIBERNATE_STATE = 3 SLEEP_STATE = 4 |

127
