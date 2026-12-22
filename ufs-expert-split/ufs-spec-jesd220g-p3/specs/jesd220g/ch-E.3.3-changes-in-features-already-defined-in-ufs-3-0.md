---
spec: JESD220G
spec_version: "UFS 4.1"
section: "E.3.3"
title: "E.3.3 Changes in Features Already Defined in UFS 3.0"
parent_sections: ["Annex E (Informative) Differences Between Revisions", "E.3 Changes between JESD220E and its Predecessor JESD220D (January 2018)"]
pdf_pages: "532-533"
printed_pages: "512-513"
has_tables: false
figures: []
---

# E.3.3 Changes in Features Already Defined in UFS 3.0

Changes related to features already defined in the previous version of the standard are summarized in the following:
- 
Added the following Exception Events: PERFORMANCE_THROTTLING and WRITEBOOSTER_FLUSH_NEEDED. See 13.4.12 “Exception Events Mechanism”. Several clarifications were added and editorial changes were implemented in addition to what is summarized in this annex.
E.4

### E.4 Changes between JESD220D and its Predecessor JESD220C (March 2016)

E.4.1

#### E.3.1 New Features or New Definitions

The following items were added:
- 
VCC = 2.5V, see 4.2 “Interface Features” and 6 “UFS ELECTRICAL: CLOCK, RESET, SIGNALS AND SUPPLIES”
- 
M-PHY(R) HS-GEAR4, see 6.4 “Reference Clock” and 8.7 “UFS PHY Attributes”
- 
bRefClkGatingWaitTime attribute, see 6.4 “Reference Clock”
- 
Extended temperature ranges, see  6.6 “Absolute Maximum DC Ratings and Operating Conditions”
- 
M-PHY(R) Adapt, see 8.6
- 
Error History Mode (MODE = 1Ch) in READ BUFFER Command, see 11.3.27.3
- 
RPMB Regions, see 12.4 RPMB
- 
Refresh Operation, see 13.4.14
- 
Temperature Event Notification, see 13.4.15 E.4.2

#### E.3.2 Changes in Clause 2 “Normative Reference”

- 
M-PHY(R) specification: from version 3.00 to version 4.1.
- 
Unified Protocol (UniPro) specification: from version 1.6 to version 1.8. Added the following specifications:
- 
JEDEC Standard Manufacturer’s identification code, JEP106
- 
JEDEC Multichip Packages (MCP) and Discrete eMMC, e2MMC, and UFS, JESD21C E.4.3

#### E.4.3 Changes in Features Already Defined in UFS 2.1

Changes related to features already defined in the previous version of the standard are summarized in the following:
- 
Support for HS-GEAR3 has been changed to mandatory, see 4.1 “General Features”
- 
Removed VCC = 1.8V, see 6 “UFS ELECTRICAL: CLOCK, RESET, SIGNALS AND SUPPLIES”
- 
Support for READ BUFFER command has been changed to mandatory, see Table 11.1
- 
Removed 52 MHz reference clock frequency, see 6.4
- 
Support for some M-PHY features has been changed to optional (PWM‐G2 to PWM‐G4, small amplitude, LCC functionality), see 8
- 
Added Unit Attention Condition details, see 10.8.9 Several clarifications were added and editorial changes were implemented in addition to what is summarized in this annex.
