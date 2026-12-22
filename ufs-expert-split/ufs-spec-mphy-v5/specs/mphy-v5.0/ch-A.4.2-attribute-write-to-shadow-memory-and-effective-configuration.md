---
spec: M-PHY
spec_version: "v5.0"
section: "A.4.2"
title: "A.4.2 Attribute Write to Shadow Memory and Effective Configuration"
parent_sections: ["Annex A Signaling Interface Description (normative)", "A.4 Interface Usage Examples"]
pdf_pages: "206-207"
printed_pages: "186-187"
has_tables: true
figures: ["58", "59"]
---

# A.4.2 Attribute Write to Shadow Memory and Effective Configuration

Figure 58 shows two attribute writes to the M-RX. In this use-case, an attribute in the shadow memory bank is updated independently of RX_CfgRdyN, then an effective configuration bank attribute is updated only
RX_Reset
|  |  |  |  |  |
|---|---|---|---|---|
| Don’t Care | Valid | Don’t Care | Valid | Don’t Care |
|  | Don’t Care | Don’t Care |  | Don’t Care |

RX_CfgClk
RX_CfgEnbl
RX_AttrID

![Figure 58 — Interface Behavior for Attribute Write Operations](images/fig-58.png)

**Figure 58 — Interface Behavior for Attribute Write Operations**

At T1, on the rising edge of RX_CfgClk, the Protocol Layer sets RX_CfgEnbl and RX_AttrWRn to “1”, and sets the value of RX_AttrID and RX_AttrWrVal. At T2, the M-RX samples these signals on the rising edge of RX_CfgClk and performs the requested operation, in this case updating its shadow memory bank. Since the effective configuration bank is not changed, the M-RX performs the requested operation even though RX_CfgRdyN is “1” at this time. The Protocol Layer, on the rising edge of RX_CfgClk at T2, sets RX_CfgEnbl and RX_AttrWRn to “0”, and optionally sets to “0” RX_AttrID and RX_AttrWrVal. At T3, another write operation is performed in the same manner as the first, which causes the M-RX to write either to the effective configuration bank or to the shadow memory bank, depending on the implementation as this operation is performed by the M-RX when RX_CfgRdyN is “0” as illustrated in this use-case. As a result of the operation, the M-RX optionally sets RX_CfgRdyN to “1” at T4, when the write operation is processed. The M-RX optionally holds RX_CfgRdyN at “1” until the change in the configuration is complete. The M-RX then sets RX_CfgRdyN to “0” synchronously with RX_CfgClk at T5. The M-RX is then ready to perform any subsequent write operation.
A.4.3

#### A.4.3 Effective Configuration Single-step Update and Local RESET

Figure 59 shows a single-step (atomic) update of the effective configuration bank followed by a local RESET.

|  |  |  |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
| Don’t Care | Don’t Care | Don’t Care |
|  |  |  |
|  |  |  |
| Don’t Care | Don’t Care | Don’t Care |
|  |  |  |
| Don’t Care | Don’t Care | Don’t Care |
|  | Shadow Memory Contents |  |
| Previous Settings |  | Default Settings |
|  |  |  |

RX_Reset
RX_CfgClk
RX_CfgEnbl
RX_AttrID

![Figure 59 — Interface Behavior for RX_CfgUpdt and RX_Reset](images/fig-59.png)

**Figure 59 — Interface Behavior for RX_CfgUpdt and RX_Reset**

At T1, the Protocol Layer sets RX_CfgUpdt to “1” for one cycle of RX_CfgClk to upload the entire shadow memory bank into the effective configuration bank in one step. The Protocol Layer holds RX_CfgEnbl at “0” for this operation. RX_AttrID, RX_AttrWRn, and RX_AttrWrVal are ignored by the M-RX. The M-RX processes the command on the rising edge of RX_CfgClk at T2, when the entire shadow memory is uploaded into the effective configuration bank. The M-RX then sets RX_CfgRdyN to “1” and holds the value until the change in the M-RX configuration is complete and the M-RX is ready to perform subsequent write operations. At T3, the M-RX sets RX_CfgRdyN to “0”on the rising edge of RX_CfgClk. At T4, the Protocol Layer sets RX_Reset to “1”, asynchronous to RX_CfgClk, causing a local RESET. The M-RX asynchronously sets RX_CfgRdyN to “1” in response, and holds the value until the Protocol Layer sets RX_Reset to “0”, which occurs at T5, and it finishes processing the local RESET. Once the M-RX is ready to perform subsequent write operations, it sets RX_CfgRdyN to “0”, which occurs synchronously at T6.
