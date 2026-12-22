---
spec: JESD220G
spec_version: "UFS 4.1"
section: "E.2.1-E.2.2"
title: "E.2.1 NEW Features or New Definitions ... E.2.2 Changes in Clause 2 Normative Reference"
parent_sections: ["Annex E (Informative) Differences Between Revisions", "E.2 Changes between JESD220F and its Predecessor JESD220E (January 2020)"]
pdf_pages: "530-531"
printed_pages: "510-511"
has_tables: false
figures: []
---

# E.2.1 NEW Features or New Definitions

The following items were added:
- 
Optional LSS signal added for HighSpeed-LinkStartup control, see 6.1
- 
Electrostatic Discharge Sensitivity Characteristics added, see 6.1
- 
M-PHY HS reference clock operating requirements added, see 6.4
- 
REF_CLK frequency detection added for HS-LS, see 6.4
- 
Optional RZQ1 and RZQ2 added, see 6.6
- 
AC noise specification added, see 6.8
- 
EXT_IID added to extend Initiator ID, see 10.6.2(k)
- 
BARRIER Command added, see 11.3.29. 13.4.19
- 
RPMB Purge added, see 12.2.2.4.1
- 
Advanced RPMB using EHS added, see 12.4
- 
qTimestamp available for tagging Error Log entries, see 13.4.9
- 
Added Vendor Specific Descriptor, see 14.1.4.15
- 
Added Vendor Specific Flags, see 14.2
- 
Reserved Attribute 01h for HPB Extension, see 14.3
- 
Defined wHostHintCacheSize Attribute, see 14.3
- 
Added Vendor Specific Attributes, see 14.3
- 
Added Annex B (informative) Reference Clock Measurement Procedure
- 
Added Annex C (informative) Reference Clock Detection in HS-LSS
- 
Added Annex D (informative) Board Design Guideline E.2.2

#### E.2.2 Changes in Clause 2 "Normative Reference"

Updated the following document references:
- 
M-PHY® specification: from version 4.1 to version 5.0
- 
Unified Protocol (UniPro®) specification: from version 1.8 to version 2.0
- 
Added UFS File Based Optimization (FBO) Extension Specification
E.2.3

#### E.2.3 Changes in Features Already Defined in UFS 3.1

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
