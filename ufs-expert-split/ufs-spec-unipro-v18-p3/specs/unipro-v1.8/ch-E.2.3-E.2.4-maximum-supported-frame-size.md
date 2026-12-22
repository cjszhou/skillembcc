---
spec: UniPro
spec_version: "v1.8"
section: "E.2.3-E.2.4"
title: "E.2.3 Maximum Supported Frame Size ... E.2.4 Support for Preemption"
parent_sections: ["Annex E Options and Tunable Parameters (informative)", "E.2 Data Link Layer (L2)"]
pdf_pages: "382-382"
printed_pages: "360-360"
has_tables: false
figures: []
---

# E.2.3 Maximum Supported Frame Size

A UniPro implementation can choose to support a smaller Frame size than the maximum allowed Frame size. The Frame size is indicated by DL_TC0TxMaxSDUSize and DL_TC1TxMaxSDUSize for TC0 and TC1, respectively. Note there does not seem to be any practical reason to mandate a smaller Frame size, but a specification could mandate support for at least a specific size Frame or support for the full Frame size indicated by DL_MTU. E.2.4

#### E.2.4 Support for Preemption

An implementation can choose to support preemption in the TX side. Support for preemption is indicated by DL_TxPreemptionCap. An Application can mandate a specific value of this Attribute. E.3

### E.3 Network Layer (L3)

For the Network Layer the following options and tunable parameters are defined:
- Maximum supported Packet size
E.3.1

#### E.3.1 Maximum Supported Packet Size

A UniPro implementation can choose to support a smaller Packet size than the maximum allowed Packet size. The Packet size is indicated by N_TC0TxMaxSDUSize and N_TC1TxMaxSDUSize for TC0 and TC1, respectively. Note there does not seem to be any practical reason to mandate a smaller Packet size, but a specification could mandate support for at least a specific Packet size or support for the full Packet size indicated by N_MTU. E.4

### E.4 Transport Layer (L4)

For the Transport Layer, the following options and tunable parameters are defined:
- Number of CPorts
- Number of Test Features
- CPort arbitration algorithm
- Maximum supported Segment size
- Static Connections
E.4.1

#### E.4.1 Number of CPorts

The number of CPorts present in an implementation is given by the value of T_NumCPorts. This is one of the critical parameters that any Application designed on top of UniPro should define clearly, since it defines the limits of concurrent L4 Connections possible at any given time. To allow UniPro Devices with multiple Functions, a specification should not mandate a maximum number of CPorts allowed for a given UniPro implementation, since it artificially limits the possible reuse of such a specification for building multiple Function Devices. However, a specification using UniPro should define the minimum number of CPorts expected from a UniPro implementation.
