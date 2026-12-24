---
spec: M-PHY
spec_version: "v5.0"
section: "A.4.3"
title: "A.4.3 Effective Configuration Single-step Update and Local RESET"
parent_sections: ["Annex A Signaling Interface Description (normative)", "A.4 Interface Usage Examples"]
pdf_pages: "207-208"
printed_pages: "187-188"
has_tables: true
figures: ["59", "60"]
---

# A.4.3 Effective Configuration Single-step Update and Local RESET

Figure 59 shows a single-step (atomic) update of the effective configuration bank followed by a local RESET.
|  |  |  |
|---|---|---|
| Don’t Care | Don’t Care | Don’t Care |
| Don’t Care | Don’t Care | Don’t Care |
| Don’t Care | Don’t Care | Don’t Care |
|  | Shadow Memory Contents |  |
| Previous Settings |  | Default Settings |

RX_Reset
RX_CfgClk
RX_CfgEnbl
RX_AttrID

![Figure 59 — Interface Behavior for RX_CfgUpdt and RX_Reset](images/fig-59.png)

**Figure 59 — Interface Behavior for RX_CfgUpdt and RX_Reset**

At T1, the Protocol Layer sets RX_CfgUpdt to “1” for one cycle of RX_CfgClk to upload the entire shadow memory bank into the effective configuration bank in one step. The Protocol Layer holds RX_CfgEnbl at “0” for this operation. RX_AttrID, RX_AttrWRn, and RX_AttrWrVal are ignored by the M-RX. The M-RX processes the command on the rising edge of RX_CfgClk at T2, when the entire shadow memory is uploaded into the effective configuration bank. The M-RX then sets RX_CfgRdyN to “1” and holds the value until the change in the M-RX configuration is complete and the M-RX is ready to perform subsequent write operations. At T3, the M-RX sets RX_CfgRdyN to “0”on the rising edge of RX_CfgClk. At T4, the Protocol Layer sets RX_Reset to “1”, asynchronous to RX_CfgClk, causing a local RESET. The M-RX asynchronously sets RX_CfgRdyN to “1” in response, and holds the value until the Protocol Layer sets RX_Reset to “0”, which occurs at T5, and it finishes processing the local RESET. Once the M-RX is ready to perform subsequent write operations, it sets RX_CfgRdyN to “0”, which occurs synchronously at T6.
A.4.4

#### A.4.4 Received LINE-RESET

Figure 60 shows a Type-I M-RX receiving a LINE-RESET.

|  |  |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
| Don’t Care |  |
|  |  |
|  |  |
| Don’t Care |  |
|  |  |
| Don’t Care |  |
|  |  |
| Previous Settings | Default Settings |

RXDP/RXDN
RX_Reset
RX_LineReset
RX_CfgClk
RX_CfgRdyN
RX_CfgUpdt
RX_CfgEnbl
RX_AttrID
RX_AttrWRn
RX_AttrRdVal
RX_AttrWrVal
Internal M-RX Configuration

![Figure 60 — Interface Behavior for LINE-RESET](images/fig-60.png)

**Figure 60 — Interface Behavior for LINE-RESET**

