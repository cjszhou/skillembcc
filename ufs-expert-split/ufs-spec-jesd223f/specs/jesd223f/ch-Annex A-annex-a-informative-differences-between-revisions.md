---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "Annex A"
title: "Annex A  (Informative) Differences between Revisions"
parent_sections: []
pdf_pages: "120-124"
printed_pages: "110-114"
has_tables: false
figures: []
---

# Annex A  (Informative) Differences between Revisions

Annex A (Informative) Differences between Revisions This annex briefly describes most of the changes made to entries that appear in this standard, JESD223F, compared to its predecessor, JESD223E (August 2022). If the change to a concept involves any words added or deleted (excluding deletion of accidentally repeated words), it is included. Some punctuation changes are not included. A.1 Differences between JESD223F and JESD223E (August 2022)
- 
UFS normative reference updated to Version 4.1 (see clause 2)
- 
UniPro 2.0's publication date updated (see clause 2)
- 
JEDEC JEP106 revision and publication date updated (see clause 2)
- 
Completion Queue Entry updated with I_T_L_Q information (see 6.2.2)
- 
Crypto Capability index range reduced to 127 total entries (see 5.8.1)
- 
Interrupt language refined for MCQ mode
- 
MCQ mode register numbers made consistent
- 
Clarification of minimum Submission and Completion Queue sizes (see 5.9.5.1)
- 
EHS length restriction reference to UFS standard's allowed length (see 5.2.1)
- 
Minor editorial clarifications were added, typographic errors were corrected, and minor formatting changes were made to comply with Style Manual for Standards and Other Publications of JEDEC, JM7A, in addition to what is summarized above.
A.2 Differences between JESD223E and JESD223D (January 2022)
- 
Upgraded MIPI Unipro standard [MIPI-UNIPRO] from version 1.8 to 2.0.
- 
Upgraded MIPI M-PHY standard [MIPI-M-PHY] from version 4.0 to 5.0.
- 
Added support of HS-G5 speed
- 
Added Multiple Circular Queue(MCQ) mode and its behavior definition
- 
Added MCQ registers (including MCQ configuration registers, SQ & CQ registers, MCQ operation & Runtime registers )
- 
Added data structures(including CQ entry) for MCQ mode
- 
Added NUTRS register definition for MCQ mode
- 
Revised OODDS register definition for hint information in OOO
- 
Added wHostHintCacheSize register for hint information in OOO
- 
Added AH8ITV register definition for MCQ mode
- 
Added EXT_IID to extend IID
- 
Added ResetMode for UICCMDARG1 to indicate link startup mode
- 
Revised the allowed value for Crypto Capabilities (CC) from 255 to 127
- 
Added Data structure for Physical Region Description Table (2DW Format)
- 
Revised UTP Transfer Request Descriptor format by adding LDBC and CDS field in DW2.
- 
Revised the description for Total EHS Length to allow non-zero value for COMMAND and RESPONSE UPIU in UTP Engine actions.
A.3 Differences between JESD223D and JESD223C (March 2016)
- 
Upgraded MIPI Unipro standard [MIPI-UNIPRO] from version 1.6 to 1.8.
- 
Upgraded MIPI M-PHY standard [MIPI-M-PHY] from version 3.0 to 4.1.
- 
Added support of HS-G4 speed with Adapt.
- 
Added support of QoS.
- 
Revised UTPEC register definition for more error status.
A.4 Differences between JESD223C and JESD223B (September 2013)
- 
Added UTP Transfer Request List Completion Notification Register
- 
Added cryptographic operation support
- 
Revised DFES error handling and SBFES error handling
- 
Revised HCE register behavior
- 
Revised AH8ITV definition and AH8 error handling
- 
Revised SBFES error handling
- 
Improved task completion sequence
A.5 Differences between JESD223B and JESD223A (June 2012)
- 
All references are revised to be consistence with UFS standard reference convention [UFS].
- 
Upgraded MIPI UniPro standard [MIPI-UNIPRO] from version 1.41 to 1.6.
- 
Upgraded MIPI MPHY standard [MIPI-M-PHY] from version 2.0 to 3.0.
- 
Added Auto-Hibernate support.
- 
Added Register for Unified Memory Extension
- 
Revised definition of version registers
- 
Revised definition of Manufacturer ID and Product ID
- 
Revised definition of Host Controller Enable register
- 
Added clarification to UTP Transfer Request Interrupt Aggregation Control Register
- 
Added RTT processing Rules.
- 
System bus error handling flow is revised.
This page intentionally left blank.
Standard Improvement Form JEDEC JESD223F
The purpose of this form is to provide the Technical Committees of JEDEC with input from the industry regarding usage of the subject standard.  Individuals or companies are invited to submit comments to JEDEC.  All comments will be collected and dispersed to the appropriate committee(s). If you can provide input, please complete this form and return to: JEDEC Email: angies@jedec.org Attn: Publications Department 3103 10th Street North Suite 240S Arlington, VA  22201
1.  I recommend changes to the following: Requirement, clause number Test method number Clause number
The referenced clause number has proven to be: Unclear Too Rigid In Error Other
2.  Recommendations for correction:
3.  Other suggestions for document improvement:
Submitted by Name: Phone: Company: E-mail: Address: City/State/Zip: Date:
