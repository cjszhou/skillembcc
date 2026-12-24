---
spec: JESD223F
spec_version: "UFSHCI 4.1"
section: "7.4.1"
title: "7.4.1 Adapt"
parent_sections: ["7 Theory of Operation", "7.4 UIC Power Mode Change"]
pdf_pages: "107-108"
printed_pages: "97-98"
has_tables: false
figures: []
---

# 7.4.1 Adapt

The use of Adapt isn’t mandatory but the specification provides some guidelines on its use. The HCI should perform an Initial Adapt in the following cases if the link is running at HS-G4 or higher:
- 
If DME_RESET is initiated.
- 
If an unused line is activated for HS-G4 or higher.
- 
If UECDME.EC is triggered with bit 3 set to ‘1’.
- 
If a change between Rate A and Rate B in HS-G4 or higher is performed. The HCI should perform a Refresh Adapt in the following cases:
- 
If UECDME.EC is triggered with bit 1 set to ‘1’.
- 
If UECDME.EC is triggered with bit 2 set to ‘1’. The Adapt is always performed in conjunction with Power Mode Change. During the Power Mode Change (and hence for the whole duration of the Adapt sequence) there will be no data traffic on the link.
