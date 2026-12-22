---
spec: UniPro
spec_version: "v1.8"
section: "4.5-4.6"
title: "4.5 Protocol Data Units (PDU) ... 4.6 Physical Layer (L1)"
parent_sections: ["4 Architecture Overview (informative)"]
pdf_pages: "38-39"
printed_pages: "16-17"
has_tables: false
figures: []
---

# 4.5 Protocol Data Units (PDU)

A list of Service Primitives and a full explanation of their usage would not be enough to define protocol behavior because it only defines what services are provided by a layer. SAPs do not define how this functionality is achieved using lower-level “over-the-medium” behavior. The data units that travel over the media are called Protocol Data Units (PDUs) and are described at multiple levels of abstraction (x_PDU, where “x” designates one of UniPro’s layers). The Transport Layer, for example, by definition provides the functionality exposed by the T_SAP interface. At a conceptual level, the L4 logic at both ends implements a protocol that provides the services defined by the corresponding T_SAP interface pair. This L4 protocol obviously needs some kind of data exchange. At the L4 level these units of data exchange are known as L4 Protocol Data Units (or T_PDUs). So, part of the L4 specification maps T_SAP primitives to the exchange of T_PDU units between peer Devices. Note that although the structure and behavior of T_PDUs (“Segments”) are a normative element of the specification of L4 behavior, L4 PDUs are abstract in the sense that they cannot be sent directly over the media or cannot be observed directly by monitoring the media. This is because transmission over the media involves using the services of lower protocol layers. Lower protocol layers may add additional header or trailer information or transform the data in other ways, e.g. symbol encoding in lower layers. Thus, the UniPro Specification defines how L4 PDUs (“Segments”) are mapped using the L3 SAP to L3 PDUs (“Packets”), how Packets are mapped via the L2 SAP to L2 PDUs (“Frames”), and how Frames are mapped via the L1.5 SAP to L1.5 PDUs (“Symbols”). For M-PHY, the specification provides one more mapping within L1.5 from UniPro's 17-bit PHY-independent Symbols to the symbols passed to and from the PHY. Note that the M-PHY technology provides some form of line encoding and thus internally performs a final mapping. On the one hand, the UniPro Specification thus makes extensive use of this OSI-based style for defining layered protocol specifications, which stresses rigorously decoupling of the behavior of individual layers. A special characteristic of the UniPro protocol stack is that the transformations between PDUs of the various protocol layers are relatively simple: L4, L3 and L2 merely add a few bytes of header and in one case trailer
data. This is because all layers were designed together, and were thus optimized to minimize total stack complexity. Nevertheless, the specification is still strictly described as independent layers coupled by SAPs in order to simplify its readability and its maintenance.

### 4.6 Physical Layer (L1)

Although Physical Layer (PHY) options for off-chip usage are defined within a separate MIPI Specification, [MIPI02], this is mainly for architectural reasons. The PHY is a technically critical element for the operation of UniPro and many basic properties of an off-chip UniPro implementation, such as bandwidth and power, are largely determined by the PHY.
