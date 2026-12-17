---
spec: UniPro
spec_version: "v1.8"
section: "E.2"
title: "E.2 Data Link Layer (L2)"
parent_sections: ["Annex E Options and Tunable Parameters (informative)"]
pdf_pages: "381-381"
printed_pages: "359-359"
has_tables: false
figures: []
---

# E.2 Data Link Layer (L2)

For the Data Link Layer, the following options and tunable parameters are defined:
- Number of, and which, Traffic Classes are supported
- Size of TX and RX buffers
- The maximum supported Frame size
- Support for preemption
E.2.1

#### E.2.1 Supported Traffic Classes

UniPro leaves the choice to Applications to use one or two Traffic Classes. However, if an Application implements only one Traffic Class, the Traffic Class is TC0. The value of DL_TC1RxInitCreditVal defines if TC1 is implemented. If this Attribute has a value of zero, TC1 is not implemented. Note that TC1 is intended for low-latency, low-bandwidth traffic. This could be restricted and enforced by Switches to use, at maximum, a certain percentage of a UniPro Link. The percentage could be a system level configurable parameter. Therefore, to ensure compatibility with future networks, Applications needing high bandwidth for certain traffic are advised to use TC0 for such traffic.
