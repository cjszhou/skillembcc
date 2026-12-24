---
spec: JESD220G
spec_version: "UFS 4.1"
section: "E.4.3"
title: "E.4.3 Changes in Features Already Defined in UFS 2.1"
parent_sections: ["Annex E (Informative) Differences Between Revisions", "E.4 Changes between JESD220D and its Predecessor JESD220C (March 2016)"]
pdf_pages: "533-534"
printed_pages: "513-514"
has_tables: false
figures: []
---

# E.4.3 Changes in Features Already Defined in UFS 2.1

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
E.5

### E.5 Changes between JESD220C and its Predecessor JESD220B (September 2013)

E.5.1

#### E.4.1 New Features or New Definitions

The following items were added
- 
Multi-initiator, see 10.6.2 “Basic Header Format”
- 
Command priority, see 10.7.1 “COMMAND UPIU”
- 
Field Firmware Update, see 11.3.28 “WRITE BUFFER Command”
- 
Vital product data parameters see 11.5
- 
Secure write protection, see o 12.4 “RPMB” o 12.4.6.7 “Authenticated Secure Write Protect Configuration Block Write” o 12.4.6.8 “Authenticated Secure Write Protect Configuration Block Read”
- 
Device Life Span Mode, see 13.4.13
- 
Production State Awareness,  see 13.6
- 
Product Revision Level String Descriptor, see 14.1.4.13
- 
Device Health Descriptor, see 14.1.4.14 E.5.2

#### E.4.2 Changes in Clause 2 “Normative Reference”

Added the following specifications:
- 
1.2 V +/- 0.1V (Normal Range) and 0.8 - 1.3 V (Wide Range) Power Supply Voltage and Interface Standard for Nonterminated Digital Integrated Circuits
- 
JEDEC Recommended ESD Target Levels for HBM/MM Qualification, JEP155A.01, March
- 
JEDEC Recommended ESD-CDM Target Levels, JEP157, October 2009
- 
Eastlake, D. and T. Hansen, "US Secure Hash Algorithms (SHA and HMAC-SHA)", RFC E.5.3

#### E.5.3 Changes in Features Already Defined in UFS 2.0

Changes for features already defined in the previous version of the standard are summarized in the following:
- 
3.2 “Terms and Definitions”, added: “application client”, “device server”; changed the definition for: “initiator device”, “target device”, “transaction”.
- 
3.3 “Keywords”, added “obsolete”.
- 
6.1 “UFS Signals” Table 6.1,  added reference to ESD specifications.
- 
6.3 “Power Supplies”, added figure for tPRUH, tPRUL and tPRUV.
- 
6.4 “Reference Clock”, clarified reference clock details and bRefClkFreq attribute setting.
- 
7.4.1.4 “UFS-Sleep Power Mode”, fixed sense key and additional sense code values for commands other than START STOP UNIT or REQUEST SENSE.
