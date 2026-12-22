---
spec: UniPro
spec_version: "v1.8"
section: "4.1-4.3"
title: "4.1 UniPro Layering ... 4.3 Service Access Points (SAP)"
parent_sections: ["4 Architecture Overview (informative)"]
pdf_pages: "35-36"
printed_pages: "13-14"
has_tables: false
figures: ["2"]
---

# 4.1 UniPro Layering

One way to visualize a protocol stack is to see it as a processing pipeline. In order to transmit data, each layer in the stack converts PDUs from the layer above it into PDUs it can process before passing the PDUs to the layer below it. For example, in UniPro, the Transport Layer (L4) converts Application Level PDUs (Messages) into less abstract PDUs before passing them down to the next layer (L3). Each layer in the stack converts the PDUs from the previous layer into less abstract PDUs until finally, at the bottom layer of the stack (L1), the PDUs are converted into the electrical signals and low-level timing used by the Interconnect. Similarly, when data is received from the interconnect at the bottom of the stack (L1), the electrical signals and low-level timing are converted into more abstract PDUs before being passed up to the next layer in the stack (L1.5). Each layer converts the PDUs into more abstract PDUs before passing them up to the next layer. Finally, the Transport Layer (L4) converts the PDUs back into Messages. The UniPro Specification deliberately does not define which parts of the protocol should be implemented in hardware or in software, or which processing should take place concurrently as opposed to sequentially. For maximum performance, all UniPro layers have been designed to run efficiently as a fully pipelined hardware implementation. Implementers may however choose to implement some parts of the stack in software, thereby potentially serializing and slowing down parts of the processing. It is the implementer’s responsibility to assess whether the implementation’s architecture meets the temporal requirements, e.g. bandwidth and timers, found in the UniPro and PHY Specifications. In this document, splitting the protocol stack into multiple layers provides a convenient and familiar structure to the protocol description without imposing one particular implementation. The interfaces between the protocol layers are defined at an abstract level known as Service Access Points (SAPs, ITU-T Recommendation X.210, Information technology – Open systems interconnection – Basic Reference Model: Conventions for the definition of OSI services [ITUT02]). These internal interfaces are only intended to structure the Specification and are not intended to define interfaces that allow independently developed implementation modules to work together. A manufacturer may choose to merge two or more layers into a single layer, or subdivide layers, as long as the integral behavior of the defined protocol stack is unchanged.

### 4.2 Comparison of UniPro to the OSI/RM

Figure 2 compares UniPro to the OSI/RM. Each layer in UniPro provides roughly the same functionality as the corresponding layer in the OSI/RM. Note that the OSI PHY (Physical) layer has been split into two sub-layers. The upper sub-layer, the PHY Adapter Layer (L1.5), exposes a PHY-independent interface to L2 and is part of the UniPro Specification. The lower PHY sub-layer (L1) is outside the scope of this document. UniPro supports the Specification for M-PHY® [MIPI02]. The PHY Specification is essentially included in this document by reference.
In addition, layers above the Transport Layer (L4) are outside the scope of this document. These Application- specific protocols may support Devices such as camera or display modules, high-speed modems, co- processors, etc., and may be implemented entirely in hardware or as software running on a general-purpose processor or any other combination of hardware and software. The Device Management Entity (DME) is not typically shown in OSI protocol stacks, but serves as a control plane to initialize and control the layers involved in the actual data transport. The DME is not involved in data communication. All references to protocol layers, by name or number, in this document are references to the UniPro stack
Specification

![Figure 2 — Comparison of UniPro and OSI/RM Layers](images/fig-2.png)

**Figure 2 — Comparison of UniPro and OSI/RM Layers**


### 4.3 Service Access Points (SAP)

Upper layers use the services of lower layers by communicating through a conceptual interface known as a Service Access Point (SAP). As shown in Figure 3, a SAP is named after the layer whose services it exposes. Thus, Applications access UniPro’s services via the T_SAP where the T is shorthand for “Transport Layer”.
