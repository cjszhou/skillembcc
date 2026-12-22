---
spec: M-PHY
spec_version: "v5.0"
section: "6"
title: "6 Electrical Interconnect (Informative)"
parent_sections: []
pdf_pages: "135-135"
printed_pages: "115-115"
has_tables: false
figures: ["49"]
---

# 6 Electrical Interconnect (Informative)

This section provides an implementation guideline for the interconnect simulation environment. A methodology is also provided that allows the evaluation of interconnect performance. A LINE is defined as an interconnect between an M-TX and an M-RX that conducts the LANE signals. These signals include differential signaling for both high speed and low speed data transfer. Thus, a LINE should be implemented by means of balanced, differential, point-to-point transmission lines referenced to ground. A LINE might consist of several cascaded transmission lines, such as printed circuit boards, flex-foils, or cable connections that might also include vias and connectors. An M-PHY LANE is a unidirectional connection between an M-TX and an M-RX using a LINE as an interconnect. Overall LANE performance is determined by the combination of these three elements. Figure 49 shows a simple point-to-point interconnect. The interconnect under test should reflect the application such that M-PHY specifications are met at the M-RX inputs. Therefore, the interconnect model needs to include noise source and target components when applicable, e.g. when simulating several LANEs, a supply distribution network, side-band signals, or sensitive or noisy elements such as radio antennas.

![Figure 49 — Point-to-Point Interconnect](images/fig-49.png)

**Figure 49 — Point-to-Point Interconnect**

