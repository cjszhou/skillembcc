---
spec: M-PHY
spec_version: "v5.0"
section: "A.1-A.2"
title: "A.1 One Hot Coding of Control Symbols ... A.2 The M-RX Signaling Interface"
parent_sections: ["Annex A Signaling Interface Description (normative)"]
pdf_pages: "189-190"
printed_pages: "169-170"
has_tables: true
figures: ["55"]
---

# A.1 One Hot Coding of Control Symbols

Table 48 defines the One-Hot coding of control symbols.
| One-Hot Code | Type of Control Symbol at TX | Type of Control Symbol at RX |
|---|---|---|
| 0000 0000 | Reserved | Reserved |
| 0000 0001 | MARKER0 | MARKER0 |
| 0000 0010 | MARKER1 | MARKER1 |
| 0000 0100 | MARKER2 | MARKER2 |
| 0000 1000 | MARKER3 | MARKER3 |
| 0001 0000 | MARKER4 | MARKER4 |
| 0010 0000 | MARKER5 | MARKER5 |
| 0100 0000 | MARKER6 | MARKER6 |
| 1000 0000 | FILLER | FILLER |

A.2

### A.2 The M-RX Signaling Interface

A schematic overview of the M-RX signaling interface is shown in Figure 55.

| SLEEP/STALL/HIBERN8? 8 8 INLINE/ OFFLINE 8 detection and Write Control/ Update Logic ENBL LINE-RESET? | 8 8 1/2/4/8 1/2/4/8 10/20/40/80 1/2/4/8 RCV RXDP RXDN |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |

RX_InLnCfg* - This signal is optional. Implementations may choose appropriate fixed value for backward compatibility.

![Figure 55 — M-RX Signal Interfaces Diagram](images/fig-55.png)

**Figure 55 — M-RX Signal Interfaces Diagram**

A.2.1

#### A.2.1 M-RX Signal Description

In Table 49 through Table 51, entries in the “Direction” column specifies the direction of each signal from the perspective of the M-RX. An input signal (abbreviated as “I”) is driven by the Protocol Layer. An output signal (abbreviated as “O”) is driven by the M-RX. The “Detection Type” column indicates the relevant condition for a given signal. A Detection Type of “Level” means the relevant information is either a high or low level on the signal. A Detection Type of “Transition” means a change from high-to-low or low-to-high causes the described action. A Detection Type of “Clock” indicates the signal is used to synchronize other signals on the interface. A Detection Type of “Asynch” means the signal changes state asynchronously to the relevant clock signal.
