---
spec: UniPro
spec_version: "v1.8"
section: "7.8.1"
title: "7.8.1 Data N_PDUs"
parent_sections: ["7 Network Layer (L3)", "7.8 Structure and Encoding of Network Protocol Data Units"]
pdf_pages: "226-226"
printed_pages: "204-204"
has_tables: true
figures: ["77"]
---

# 7.8.1 Data N_PDUs

Table 58 lists the Data Network Protocol Data Units (DT N_PDU) types that shall be supported.


**Table 58 — User-Data Network Layer PDU Types**
| N_PDU Name | Mnemonic | Overall Header Size | Remarks/Limitations | Section |
|---|---|---|---|---|
| Data N_PDU with short L3 header | DT SH N_PDU | 8-bit | Payload length shall be in the range from 1 to N_MTU | 7.8.1.1 |


##### 7.8.1.1 DT SH N_PDU

If the L3s bit is set to ‘1’, the N_PDU is known as DT SH N_PDU, or a Data N_PDU with a short L3 Header.

| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|
| L3s=1 | DestDeviceID_Enc |  |  |  |  |  |  |
| Payload – Byte 0 |  |  |  |  |  |  |  |
| . . . |  |  |  |  |  |  |  |
| Payload – Byte n-1 (n <= N_MTU) |  |  |  |  |  |  |  |


![Figure 77 — Network Layer Data N_PDU with Short Header (DT SH N_PDU)](images/fig-77.png)

**Figure 77 — Network Layer Data N_PDU with Short Header (DT SH N_PDU)**

The natural DT SH N_PDU granularity is bytes, i.e. any integral number of data bytes, i.e. N_SDU, in the range from 1 to N_MTU can be transferred.
