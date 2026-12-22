---
spec: M-PHY
spec_version: "v5.0"
section: "Annex D"
title: "Annex D Setting of Attributes Values (informative)"
parent_sections: []
pdf_pages: "225-226"
printed_pages: "205-206"
has_tables: true
figures: []
---

# Annex D Setting of Attributes Values (informative)

The purpose of this informative annex is to provide guidelines for setting attribute values of a MODULE at one end of a LANE to their corresponding attribute values of a MODULE at the other end of the LANE in M-PHY applications. Value assignment to the attributes need to be performed in a careful manner in order to have successful operation of a LANE and thus a LINK. Though every effort has been made to keep attribute names identical for M-TX and M-RX thus providing guidance to which attribute pairs need to be matched, for some attributes it might be difficult to deduce values to be set or control. To ensure successful operational behavior of a LANE after reconfiguration, the protocol above M-PHY needs to analyze the capabilities of M-PHY MODULEs (through capability attributes) before setting required values to configurable attributes. This annex is divided into two main sections, a set of attributes that needs to be matched between M-RXs and M-TXs of a LANE, and a set of attributes that should to be changed when M-PHY speed needs to be changed with implications for changing certain attributes.
D.1

### D.1 Attribute Pair Matching for MODULEs of a LANE

Table 56 provides a list of attribute pairs that need to be set to the same value for successful LANE operation. If an attribute value of a pair is changed to a new value, then the value of matching attribute in the pair also needs to be changed to the same value. The TX_HIBERN8_Control and RX_Enter_HIBERN8 attributes need to be matched only when the attribute value is set to one of the corresponding values specified after the “==” sign, otherwise the attribute values do not need to be matched.


**Table 56 — Attribute Pairs of a LANE to be Matched**
| M-TX Configuration Attribute | M-RX Configuration Attribute |
|---|---|
| TX_MODE | RX_MODE |
| TX_HSRATE_Series | RX_HSRATE_Series |
| TX_HSGEAR | RX_HSGEAR |
| TX_PWMGEAR | RX_PWMGEAR |
| TX_BYPASS_8B10B_Enable | RX_BYPASS_8B10B_Enable |
| TX_HS_Unterminated_LINE_Drive_Enable | RX_HS_Unterminated_Enable |
| TX_LS_Terminated_LINE_Drive_Enable | RX_LS_Terminated_Enable |
| TX_HIBERN8_Control == ENTER | RX_Enter_HIBERN8 == YES |

Table 57 lists the M-TX configuration attribute values and their recommended logical relationship with the corresponding M-RX capability attribute values.


**Table 57 — Relationship between M-TX Configuration and M-RX Capability Attributes**
| M-TX Configuration Attribute | Logical Relationship | M-RX Capability Attribute |
|---|---|---|
| TX_HS_SYNC_LENGTH | ≥ | RX_HS_Gn_SYNC_LENGTH_Capability1 |
| TX_HS_PREPARE_LENGTH | ≥ | RX_HS_Gn_PREPARE_LENGTH_Capability1 |
| TX_LS_PREPARE_LENGTH | ≥ | RX_LS_PREPARE_LENGTH_Capability |
| TX_PWM_BURST_Closure_Extension | ≥ | RX_PWM_BURST_Closure_Length_Capability |
| TX_Min_ActivateTime TX_HS_ADAPT_Length TX_HS_ADAPT_Length | ≥ ≥ ≥ | Min[RX_Min_ActivateTime_Capability, RX_Advanced_Min_ActivateTime_Capability] RX_HS_Gx_ADAPT_INITIAL_Capability2 RX_HS_Gx_ADAPT_REFRESH_Capability2 |

Note: 1. n = 1, 2, or 3, and depends on the value of RX_HSGEAR. 2. x=4 or 5; Applicable only to G4 and G5
