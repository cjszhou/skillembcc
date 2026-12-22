---
spec: UniPro
spec_version: "v1.8"
section: "E.4.5"
title: "E.4.5 Static Connections"
parent_sections: ["Annex E Options and Tunable Parameters (informative)", "E.4 Transport Layer (L4)"]
pdf_pages: "383-383"
printed_pages: "361-361"
has_tables: false
figures: []
---

# E.4.5 Static Connections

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
