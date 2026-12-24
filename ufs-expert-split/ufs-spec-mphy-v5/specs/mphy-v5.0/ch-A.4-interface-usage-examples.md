---
spec: M-PHY
spec_version: "v5.0"
section: "A.4"
title: "A.4 Interface Usage Examples"
parent_sections: ["Annex A Signaling Interface Description (normative)"]
pdf_pages: "205-205"
printed_pages: "185-185"
has_tables: true
figures: ["57"]
---

# A.4 Interface Usage Examples

To aid in the design of a conformant implementation, the following use-cases are provided depicting the required interface behavior. A.4.1

#### A.4.1 Attribute Read from Effective Configuration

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
