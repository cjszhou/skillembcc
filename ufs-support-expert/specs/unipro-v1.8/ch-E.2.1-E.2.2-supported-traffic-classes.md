---
spec: UniPro
spec_version: "v1.8"
section: "E.2.1-E.2.2"
title: "E.2.1 Supported Traffic Classes ... E.2.2 TX and RX Buffer Sizes"
parent_sections: ["Annex E Options and Tunable Parameters (informative)", "E.2 Data Link Layer (L2)"]
pdf_pages: "381-382"
printed_pages: "359-360"
has_tables: false
figures: []
---

# E.2.1 Supported Traffic Classes

UniPro leaves the choice to Applications to use one or two Traffic Classes. However, if an Application implements only one Traffic Class, the Traffic Class is TC0. The value of DL_TC1RxInitCreditVal defines if TC1 is implemented. If this Attribute has a value of zero, TC1 is not implemented. Note that TC1 is intended for low-latency, low-bandwidth traffic. This could be restricted and enforced by Switches to use, at maximum, a certain percentage of a UniPro Link. The percentage could be a system level configurable parameter. Therefore, to ensure compatibility with future networks, Applications needing high bandwidth for certain traffic are advised to use TC0 for such traffic.
E.2.2

#### E.2.2 TX and RX Buffer Sizes

The size of the RX buffer is defined by DL_TC0RxInitCreditVal and DL_TC1RxInitCreditVal for TC0 and TC1, respectively. A specification using UniPro could be more restrictive in what values are expected from a UniPro implementation it uses. Note that reducing the RX buffer size might reduce cost, but there might be a non-negligible impact on performance at high bandwidth, especially if the average Frame size is small. The size of the TX buffer is defined by DL_TC0TxBufferSize and DL_TC1TxBufferSize for TC0 and TC1, respectively. Those values do not impact the protocol behavior of UniPro, but might have an impact on the performance, depending on hardware and software partitioning, Application behavior, etc. E.2.3

#### E.2.3 Maximum Supported Frame Size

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
