---
spec: UniPro
spec_version: "v1.8"
section: "D.2"
title: "D.2 Non-Multiplexed CPort Signal Interface"
parent_sections: ["Annex D CPort Signal Interface (informative)"]
pdf_pages: "372-372"
printed_pages: "350-350"
has_tables: false
figures: ["148"]
---

# D.2 Non-Multiplexed CPort Signal Interface

A CPort signal interface supporting internal arbitration is in Figure 148. Internal arbitration is Segment based. This version of the CPort signal interface is dedicated to a single CPort. If more CPorts are needed, more CPort signal interface instances are used. Some of the signals can, however, be shared among many instances of the CPort signal interface.

![Figure 148 — Top Level Non-multiplexed CPort Signal Interface Diagram](images/fig-148.png)

**Figure 148 — Top Level Non-multiplexed CPort Signal Interface Diagram**

D.2.1

#### D.2.1 Signal Definition

The non-multiplexed CPort signal interface, depicted in Figure 149, consists of four signal groups:
- Global, which includes the clock
- T_CO_DATA.req, which includes the short-header data transmission signals
- T_CO_DATA.ind, which includes the short-header data reception signals
- T_CO_FLOWCONTROL.req, which includes the flow-control transmission signals
All signals of the CPort signal interface are synchronous to the rising edge of t_clk.
