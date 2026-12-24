---
spec: UniPro
spec_version: "v1.8"
section: "E.4"
title: "E.4 Transport Layer (L4)"
parent_sections: ["Annex E Options and Tunable Parameters (informative)"]
pdf_pages: "382-382"
printed_pages: "360-360"
has_tables: false
figures: []
---

# E.4 Transport Layer (L4)

For the Transport Layer, the following options and tunable parameters are defined:
- Number of CPorts
- Number of Test Features
- CPort arbitration algorithm
- Maximum supported Segment size
- Static Connections
E.4.1

#### E.4.1 Number of CPorts

The number of CPorts present in an implementation is given by the value of T_NumCPorts. This is one of the critical parameters that any Application designed on top of UniPro should define clearly, since it defines the limits of concurrent L4 Connections possible at any given time. To allow UniPro Devices with multiple Functions, a specification should not mandate a maximum number of CPorts allowed for a given UniPro implementation, since it artificially limits the possible reuse of such a specification for building multiple Function Devices. However, a specification using UniPro should define the minimum number of CPorts expected from a UniPro implementation.
