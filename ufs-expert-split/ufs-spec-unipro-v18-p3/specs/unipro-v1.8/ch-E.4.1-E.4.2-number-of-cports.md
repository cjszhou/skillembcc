---
spec: UniPro
spec_version: "v1.8"
section: "E.4.1-E.4.2"
title: "E.4.1 Number of CPorts ... E.4.2 Number of Test Features"
parent_sections: ["Annex E Options and Tunable Parameters (informative)", "E.4 Transport Layer (L4)"]
pdf_pages: "382-383"
printed_pages: "360-361"
has_tables: false
figures: []
---

# E.4.1 Number of CPorts

The number of CPorts present in an implementation is given by the value of T_NumCPorts. This is one of the critical parameters that any Application designed on top of UniPro should define clearly, since it defines the limits of concurrent L4 Connections possible at any given time. To allow UniPro Devices with multiple Functions, a specification should not mandate a maximum number of CPorts allowed for a given UniPro implementation, since it artificially limits the possible reuse of such a specification for building multiple Function Devices. However, a specification using UniPro should define the minimum number of CPorts expected from a UniPro implementation.
E.4.2

#### E.4.2 Number of Test Features

The number of Test Features present in an implementation is given by the value of T_NumTestFeatures. This value is not critical for the protocol behavior of an Application on top of a UniPro stack, but is a very important parameter impacting the level of testability of a UniPro implementation. Conformance tests defined for UniPro rely heavily on the availability of Test Features. E.4.3

#### E.4.3 CPort Arbitration Algorithm

Round Robin arbitration is mandated by the UniPro Specification, but there is the option to add any other arbitration algorithm of the CPorts. An Application on top of a UniPro stack could mandate the addition of another scheme, without violating the UniPro Specification, as long as Round Robin arbitration is also provided. E.4.4

#### E.4.4 Maximum Supported Segment Size

A UniPro implementation can choose to support a smaller Segment size than the maximum allowed Segment size. The Segment size is indicated by T_TC0TxMaxSDUSize and T_TC1TxMaxSDUSize for TC0 and TC1, respectively. Note that as for the maximum Packet and Frame size, there does not seem to be any practical reason to mandate a smaller Segment size, but a specification could mandate support for at least a specific Segment size or support the full Segment size indicated by T_MTU. E.4.5

#### E.4.5 Static Connections

The static configuration of a UniPro Device (see Annex E.6) can be used to define static L4 Connections. E.5

### E.5 Device Management Entity

The Device Management Entity has optional Service Primitives to power on and power off the UniPro stack and access Attributes of a peer Device. E.5.1

#### E.5.1 Powering On or Off the UniPro Stack

DME_POWERON and DME_POWEROFF Service Primitives are optional. DME_POWERON.req and DME_POWERON.cnf_L are used to power on the UniPro stack, while DME_POWEROFF.req and DME_POWEROFF.cnf_L are used to power off the UniPro stack. E.5.2

#### E.5.2 Access to Attributes of a Peer Device

DME_PEER_GET and DME_PEER_SET Service Primitives are optional. Note that the same condition as stated in Annex E.1.1 applies here as well. E.5.3

#### E.5.3 Testing Mode

DME_TEST_MODE.req and DME_TEST_MODE.ind are specifically used in testing mode and are not intended for normal Application use. E.6

### E.6 Static Configuration of a UniPro Device

A UniPro Device can be statically configured, utilizing the non-volatile reset values, e.g., to configure a static L4 Connection. This means that after reset the value of these Attributes is automatically set, without requiring any action from an Application on top of the UniPro stack, to their corresponding reset value, which can be different from their corresponding default value defined for the Attribute. For a gettable or settable Attribute that is implemented with a non-volatile reset value, an Application on top of a UniPro stack can set and change the reset value as desired by the Application. Note that UniPro provides a standard method to write a non-volatile reset value through the DME_SET.req and DME_PEER_SET.req primitives.
