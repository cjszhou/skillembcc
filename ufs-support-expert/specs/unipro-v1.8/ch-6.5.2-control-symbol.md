---
spec: UniPro
spec_version: "v1.8"
section: "6.5.2"
title: "6.5.2 Control Symbol"
parent_sections: ["6 Data Link Layer (L2)", "6.5 Structure and Encoding of Protocol Data Units"]
pdf_pages: "177-179"
printed_pages: "155-157"
has_tables: true
figures: ["56"]
---

# 6.5.2 Control Symbol

The control symbol shall be used by DL Layer to receive or transmit control information. Bits 15 to 8 form the MS byte, and bits 7 to 0 form the LS byte, of a control symbol. Bit 16 shall be set to ‘1’ for a control symbol in the DL Layer. The DL Layer shall use the PA_ESCDATA.req Service Primitive, which is provided by the PHY Adapter Layer to send a control symbol and shall consider PA_SDU received from PA_ESCDATA.ind Service Primitive that is provided by the PHY Adapter Layer as a control symbol. The identification bit (bit16) is not passed via the Service Primitive. The ESC_DL character is used as a DL Layer control symbol identifier as shown in Figure 56. The LS byte is partitioned into a Control Symbol Type field and a parameter field. The Control Symbol Type field refers to a control symbol identity and the parameter field specifies parameter values that have different meanings

![Figure 56 — Control Symbol Definition](images/fig-56.png)

**Figure 56 — Control Symbol Definition**

Note that data and control symbols can be translated to an encoding scheme suitable for the PHY by the PA Layer. If the underlying PHY supports character coding the control symbol identifier (MS byte of a control symbol) can be translated to a special PHY character. The number of such special PHY characters is limited, and, therefore, Data Link Layer minimizes the number of control symbol identifiers. Table 39 shows the currently defined MS byte of control symbol. The undefined values are reserved for future use. The DL Layer shall not use the reserved values. If received they shall be discarded.
| Control Symbol MS Byte | Tx_Data Bit[16] | Tx_Data, Bits[15:8] | Description |
|---|---|---|---|
| ESC_DL | 1 | 00000001 | DL Layer control symbol identifier |

Table 40 shows all DL Layer control symbols with the corresponding Control Symbol Type and a short description.


**Table 40 — Control Symbol Type Field Definition**
| Control Symbol | Type | Description |
|---|---|---|
| SOF | 0b000 | Start Of Frame Parameter includes Traffic Class identifier |
| EOF_EVEN | 0b001 | End of Frame for even L2 payload Parameter indicates Frame Sequence Number |
| EOF_ODD | 0b010 | End Of Frame for odd L2 payload Parameter indicates Frame Sequence Number |
| COF | 0b011 | Continuation Of preempted Frame Parameter includes Traffic Class identifier |
|  | 0b100 | Reserved |
| NAC | 0b101 | Start of a Negative Acknowledgment Control Frame Parameter includes a flag to request the peer end reinitialize its TX PHY |
| AFC | 0b110 | Start of an Acknowledgment and Flow Control Frame Parameter includes Traffic Class identifier and AFC type identification |
|  | 0b111 | Reserved |

The remaining values are reserved for future use. The transmitter shall not use reserved Control Symbol Type values. A control symbol received with a reserved Control Symbol Type shall be dropped. Table 41 shows definition of the parameter fields of the DL Layer control symbols.


**Table 41 — Control Symbols Parameter Field Definition**
| Control Symbol | Parameter Field |  |  |  |  |
|---|---|---|---|---|---|
|  | Bit 4 | Bit 3 | Bit 2 | Bit 1 | Bit 0 |
| SOF | TC |  | Reserved |  |  |
| EOF_EVEN | Frame Sequence Number |  |  |  |  |
| EOF_ODD | Frame Sequence Number |  |  |  |  |
| COF | TC |  | Reserved |  |  |
| AFC | TC |  | CReq | Reserved |  |
| NAC | Reserved |  |  |  | RReq |

The DL Layer transmitter shall set the reserved bits to one. The DL Layer receiver shall ignore the reserved bits.
Bit 4 and bit 3 are used for identification of Traffic Class for SOF, COF and AFC control symbols. The usage is defined in Table 42.


**Table 42 — Traffic Class Identification**
| TC | Traffic Class |
|---|---|
| 11 | Reserved |
| 10 | Reserved |
| 01 | TC1 |
| 00 | TC0 |

The DL Layer transmitter shall not use reserved Traffic Class values. A SOF, COF or AFC control symbol received with a reserved TC value shall be dropped.
