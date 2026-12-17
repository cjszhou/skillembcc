---
spec: UniPro
spec_version: "v1.8"
section: "Annex D"
title: "Annex D CPort Signal Interface (informative)"
parent_sections: []
pdf_pages: "359-360"
printed_pages: "337-338"
has_tables: false
figures: ["142"]
---

# Annex D CPort Signal Interface (informative)

The CPort signal interface defines a generic signal interface used to connect UniPro CPorts to Applications. The CPort signal interface is the signal-interface equivalent of the T_CO_SAP. The CPort signal interface is informative only. Conformance to the UniPro Specification does not depend on any portion of the signal interface defined herein. This interface is meant as an example of how the more generic T_CO_SAP could be instantiated in an implementation. Arbitration between different CPorts is performed by the UniPro stack using a round-robin scheme. An optional arbitration scheme might be implemented in the Application layer in addition to the arbitration scheme in the UniPro stack. Either option is a design choice that leads to a particular CPort signal interface design. Interfaces for each option are presented in the following sections. Signals can be added or removed from these interfaces as needed. For an implementation that includes the optional arbitration scheme in the Application layer, a multiplexed CPort signal interface is described in Section D.1. In this case, sending more than one Fragment simultaneously is not possible. This interface includes status and arbitration signals, which provide relevant information for the Application. For an implementation that includes the arbitration scheme in the UniPro stack, a non-multiplexed CPort signal interface is described in Section D.2. In this case, more than one Fragment can be sent simultaneously since the T_CO_DATA.req interface is duplicated for each CPort. The CPort signal interface is optimized for a local on-chip interface. As a result, there is no attempt to minimize the number of signals.
D.1

### D.1 Multiplexed CPort Signal Interface

A multiplexed CPort signal interface is presented in Figure 142. If only a single multiplexed CPort interface is implemented, the UniPro L4 arbitration scheme collapses and a UniPro L4 arbiter is no longer required. However, the multiplexed CPort interface requires arbitration in the Application Layer. All CPort streams from the Application are multiplexed into a single physical CPort signal interface at the UniPro boundary. An arbiter is used to select the active CPort stream and CPort ID based on the selected arbitration policy favored by the Application.

![Figure 142 — Top Level Multiplexed CPort Signal Interface Diagram](images/fig-142.png)

**Figure 142 — Top Level Multiplexed CPort Signal Interface Diagram**

CPort arbitration is Segment based. An Application controls which Message Fragment should be sent first, and therefore there is only one set of data lines. The arbiter selects the priority and order of Segments of different CPorts, and can implement any kind of priority scheme such as round-robin or priority encoded.
