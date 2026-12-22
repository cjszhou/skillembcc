---
spec: M-PHY
spec_version: "v5.0"
section: "D.1-D.2"
title: "D.1 Attribute Pair Matching for MODULEs of a LANE ... D.2 Attribute Values Changed with LANE Speed Setting"
parent_sections: ["Annex D Setting of Attributes Values (informative)"]
pdf_pages: "226-227"
printed_pages: "206-207"
has_tables: true
figures: []
---

# D.1 Attribute Pair Matching for MODULEs of a LANE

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
D.2

### D.2 Attribute Values Changed with LANE Speed Setting

D.2.1

#### D.2.1 Intra-MODE GEAR Change

The following attribute pairs should be changed when a LANE needs to be switched from one HS_GEAR to another HS_GEAR (Intra-MODE change), while accommodating the restrictions in Table 56:
- 
TX_HSGEAR and RX_HSGEAR – for a different HS-GEAR in the same RATE series
- 
TX_HSRATE_Series and RX_HSRATE_Series – for the same HS-GEAR in a different RATE series
- 
TX_HSGEAR and RX_HSGEAR, TX_HSRATE_Series and RX_HSRATE_Series – for a different HS-GEAR in a different RATE series D.2.2

#### D.2.2 Inter-MODE Gear Change

When LANE settings need to be changed from one MODE to another, the TX_MODE and RX_MODE attribute values should be changed, while accommodating the restrictions in Table 56, along with the attribute pairs listed in Section D.2.1 based on the MODE and GEAR being requested.
