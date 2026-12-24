---
spec: M-PHY
spec_version: "v5.0"
section: "A.3"
title: "A.3 The M-TX Signaling Interface"
parent_sections: ["Annex A Signaling Interface Description (normative)"]
pdf_pages: "198-198"
printed_pages: "178-178"
has_tables: false
figures: ["56"]
---

# A.3 The M-TX Signaling Interface

A schematic overview of the M-TX signaling interface is shown in Figure 56.
TX_InLnCfg* - This signal is optional. Implementations may choose appropriate fixed value for backward compatibility.

![Figure 56 — M-TX Signal Interfaces Diagram](images/fig-56.png)

**Figure 56 — M-TX Signal Interfaces Diagram**

A.3.1

#### A.3.1 M-TX Signal Description

In Table 52 through Table 54, entries in the “Direction” column specifies the direction of each signal from the perspective of the M-TX. An input signal (abbreviated as “I”) is driven by the Protocol Layer. An output signal (abbreviated as “O”) is driven by the M-TX. The “Detection Type” column indicates the relevant condition for a given signal. A Detection Type of “Level” means the relevant information is either a high or low level on the signal. A Detection Type of “Transition” means a change from high-to-low or low-to-high causes the described action. A Detection Type of “Clock” indicates the signal is used to synchronize other signals on the interface. A Detection Type of “Asynch” means the signal changes state asynchronously to the relevant clock signal.
