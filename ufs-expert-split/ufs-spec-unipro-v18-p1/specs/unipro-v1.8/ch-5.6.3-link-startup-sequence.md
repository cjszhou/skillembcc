---
spec: UniPro
spec_version: "v1.8"
section: "5.6.3"
title: "5.6.3 Link Startup Sequence"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.6 Protocol Features"]
pdf_pages: "86-88"
printed_pages: "64-66"
has_tables: true
figures: []
---

# 5.6.3 Link Startup Sequence

The Link Startup Sequence is a multi-phase handshake, which exchanges UniPro trigger events to establish initial Link communication, in both directions, between two directly attached UniPro Devices. Mapping of the UniPro trigger events to M-PHY trigger events is defined in Section 5.7.6. Before initial or repeated Link Startup Sequence, all available M-TXs and M-RXs shall be (re-)powered and reset into M-PHY HIBERN8 state, and the PA Layer shall be reset and enabled using the primitives described in Section 5.4.2.1 to Section 5.4.2.4. Link Startup shall be initiated by the DME using the PA_LM_LINKSTARTUP.req primitive. The Link Startup Sequence might be initiated at the same time on both ends of the Link or at different times. The UniPro stack shall not autonomously generate a Link Startup as part of DL Layer error recovery. The Link Startup Sequence is protected with a timeout mechanism. If the sequence is not completed within a specified time (PHY-specific), the sequence is aborted and the DME is notified with a PA_LM_LINKSTARTUP.cnf_L primitive having the status parameter set to FAILURE. A successful Link Startup is indicated with the status parameter set to SUCCESS.

##### 5.6.3.1 Phases of the Link Startup Sequence

Both ends of a Link might enter the Link Startup Sequence at the same time. Alternatively, one end might start a Link Startup and the other end might detect this, reset itself and then enter into Link Startup. Table 13 defines the five phases of the Link Startup Sequence. When the PA Layer receives the PA_LM_LINKSTARTUP.req primitive from the DME, it shall enter the sequence at the initialization phase (see Section 5.7.8.1). When the PA Layer finalizes the Link Startup Sequence in phase 5, it shall confirm this to the DME with the PA_LM_LINKSTARTUP.cnf_L primitive. The Link Startup Sequence is very robust. It uses robust PHY trigger events and transmits each trigger multiple times. If a Link Startup fails continuously it probably indicates that the peer Device is not present, not powered, or has some fatal error. The failure is reported to the DME with a PA_LM_LINKSTARTUP.cnf_L primitive with the parameter set to FAILURE. Each Device shall incorporate a timeout to know when it is appropriate to abort the attempt to startup a Link (see Section 5.7.8.1).


**Table 13 — Link Startup Sequence**
| Phase | PA Transmitter | PA Receiver |
|---|---|---|
| 0 | Continue to send TRG_UPR0 (all available Lanes) | Wait for TRG_UPR0 reception. Lane discovery (see Section 5.7.8.2) |
| 0b | Send two additional TRG_UPR0 (all available Lanes) Then proceed with phase 1 | Ignore all data |
| 1 | Continue to send TRG_UPR1 | Wait for TRG_UPR1 reception on all Lanes Re-align Lane numbering (Section 5.7.8.3) |
| 2 | Send two additional TRG_UPR1 Then proceed with phase 3 | Ignore all data |
| 3 | Continue to send TRG_UPR2 on all Lanes | Wait for TRG_UPR2 reception on PHY RX Data Lane 0<br>• TRG_UPR2 (-> advance to phase 4)<br>• TRG_UPR1 (-> ignore)<br>• Others (-> ignore) |
| 4 | Send two additional TRG_UPR2 on all Lanes Then proceed with Phase 5 | Ignore all data |
| 5 | Transfer Capabilities | Receive Capabilities and apply down grading |
|  | Report to the DME using PA_LM_LINKSTARTUP.cnf_L that the Link Startup Sequence succeeded. Exit the Link Startup Sequence and enter SlowAuto_Mode. |  |


##### 5.6.3.2 Terminating a Link Startup

A UniPro Link Startup sequence shall be aborted without reporting PA_LM_LINKSTARTUP.cnf_L to the DME by either of the following conditions:
- Local Application setting Power Mode to Off_Mode (via DME_POWEROFF.req or
implementation specific procedures)
- Local Assertion of UniPro Cold Reset or UniPro Warm Reset

##### 5.6.3.3 Error Processing during Link Startup

During Link Startup, the PA layer shall only advance the Link Startup Phase, but never revert to an earlier Phase, even when receiving errors on the incoming Link. The PA Receiver should advance from Phase 0, Phase 1 or Phase 3 under the sufficient criteria of a correct reception of the corresponding expected trigger symbols. The PA Receiver should otherwise ignore received errors during Phase 0 up to Phase 4. The PA Receiver should ignore errors in the received M-PHY burst structure during Phase 0 up to Phase 5, see Figure 44 and Figure 45. The PA Receiver shall follow the error handling defined in Section 5.7.7, when in Phase 5. The PA Receiver shall remain in Phase 5 and generate a timeout, if any of the expected PACP capability indication frames is not received. A PA_LM_LINKSTARTUP.cnf_L(FAILURE) shall be generated only from timeout. The timeout may happen during any Phase of the Link Startup sequence and PA Layer and M-PHY settings between local and peer Device may be out of synchronization. In particular, timeout in local and peer PA Layer happen at different times. The PA Layer shall be reset and enabled again, the M-PHYs shall be powered and reset into
HIBERN8 immediately after PA_LM_LINKSTARTUP.cnf_L(FAILURE), to prepare for a new Link Startup attempt from the local DME or the peer Device. 5.7 PHY Adapter to M-PHY Interaction This section defines the interaction between the PHY Adapter and an M-PHY physical layer [MIPI02]. An M-PHY transmitter and an M-PHY receiver are called M-TX and M-RX, respectively. The M-PHY primitives and Attributes referred in this section are defined in [MIPI02].

#### 5.7.1 Data Transmission

An M-TX is capable of transmitting eight bit data symbols and a few control symbols. A UniPro stack shall use the following M-PHY control symbols: MARKER0 (MK0), MARKER1 (MK1), MARKER2 (MK2), MARKER3 (MK3), MARKER4 (MK4) and FILLER (FLR). PA TX shall use the following M-PHY M-TX-DATA primitives to transmit M-PHY symbols and to control the Link’s state:
- M-LANE-SYMBOL
- M-LANE-PREPARE
- M-LANE-BurstEnd
- M-LANE-SaveState
- M-LANE-AdaptStart
- M-LANE-AdaptComplete
PA RX shall use the following M-PHY M-RX-DATA SAP primitives to receive M-PHY symbols, to detect errors, and to detect changes in the Link’s state:
- M-LANE-SYMBOL
- M-LANE-PREPARE
- M-LANE-BurstEnd
- M-LANE-HIBERN8Exit
- M-LANE-MRXSaveState
- M-LANE-AdaptComplete

#### 5.7.2 PHY Control and Attributes

Each M-TX and M-RX has a separate set of Attributes as defined in [MIPI02]. These Attributes are accessed using the following M-PHY M-TX-CTRL-SAP and M-RX-CTRL-SAP primitives:
- M-CTRL-CFGGET
- M-CTRL-CFGSET
In addition, the following M-PHY primitives shall also be used for controlling and for monitoring the PHY:
- M-CTRL-CFGREADY
- M-CTRL-RESET
- M-CTRL-LINERESET
The PA Layer shall control M-TX Tactivate timing generation (TActivateControl = “ProtocolControlled” with M-TX RSE_PO_TX control), if required by the M-TX architecture. The PA Layer shall provide an access to all local M-PHY MODULE Attributes via the PA_LM_GET.req and PA_LM_SET.req primitives. The peer M-PHY MODULE Attributes are accessible via the PA_LM_PEER_GET.req and PA_LM_PEER_SET.req primitives. The M-PHY Attributes (0x00 to 0xFF, see [MIPI02]) shall be linearly mapped to UniPro Attributes 0x0000 to 0x00FF. For example, M-PHY’s TX_Amplitude Attribute (0x25) can be accessed using UniPro Attribute ID 0x0025. A particular M-TX or
