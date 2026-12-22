---
spec: M-PHY
spec_version: "v5.0"
section: "7.3.9-7.3.12"
title: "7.3.9 M-CTRL-LINERESET.request ... 7.3.12 Sequence of Service Primitives"
parent_sections: ["7 The Protocol Interface", "7.3 M-TX-CTRL SAP and M-RX-CTRL SAP"]
pdf_pages: "162-165"
printed_pages: "142-145"
has_tables: false
figures: ["54"]
---

# 7.3.9 M-CTRL-LINERESET.request

This primitive requests an M-TX perform a LINE-RESET action. All configuration settings (rates, amplitudes, etc.) are lost and reset to default values. The M-TX also asserts a signal on the LINE so that the remote M-RX recognizes the LINE-RESET state and acts as defined in Section 4.7.4.1.

##### 7.3.9.1  Semantics of the Service Primitive

The semantics of the M-CTRL-LINERESET.request primitive are as follows: ( TActivateControl ) The primitive parameter is defined in Table 38.

##### 7.3.9.2 When Generated

The Protocol Layer shall issue M-LANE-BurstEnd.request and wait for TACTIVATE after the M-TX has generated M-LANE-SaveState.indication before issuing with TActivateControl set to “ProtocolControlled”. If M-CTRL-LINERESET.request with TActivateControl set to “PhyControlled” is issued when the M-TX is in BURST state, the Protocol Layer shall be aware the PAYLOAD of an ongoing BURST is interrupted immediately, and the M-TX might not trigger the proper BURST closure condition.

##### 7.3.9.3 Effect on Receipt

Upon receiving this request with TActivateControl set to “ProtocolControlled”, the M-TX shall immediately drive the LINE-RESET condition as described in Section 4.7.4.1. If this request is received with TActivateControl set to “PhyControlled”, the M-TX shall immediately drive DIF-N on the LINE for TACTIVATE before driving the LINE-RESET condition.

#### 7.3.10 M-CTRL-LINERESET.indication

This primitive reports to the Protocol Layer that the M-RX has been reset by a LINE-RESET

##### 7.3.10.1 Semantics of the Service Primitive

The semantics of the M-CTRL-LINERESET.indication primitive are as follows: M-CTRL-LINERESET.indication ( ) This primitive has no parameter.

##### 7.3.10.2 When Generated

When M-RX detects LINE-RESET as described in Section 4.7.4.1, it shall indicate the same to the Protocol Layer using this primitive.

##### 7.3.10.3 Effect on Receipt

When the Protocol Layer receives this primitive, it should be aware that the LANE is reset by a LINE-RESET and both M-TX and M-RX on this LANE will be in default state with default attribute values.

#### 7.3.11 M-CTRL-LINERESET.confirm

This primitive informs the Protocol Layer that the MODULE has completed a previously requested LINE-RESET action.

##### 7.3.11.1 Semantics of the Service Primitive

The semantics of the M-CTRL-LINERESET.confirm primitive are as follows: M-CTRL-LINERESET.confirm ( ) This primitive has no parameter.

##### 7.3.11.2 When Generated

After a request from the Protocol Layer to an M-TX to reset the LANE by a LINE-RESET, the M-TX shall issue this primitive upon completion of the LINE-RESET operation as described in Section 4.7.4.1. After exiting LINE-RESET, the Protocol Layer shall keep the M-TX for a given LANE in SAVE state for at least TMIN_SAVE_CONFIG.

##### 7.3.11.3 Effect on Receipt

Upon receiving this primitive the Protocol Layer should aware that the M-TX has completed LINE-RESET activity and reset all configuration settings to default values while entering into SLEEP or STALL state.

#### 7.3.12 Sequence of Service Primitives

The possible relationships among primitives at M-TX-CTRL SAP and M-RX-CTRL SAP are illustrated by the given time sequence diagrams shown in Figure 54. They also indicate a possible logical relationship in terms of time. Primitives that occur earlier in time and connected by dotted lines are logical predecessors of subsequent primitives.

![Figure 54 — Sequence of Service Primitives at M-TX-CTRL SAP and M-RX-CTRL SAP](images/fig-54.png)

**Figure 54 — Sequence of Service Primitives at M-TX-CTRL SAP and M-RX-CTRL SAP**

