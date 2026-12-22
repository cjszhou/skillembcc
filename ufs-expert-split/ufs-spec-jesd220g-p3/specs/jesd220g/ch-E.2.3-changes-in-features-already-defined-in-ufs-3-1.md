---
spec: JESD220G
spec_version: "UFS 4.1"
section: "E.2.3"
title: "E.2.3 Changes in Features Already Defined in UFS 3.1"
parent_sections: ["Annex E (Informative) Differences Between Revisions", "E.2 Changes between JESD220F and its Predecessor JESD220E (January 2020)"]
pdf_pages: "531-532"
printed_pages: "511-512"
has_tables: false
figures: []
---

# E.2.3 Changes in Features Already Defined in UFS 3.1

- 
M-PHY HS-Gear5 is mandatory, see 4.1
- 
M-PHY LS support reduced to Gear1 only, see 4.1
- 
Support for VCC=3.3V dropped, see 4.2, 6.3
- 
BER reduced from under 10-10 to 10-12, see 4.2
- 
Reference clock frequency of 52.0MHz reintroduced, now as default, see 6.4
- 
Reference clock phase noise parameter refined as Random Jitter and Deterministic Jitter, see 6.4
- 
Power Parameter element format change, see 7.4.3
- 
UFS PHY capability listed attributes reduced to set that differs from M-PHY 5.0, see 8.7
- 
UFS Target Port Identifiers updated, see 9.1
- 
Extended Header Segments enabled, see 10.6
- 
Out of order data sequencing with added hinting, see 10.7.14
- 
READ BUFFER command available at Boot Ready for Error Log, see 13.1.3.3
- 
Existing RPMB renamed Normal RPMB, see 12.4
- 
Clarified bDataOrdering in Geometry Descriptor, see 14.1.4.4
- 
RPMB bLogicalBlockSize and qLogicalBlockCount adapted for use with Advanced RPMB, see 14.1.4.6
- 
Further definition of OEM ID STRING DESCRIPTOR, see 14.1.4.11
- 
Clarified bOutOfOrderDataEn Attribute, see 14.3
- 
Moved (informative) Differences between Specification Revisions from Annex B to Annex E Several clarifications were added and editorial changes were implemented in addition to what is summarized in this annex.
E.3

### E.3 Changes between JESD220E and its Predecessor JESD220D (January 2018)

E.3.1

#### E.3.1 New Features or New Definitions

The following items were added:
- 
UFS-DeepSleep Power Mode, see 7.4 “UFS Device Power Modes and LU Power Condition”
- 
Performance Throttling, see 13.4.17 “Performance Throttling Event Notification”
- 
WriteBooster, see 13.4.18 “Write” E.3.2

#### E.3.2 Changes in Clause 2 “Normative Reference”

Added the following documents:
- 
Application Note for UniPro® v1.8
- 
UFS Host Performance Booster (HPB) Extension Specification E.3.3

#### E.3.3 Changes in Features Already Defined in UFS 3.0

Changes related to features already defined in the previous version of the standard are summarized in the following:
- 
Added the following Exception Events: PERFORMANCE_THROTTLING and WRITEBOOSTER_FLUSH_NEEDED. See 13.4.12 “Exception Events Mechanism”. Several clarifications were added and editorial changes were implemented in addition to what is summarized in this annex.
