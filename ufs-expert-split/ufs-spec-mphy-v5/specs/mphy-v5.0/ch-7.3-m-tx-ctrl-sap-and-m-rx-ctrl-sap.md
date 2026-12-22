---
spec: M-PHY
spec_version: "v5.0"
section: "7.3"
title: "7.3 M-TX-CTRL SAP and M-RX-CTRL SAP"
parent_sections: ["7 The Protocol Interface"]
pdf_pages: "156-158"
printed_pages: "136-138"
has_tables: true
figures: []
---

# 7.3 M-TX-CTRL SAP and M-RX-CTRL SAP

M-TX-CTRL SAP and M-RX-CTRL SAP contain service primitives for configuring M-TX and M-RX, respectively, and obtaining capability and status information from these MODULEs. Table 36 and Table 37 give an overview of the service primitives provided by M-TX-CTRL SAP and M-RX-CTRL SAP, respectively, and display the respective section numbers. There are parameters associated with these primitives. Section 7.4 defines the name, type and valid range of these parameters.


**Table 36 — M-TX-CTRL SAP Service Primitives**
| Name | Request | Indication | Response | Confirm |
|---|---|---|---|---|
| M-CTRL-CFGGET | M-CTRL-CFGGET.request | n/a | n/a | M-CTRL-CFGGET.confirm |
| M-CTRL-CFGSET | M-CTRL-CFGSET.request | n/a | n/a | M-CTRL-CFGSET.confirm |
| M-CTRL-CFGREADY | M-CTRL-CFGREADY.request | n/a | n/a | M-CTRL-CFGREADY.confirm |
| M-CTRL-RESET | M-CTRL-RESET.request | n/a | n/a | M-CTRL-RESET.confirm |
| M-CTRL-LINERESET | M-CTRL-LINERESET.request | n/a | n/a | M-CTRL-LINERESET.confirm |



**Table 37 — M-RX-CTRL SAP Service Primitives**
| Name | Request | Indication | Response | Confirm |
|---|---|---|---|---|
| M-CTRL-CFGGET | M-CTRL-CFGGET.request | n/a | n/a | M-CTRL-CFGGET.confirm |
| M-CTRL-CFGSET | M-CTRL-CFGSET.request | n/a | n/a | M-CTRL-CFGSET.confirm |
| M-CTRL-CFGREADY | M-CTRL-CFGREADY.request | n/a | n/a | M-CTRL-CFGREADY.confirm |
| M-CTRL-RESET | M-CTRL-RESET.request | n/a | n/a | M-CTRL-RESET.confirm |
| M-CTRL-LINERESET | n/a | M-CTRL-LINERESET.indication | n/a | n/a |

The parameters associated with these primitives are defined in Table 38 with the name, type and valid range. 137


**Table 38 — Parameters of M-TX-CTRL SAP and M-RX-CTRL SAP Service Primitives**
| Name | Type | Valid Range | Description |
|---|---|---|---|
| MIBattribute |  | Attribute name Any AttributeID as defined in M- TX and M-RX Attributes | The name of the MIB attribute |
| MIBvalue | Depends on attribute | Depends on the attribute as defined in M-TX and M-RX Attributes | The value of the MIB attribute |
| TActivateControl | Enum | ProtocolControlled = 0, PhyControlled = 1 | Indicates which Layer controls TACTIVATE time and driving DIF-N. TActivateControl is an optional parameter. The default value is ProtocolControlled. |

The following sections define the meaning of M-TX-CTRL SAP and M-RX-CTRL SAP service primitives and their associated parameters.
