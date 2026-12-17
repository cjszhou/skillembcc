---
spec: UniPro
spec_version: "v1.8"
section: "9.4-9.5"
title: "9.4 Initializing UniPro Attributes after Reset ... 9.5 Hibernate"
parent_sections: ["9 Device Management Entity (DME)"]
pdf_pages: "288-289"
printed_pages: "266-267"
has_tables: false
figures: ["99"]
---

# 9.4 Initializing UniPro Attributes after Reset

All UniPro Attributes shall reset to a default value specified in the MIB Attribute tables of each layer section (L1.5 to L4 and the DME). Some UniPro Attributes can load a persistent value instead. Persistent values may be stored and provisioned in a form of NVM/eFuse storage. Attributes that can load a persistent value are described in each Attribute section of the relevant layer section. An Application may update or override the default or persistent value on-demand. The default retention policy (required for Hibernate) for each Attribute in a UniPro layer is determined by implementation. However, UniPro shall mandate a subset of Attributes to be retained. The retention polices for these Attributes are described in each Attribute section of the relevant layer section.

### 9.5 Hibernate

Hibernate is a UniPro state in which the PHY is in the HIBERNATE_STATE, and the UniPro stack keeps only a minimal set of features active. The UniPro stack retains a minimal state as defined by each stack layer. During hibernation, the UniPro stack is not available to carry Application-level data transfer/communication, and the primitives of the Application-level interface, T_CO_SAP, have undefined behavior. During hibernation, the DME continues to be available for the DME User. Figure 99 describes Link hibernation where one Device, typically a Host Device, initiates Link hibernation with a peer Device.

![Figure 99 — Hibernating a Peer-to-Peer Link](images/fig-99.png)

**Figure 99 — Hibernating a Peer-to-Peer Link**

The following sections describe the hibernate entry and exit flow.
