---
spec: UniPro
spec_version: "v1.8"
section: "4.11.1-4.11.2"
title: "4.11.1 Control Attributes ... 4.11.2 Control Interfaces"
parent_sections: ["4 Architecture Overview (informative)", "4.11 DME"]
pdf_pages: "51-52"
printed_pages: "29-30"
has_tables: false
figures: []
---

# 4.11.1 Control Attributes

The layers of the UniPro stack (L1.5, L2, L3 and L4) contain registers or “Attributes” that can be read (“get”), and in many cases written (“set”) via the DME. Some Attributes are static and are defined at design time and describe the capabilities of the UniPro interface, e.g. number of CPorts. Others are dynamic and reflect the current (read-only) UniPro stack status, e.g. available space in L4 buffers. Others can be set to control parts of the protocol stack, e.g. to configure the number of active Data Lanes. Persistent Attributes may be stored and provisioned in a form of Non Volatile Memory, eFuse, etc. Those values can be overwritten via the DME, if desired, using the SET operation with AttrSetType = STATIC. After a value is overwritten it becomes the new persistence value the specific Attribute.
For the Transport Layer, for example, configuration is currently done via a control SAP named T_LM_SAP (“Layer Management”). Attributes have both a symbolic name, such as T_PeerDeviceID, a 16-bit identifier, e.g. 0x4021, and in some cases an extra index or “selector”. The symbolic name is referenced in the text when the Attribute impacts particular protocol behavior. Thus, in the example of T_PeerDeviceID, this Attribute determines the peer Device connected to a given CPort, and is copied into L3 Packet headers. The “selector” index is used to distinguish multiple CPorts as each CPort has its own state Attributes. Attributes have both a symbolic name, such as PA_ActiveTxDataLanes, and a 16 bit identifier, e.g. 0x1560. In some cases, an additional index or “selector” is required to distinguish multiple CPorts or Test Features because each has its own set of Attributes.

#### 4.11.2 Control Interfaces

Layers 1.5, 2, 3, and 4 are controlled from the DME by “Layer Management” SAPs. Thus, for example, the Transport Layer is configured via an SAP named T_LM_SAP (see Figure 3).
