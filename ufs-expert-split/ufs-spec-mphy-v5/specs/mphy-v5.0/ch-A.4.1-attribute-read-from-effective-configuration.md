---
spec: M-PHY
spec_version: "v5.0"
section: "A.4.1"
title: "A.4.1 Attribute Read from Effective Configuration"
parent_sections: ["Annex A Signaling Interface Description (normative)", "A.4 Interface Usage Examples"]
pdf_pages: "205-206"
printed_pages: "185-186"
has_tables: true
figures: ["57", "58"]
---

# A.4.1 Attribute Read from Effective Configuration

Figure 57 illustrates an example of an attribute read from the M-RX. The example shows the M-RX effective
RX_Reset
|  |  |
|---|---|
| Valid Don’t Care | Don’t Care Valid Don’t Care |
|  | EFFECTIVE CONFIG VALUE |
| Previous Value | EFFECTIVE CONFIG VALUE |
| Don’t Care | Don’t Care Don’t Care |

RX_CfgClk
RX_CfgEnbl
RX_AttrID

![Figure 57 — Interface Behavior for Attribute Read Operations](images/fig-57.png)

**Figure 57 — Interface Behavior for Attribute Read Operations**

At T1, on the rising edge of RX_CfgClk, the Protocol Layer sets RX_CfgEnbl to “1”, sets RX_AttrWRn to “0”, and sets the value of RX_AttrID to the attribute identifier. At T2, on the rising edge of RX_CfgClk, the M-RX captures the command. In response, the M-RX updates RX_AttrRdVal with the effective configuration bank attribute value and, if implemented, asserts Rx_AttrRdCnf for one RX_CfgClk cycle. Also at T2, the Protocol Layer sets RX_CfgEnbl to “0” on the rising edge of RX_CfgClk. At T3, the Protocol Layer can capture RX_AttrRdVal. The M-RX holds the value on RX_AttrRdVal until a subsequent read operation, or local RESET. At T4, on the rising edge of RX_CfgClk, the Protocol Layer initiates a second read operation. In this instance, the M-RX has set RX_CfgRdyN set to “1” indicating it cannot process a write operation. Note that the read operation is unaffected by the RX_CfgRdyN signal.
A.4.2

#### A.4.2 Attribute Write to Shadow Memory and Effective Configuration

Figure 58 shows two attribute writes to the M-RX. In this use-case, an attribute in the shadow memory bank is updated independently of RX_CfgRdyN, then an effective configuration bank attribute is updated only
RX_Reset

|  |  |  |  |  |
|---|---|---|---|---|
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
| Don’t Care | Valid | Don’t Care | Valid | Don’t Care |
|  |  |  |  |  |
|  | Don’t Care | Don’t Care |  | Don’t Care |

RX_CfgClk
RX_CfgEnbl
RX_AttrID

![Figure 58 — Interface Behavior for Attribute Write Operations](images/fig-58.png)

**Figure 58 — Interface Behavior for Attribute Write Operations**

At T1, on the rising edge of RX_CfgClk, the Protocol Layer sets RX_CfgEnbl and RX_AttrWRn to “1”, and sets the value of RX_AttrID and RX_AttrWrVal. At T2, the M-RX samples these signals on the rising edge of RX_CfgClk and performs the requested operation, in this case updating its shadow memory bank. Since the effective configuration bank is not changed, the M-RX performs the requested operation even though RX_CfgRdyN is “1” at this time. The Protocol Layer, on the rising edge of RX_CfgClk at T2, sets RX_CfgEnbl and RX_AttrWRn to “0”, and optionally sets to “0” RX_AttrID and RX_AttrWrVal. At T3, another write operation is performed in the same manner as the first, which causes the M-RX to write either to the effective configuration bank or to the shadow memory bank, depending on the implementation as this operation is performed by the M-RX when RX_CfgRdyN is “0” as illustrated in this use-case. As a result of the operation, the M-RX optionally sets RX_CfgRdyN to “1” at T4, when the write operation is processed. The M-RX optionally holds RX_CfgRdyN at “1” until the change in the configuration is complete. The M-RX then sets RX_CfgRdyN to “0” synchronously with RX_CfgClk at T5. The M-RX is then ready to perform any subsequent write operation.
