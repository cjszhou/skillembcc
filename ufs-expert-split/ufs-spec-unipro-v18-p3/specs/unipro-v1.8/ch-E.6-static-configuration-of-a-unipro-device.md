---
spec: UniPro
spec_version: "v1.8"
section: "E.6"
title: "E.6 Static Configuration of a UniPro Device"
parent_sections: ["Annex E Options and Tunable Parameters (informative)"]
pdf_pages: "383-385"
printed_pages: "361-363"
has_tables: false
figures: []
---

# E.6 Static Configuration of a UniPro Device

A UniPro Device can be statically configured, utilizing the non-volatile reset values, e.g., to configure a static L4 Connection. This means that after reset the value of these Attributes is automatically set, without requiring any action from an Application on top of the UniPro stack, to their corresponding reset value, which can be different from their corresponding default value defined for the Attribute. For a gettable or settable Attribute that is implemented with a non-volatile reset value, an Application on top of a UniPro stack can set and change the reset value as desired by the Application. Note that UniPro provides a standard method to write a non-volatile reset value through the DME_SET.req and DME_PEER_SET.req primitives.
This page intentionally left blank.
Annex F Recommended Pre-condition Messages for Hibernate Entry and Exit (informative) This annex provides an informative description of the pre-condition Messages that are exchanged at the Application level during Hibernate Entry Phase 1 flow. The pre-condition Messages ensure that no additional Messages are transmitted and received by the UniPro stack and all potential Links are identified to hibernate between the two UniPro Devices. There are two types of pre-condition Messages initiated by an Application, inactivity Messages and Link information Messages. Inactivity pre-condition Messages allow Applications to exchange inactivity states of the local and peer Applications. The protocol for detecting inactivity or idleness should be defined by the Application. This Message might be detected by using an inactivity timer to detect idleness of the Application. When the inactivity timer expires, an Application Attribute is set to TRUE indicating that the Application is in an idle state. The inactivity pre-condition Message can read this Attribute and use it to detect inactivity in the Application. The initial value of an inactivity timer might be restored once an Application exits hibernate. An inactivity pre-condition Message is intended to allow easier entry into hibernate. Once inactivity of a Link is detected, the Application strengthens its confidence that no additional Segments, Packets or Frames are outstanding in the UniPro stack. Link information-related pre-condition Messages might be used to communicate which Links need to be hibernated for hibernate Links between two Devices. For example, Device B in Section 9.5 sent a pre- condition Message commanding Device A to initiate hibernate between Device A and Device B. The protocol for sharing Link information should be defined by the Application.
