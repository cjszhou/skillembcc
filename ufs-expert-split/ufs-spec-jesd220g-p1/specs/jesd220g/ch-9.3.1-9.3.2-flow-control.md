---
spec: JESD220G
spec_version: "UFS 4.1"
section: "9.3.1-9.3.2"
title: "9.3.1 Flow Control ... 9.3.2 Object Sizes"
parent_sections: ["9 UFS UIC Layer: MIPI Unipro", "9.3 UniPro/UFS Transport Protocol Interface (Data Plane)"]
pdf_pages: "82-83"
printed_pages: "62-63"
has_tables: false
figures: []
---

# 9.3.1 Flow Control

UFS will not make use of the End-to-End Flow Control feature of UniPro for data communication as the UFS Transport Layer already avoids any overflow by a strict client-server communication model, tagged command queues and Device side throttling of Data transfers. Therefore UFS will not use the T_CO_FLOWCONTROL service primitive of UniPro and hence does not require its implementation.

#### 9.3.2 Object Sizes

A UniPro Message can be of any size and its content is not interpreted in any way by UniPro. Messages can be delivered from/to UniPro as multiple Message Fragments. A Message Fragment is a portion of a Message that can be passed to, or received by, a CPort. Received Fragments are not generally identical to transmitted Fragments. Message Fragments may or may not carry an End-of-Message (EoM) flag. A Message Fragment shall have maximum of T_MTU bytes to avoid further splitting in lower layers.
