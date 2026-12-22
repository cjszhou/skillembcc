---
spec: UniPro
spec_version: "v1.8"
section: "8.10.1"
title: "8.10.1 Data T_PDUs"
parent_sections: ["8 Transport Layer (L4)", "8.10 Structure and Encoding of Transport Protocol Data Units"]
pdf_pages: "253-254"
printed_pages: "231-232"
has_tables: true
figures: ["83"]
---

# 8.10.1 Data T_PDUs

Table 78 lists the Data Transport Protocol Data Unit (DT T_PDU) types that shall be supported.


**Table 78 — Transport Layer PDU Types**
| T_PDU Name | Mnemonic | Overall Header Size | Remarks/Limitations | Section |
|---|---|---|---|---|
| Data T_PDU with short header | DT SH T_PDU | 8-bit | Payload is limited to T_MTU | 8.10.1.1 |


##### 8.10.1.1 DT SH T_PDU

The current version of UniPro only defines a DT T_PDU with a short header, referred to as DT SH T_PDU and identified by the L4s bit set to ‘1’. The DT SH T_PDU is used to transfer User data between peer CPorts.

| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
| L4s=1 | DestCPortID_Enc |  |  |  |  |  | FCT EOM |
| Payload – Byte 0 |  |  |  |  |  |  |  |
| . . . |  |  |  |  |  |  |  |
| Payload – Byte n-1 ( n <= T_MTU) |  |  |  |  |  |  |  |


![Figure 83 — Data T_PDU with Short Header (DT SH T_PDU)](images/fig-83.png)

**Figure 83 — Data T_PDU with Short Header (DT SH T_PDU)**

The natural T_PDU granularity is bytes, i.e. any integral number of data bytes in the range from 0 to T_MTU can be transferred.
