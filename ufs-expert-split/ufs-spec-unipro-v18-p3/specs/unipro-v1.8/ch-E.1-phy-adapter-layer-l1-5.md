---
spec: UniPro
spec_version: "v1.8"
section: "E.1"
title: "E.1 PHY Adapter Layer (L1.5)"
parent_sections: ["Annex E Options and Tunable Parameters (informative)"]
pdf_pages: "381-381"
printed_pages: "359-359"
has_tables: false
figures: []
---

# E.1 PHY Adapter Layer (L1.5)

For the PHY Adapter Layer, the following options and tunable parameters are defined:
- The PHY Type, defined by PA_PHY_Type
- Number of supported Lanes for TX and RX, defined by PA_AvailTxDataLanes and
PA_AvailRxDataLanes, respectively
- Access to Attributes of the peer Device
- PHY Layer test mode
E.1.1

#### E.1.1 Access to Attributes of a Peer Device

With the PACP protocol, the DME can access, via the local PHY Adapter Layer, Attributes of the peer Device. Even if the capability to request access of peer Device Attributes is optional for a single Device, at least one Device on each UniPro Link, usually the Host, needs this capability. Thus, a Device is always capable of receiving a request from a peer Device to access local Attributes, process the request and return a result. E.1.2

#### E.1.2 PHY Test Mode

With the PACP protocol, the PA Layer can instruct the peer Device to be in a given test mode. The capability to send this request to the peer Device is optional, however the capability of receiving such a request from the peer Device is mandatory. E.2

### E.2 Data Link Layer (L2)

For the Data Link Layer, the following options and tunable parameters are defined:
- Number of, and which, Traffic Classes are supported
- Size of TX and RX buffers
- The maximum supported Frame size
- Support for preemption
E.2.1

#### E.2.1 Supported Traffic Classes

UniPro leaves the choice to Applications to use one or two Traffic Classes. However, if an Application implements only one Traffic Class, the Traffic Class is TC0. The value of DL_TC1RxInitCreditVal defines if TC1 is implemented. If this Attribute has a value of zero, TC1 is not implemented. Note that TC1 is intended for low-latency, low-bandwidth traffic. This could be restricted and enforced by Switches to use, at maximum, a certain percentage of a UniPro Link. The percentage could be a system level configurable parameter. Therefore, to ensure compatibility with future networks, Applications needing high bandwidth for certain traffic are advised to use TC0 for such traffic.
