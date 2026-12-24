---
spec: UniPro
spec_version: "v1.8"
section: "3-4"
title: "3 References ... 4 Architecture Overview (informative)"
parent_sections: []
pdf_pages: "33-35"
printed_pages: "11-13"
has_tables: false
figures: []
---

# 3 References

[ITUT01] ITU-T Recommendation X.200, Information technology – Open Systems Interconnection – Basic Reference Model: The basic model, <http://www.itu.int/rec/T-REC-X/en>, International Telecommunication Union, July 1994. [ITUT02] ITU-T Recommendation X.210, Information technology – Open systems interconnection – Basic Reference Model: Conventions for the definition of OSI services, <http://www.itu.int/rec/T-REC-X/en>, International Telecommunication Union, November 1993. [ITUT03] ITU-T Recommendation X.25 (1996), Interface between Data Terminal Equipment (DTE) and Data Circuit-terminating Equipment (DCE) for terminals operating in the packet mode and connected to public data networks by dedicated circuit, <http://www.itu.int/rec/T-REC-X/en>, International Telecommunication Union, October 1996. [MIPI01] adopted 12 October 2011. [MIPI02] [TAN01] Tanenbaum, Andrew, Computer Networks, 4th Ed., <http://authors.phptr.com/tanenbaumcn4/>, Prentice Hall, 9 August 2002.
This page intentionally left blank.

## 4 Architecture Overview (informative)

UniPro is structured as a stack of protocol layers (see Figure 1) that roughly follow the OSI Reference Model (OSI/RM) for networking as published in ITU-T Recommendation X.200, Information technology – Open Systems Interconnection – Basic Reference Model: The basic model [ITUT01]. This means that any given protocol layer in the stack provides services that do not depend on higher layer protocols but do depend on the layers below it. Each layer can be described conceptually as communicating with a peer layer at the other end of the Link (for lower protocol layers) or Network (for higher protocol layers). Communication between higher peer layers tends to be at a high level of abstraction, e.g. exchange of Application-specific units called Messages, while communication between lower peer layers tends to be at a low level of abstraction, e.g., in terms of byte or even bit streams. A specification of a layer thus also defines how a layer’s abstract protocol behavior maps to the communication services provided by the layer directly below it (Computer Networks, [TAN01]).
