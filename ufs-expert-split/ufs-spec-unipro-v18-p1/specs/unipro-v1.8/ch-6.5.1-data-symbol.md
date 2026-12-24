---
spec: UniPro
spec_version: "v1.8"
section: "6.5.1"
title: "6.5.1 Data Symbol"
parent_sections: ["6 Data Link Layer (L2)", "6.5 Structure and Encoding of Protocol Data Units"]
pdf_pages: "177-177"
printed_pages: "155-155"
has_tables: true
figures: ["55", "56"]
---

# 6.5.1 Data Symbol

The DL Layer shall use data symbol to transmit or receive data information. Figure 55 shows the DL Layer data symbol structure. Bit 16 shall be set to ‘0’ for a data symbol in the DL Layer. DL Layer shall use the PA_DATA.req Service Primitive, which is provided by the PHY Adapter Layer to send a data symbol and shall consider PA_SDU received from PA_DATA.ind Service Primitive of the PHY

![Figure 55 — Data Link Layer Data Symbol](images/fig-55.png)

**Figure 55 — Data Link Layer Data Symbol**


#### 6.5.2 Control Symbol

The control symbol shall be used by DL Layer to receive or transmit control information. Bits 15 to 8 form the MS byte, and bits 7 to 0 form the LS byte, of a control symbol. Bit 16 shall be set to ‘1’ for a control symbol in the DL Layer. The DL Layer shall use the PA_ESCDATA.req Service Primitive, which is provided by the PHY Adapter Layer to send a control symbol and shall consider PA_SDU received from PA_ESCDATA.ind Service Primitive that is provided by the PHY Adapter Layer as a control symbol. The identification bit (bit16) is not passed via the Service Primitive. The ESC_DL character is used as a DL Layer control symbol identifier as shown in Figure 56. The LS byte is partitioned into a Control Symbol Type field and a parameter field. The Control Symbol Type field refers to a control symbol identity and the parameter field specifies parameter values that have different meanings

![Figure 56 — Control Symbol Definition](images/fig-56.png)

**Figure 56 — Control Symbol Definition**

Note that data and control symbols can be translated to an encoding scheme suitable for the PHY by the PA Layer. If the underlying PHY supports character coding the control symbol identifier (MS byte of a control symbol) can be translated to a special PHY character. The number of such special PHY characters is limited, and, therefore, Data Link Layer minimizes the number of control symbol identifiers. Table 39 shows the currently defined MS byte of control symbol. The undefined values are reserved for future use. The DL Layer shall not use the reserved values. If received they shall be discarded.


**Table 39 — Control Symbol MS Byte Encoding**
| Control Symbol MS Byte | Tx_Data Bit[16] | Tx_Data, Bits[15:8] | Description |
|---|---|---|---|
| ESC_DL | 1 | 00000001 | DL Layer control symbol identifier |

