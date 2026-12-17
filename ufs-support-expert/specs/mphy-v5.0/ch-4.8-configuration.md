---
spec: M-PHY
spec_version: "v5.0"
section: "4.8"
title: "4.8 Configuration"
parent_sections: ["4 Architecture and Operation"]
pdf_pages: "69-69"
printed_pages: "49-49"
has_tables: false
figures: []
---

# 4.8 Configuration

M-PHY provides significant flexibility advantages over other serial PHYs offering multiple optional MODEs and configurable Attributes. To support this level of flexibility, interoperability is managed in two ways, default parameter settings provide a minimum level of interoperation between MODULEs of the same type, while a robust configuration mechanism supports optimization of the PHY through the protocol for specific use-cases. Central to the configuration process is self-discovery where each MODULE contains a set of Attributes containing its capabilities. This information can be interrogated by the protocol using a CONFIG interface in the PIF. When coupled with the minimum dual-simplex LINK, this arrangement allows, through implementation in the protocol, a complete capability discovery and negotiation process avoiding the requirement of detailed knowledge of the LINK components at a system level.
