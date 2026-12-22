---
spec: M-PHY
spec_version: "v5.0"
section: "4.9-4.10"
title: "4.9 Multiple LANE Provisions ... 4.10 Test Modes"
parent_sections: ["4 Architecture and Operation"]
pdf_pages: "71-72"
printed_pages: "51-52"
has_tables: false
figures: []
---

# 4.9 Multiple LANE Provisions

This document governs individual LANEs for a LINK. However, the LANE composition of a LINK is not specified by this document. This section specifies the provisions and constraints for multi-LANE SUB-LINK operation. This enables a multitude of possible LANE compositions for LINKs. The fine selection of allowed LANE combinations is left to the protocols on top of the Physical Layer. There shall be no (tight) PHY-level requirements on timing alignment between SUB-LINKs. The LANEs of a SUB-LINK consisting of multiple LANEs may each individually be in ACTIVATED, DISABLED or HIBERN8. Independent activation of multiple LANEs in a SUB-LINK is optional. If independent activation of multiple LANEs in a SUB-LINK is supported, each MODULE shall satisfy all signaling requirements across multiple LANEs used for a SUB-LINK. If independent activation of multiple LANEs in a SUB-LINK is not supported, the number of LANEs in BURST in a SUB-LINK shall only be changed while all LANEs are either in a SAVE state or DISABLED. Individual LANEs of a SUB-LINK should only be DISABLED during initialization after power-up. When ACTIVATED, LANEs of a SUB-LINK shall be in the same MODE at the same RATE. In HS-MODE, both SUB-LINKs shall use the same HS RATE series (A or B). SUB-LINKs may be operated in different GEARs. SUB-LINKs can be operated in different modes. SUB-LINKs may contain different numbers of LANEs. Entry and exit of HIBERN8 of a SUB-LINK is correlated with the state of the SUB-LINK in the opposite direction. A SUB-LINK is considered to be in HIBERN8 when all its LANES are in HIBERN8 or DISABLED. LANE exit and entry of HIBERN8 are initiated from the M-TX side and controlled by the local protocols. The protocols on both sides control LANEs such that both SUB-LINKs enter and exit HIBERN8 more, or less, simultaneously or shortly after each other. The detection means of the M-RX are just triggers for the further protocol action. At least one LANE of a TYPE-I SUB-LINK needs to remain enabled after power up. When the requirement of both SUB-LINKs using the same HS RATE series is violated, proper operation of the LINK is not guaranteed and the behavior is undefined. To resume to normal operation, LINE-RESET on both SUB-LINKs or M-PHY reset at both peers shall be issued. This document does not require functional symmetry of M-TXs and M-RXs for the SUB-LINKs of a LINK. The allocation of PAYLOAD data over multiple LANEs is left to the protocol specifications.

### 4.10 Test Modes

Test modes are special modes of operation which shall not happen during normal operation of a MODULE, which are intended to facilitate electrical, functional and protocol related tests. However, most tests can and should be executed using the normal operating modes. Protocols shall support generation of both burst and continuous mode signaling for the purposes of conformance testing. This may be accomplished via loopback, or dedicated test modes, depending on the application. See Annex B for further information.
