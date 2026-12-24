---
spec: M-PHY
spec_version: "v5.0"
section: "4.6"
title: "4.6 State Machines"
parent_sections: ["4 Architecture and Operation"]
pdf_pages: "41-42"
printed_pages: "21-22"
has_tables: false
figures: []
---

# 4.6 State Machines

The two types of MODULEs result in two alternate state machines intended for different applications with different application boundary conditions. M-PORTs of different type are not interoperable. Both state machines allow for LS-MODE and HS-MODE operation, each including a BURST data transmission and power saving state. Performance scalability can be achieved by use of these modes combined with GEARs within modes. The main differences between the two state machines are the following:
- 
Signaling scheme for LS-BURST (PWM versus SYS)
- 
Assumptions about availability of auxiliary signals (e.g. reference clock, reset) High level commonalities between the two state-machines are the following:
- 
LS-MODE for transmission in the Mbps speed range
- 
HS-MODE for transmission at Gbps rates
- 
Individual power saving states SLEEP and STALL in LS-MODE and HS-MODE, respectively
- 
Ultra-low power state HIBERN8
- 
LINE controlled state switching between BURSTs and its power saving state
- 
Protocol assisted configuration mechanism Despite the high-level commonalities these aspects are not identical for the two MODULE types, and sometimes not even similar, e.g. LS-MODE with PWM (Type-I) versus SYS (Type-II) signaling. The state-machines in a LANE are similar for M-TX and M-RX, however the state transition conditions are different from both perspectives. Therefore, separate state machines are provided for M-TX and M-RX. LINE-CFG state is no longer supported starting from M-PHY v5.0. This is related to dropping support for optical media converters.
