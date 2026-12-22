---
spec: JESD220G
spec_version: "UFS 4.1"
section: "E.1.3"
title: "E.1.3  Changes in Features Already Defined in UFS 4.0"
parent_sections: ["Annex E (Informative) Differences Between Revisions", "E.1 Changes Between JESD220G and its Predecessor JESD220F (August 2022)"]
pdf_pages: "529-530"
printed_pages: "509-510"
has_tables: false
figures: []
---

# E.1.3  Changes in Features Already Defined in UFS 4.0

- 
VCCQ Absolute DC Max alignment to NAND interface standard (see 6.7)
- 
Defined the number of simultaneous operations allowed in RPMB (see 13.4.13)
- 
Added precision in Capacity Adjustment Factors (see 13.2.3 and 14.1.4.4)
- 
Authenticated Secure Write Protect Configuration Block Write LUN mismatch error in Advanced RPMB mode (see 12.4.7.4.5)
- 
13.4.18.5 sub-clause title changed from  Preserve User Space Option to User Space Modes Minor editorial clarifications were added, typographic errors were corrected, and minor formatting changes were made to comply with , JM7A, in Style Manual for Standards and Other Publications of JEDEC addition to what is summarized above.
E.2

### E.2 Changes between JESD220F and its Predecessor JESD220E (January 2020)

E.2.1

#### E.2.1 NEW Features or New Definitions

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
