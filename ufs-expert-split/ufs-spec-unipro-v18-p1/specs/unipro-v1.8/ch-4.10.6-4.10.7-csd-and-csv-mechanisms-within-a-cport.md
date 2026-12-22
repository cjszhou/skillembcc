---
spec: UniPro
spec_version: "v1.8"
section: "4.10.6-4.10.7"
title: "4.10.6 CSD and CSV Mechanisms within a CPort ... 4.10.7 Test Features"
parent_sections: ["4 Architecture Overview (informative)", "4.10 Transport Layer (L4)"]
pdf_pages: "51-51"
printed_pages: "29-29"
has_tables: false
figures: []
---

# 4.10.6 CSD and CSV Mechanisms within a CPort

A CPort is required to immediately absorb any data Segments that it receives from the Network. Failure to do so could lead to filling up of the L2 receive buffers for the associated Traffic Class which could in turn lead to blocking of Segments addressed to other CPorts or even (in a Network) to other Devices. This is undesirable for performance and system reliability reasons (deadlocks). The solution is a pair of mechanisms within a CPort respectively known as Controlled Segment Dropping (CSD) and CPort Safety Valve (CSV). These ensure that incoming data that cannot be absorbed immediately by the CPort is automatically discarded. CSD and CSV avoid one source of congestion and improve overall system integrity at the cost of introducing data corruption within the misbehaving Connection. Triggering of the CSD and CSV mechanisms typically indicates a Device malfunction such as a design error or a crashed software Application. The CSV mechanism can be disabled if so desired.

#### 4.10.7 Test Features

UniPro implementations can be tested using so-called Test Features. These are located at the top of the UniPro stack and, when enabled, behave like simple Applications. A Test Feature consists of a traffic generator that produces a well-defined sequence of bytes (structured as Messages). The Test Feature also contains a matching data analyzer that checks the correctness of the incoming data stream against the expected data traffic. The built-in Test Features are mainly intended to allow a UniPro stack within a Device to be checked for design- and conformance problems in a well-defined and readily automated way. The Test Features can also be useful for checking the operation of a prototype or production system as they provide a built-in functional self-test of the UniPro stack, the PHY Layers and associated wiring.
