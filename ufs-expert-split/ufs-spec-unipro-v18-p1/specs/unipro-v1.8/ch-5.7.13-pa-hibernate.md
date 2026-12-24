---
spec: UniPro
spec_version: "v1.8"
section: "5.7.13"
title: "5.7.13 PA Hibernate"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.7 PHY Adapter to MPHY Interaction"]
pdf_pages: "137-141"
printed_pages: "115-119"
has_tables: false
figures: ["51", "52"]
---

# 5.7.13 PA Hibernate

Hibernate is separated from the normal Power Mode change operation. The hibernate enter and hibernate exit procedures are described in this section. When entering hibernate, the current Power Mode configuration, including M-PHY settings and Lane count information, are stored. They are automatically restored when exiting hibernate. The PA Layer delays the exit hibernate operation until HIBERNATE_TIMER has expired.

##### 5.7.13.1 Entering Hibernate

The DME issues a PA_LM_HIBERNATE_ENTER.req primitive to the PA Layer to put the PA Layer into hibernate. If the PA Layer is not busy with another Power Mode change operation, it shall respond with the PA_LM_HIBERNATE_ENTER.cnf_L primitive with the parameter set to SUCCESS. Otherwise, it shall respond with the parameter set to FAILURE. When the procedure has completed successfully, the PA Layer shall issue a PA_LM_HIBERNATE_ENTER.ind primitive with the parameter set to PWR_LOCAL to the requesting DME. The peer PA Layer shall issue a PA_LM_HIBERNATE_ENTER.ind primitive with the parameter set to PWR_REMOTE to the peer DME. In error cases, the primitive has other status, e.g. PWR_BUSY or PWR_FATAL_ERROR. After successful completion of the procedure, the Link in both directions is in HIBERNATE_STATE and the M-PHY MODULEs are in HIBERN8. The squelch detection of an M-RX may be turned off on all Lanes, except Logical Lane 0, to save power. The procedure is depicted in Figure 51. Internally, the PA Layer shall use the same Link Configuration procedure as specified in Section 5.7.12, including capability check, handling of errors and retries and M- PHY configuration, with the following modifications:
- DME uses the PA_LM_HIBERNATE_ENTER.req primitive instead of using Attributes
- The PA Layer uses PA_LM_HIBERNATE_ENTER.cnf_L to indicate acceptance of the hibernate
request
- The PA Layer indicates the status with the PA_LM_HIBERNATE_ENTER.ind primitive
- User data in PACP_PWR_req and PACP_PWR_cnf frames is not used, and is not forwarded to the
DME (see Section 5.7.12.4)
- Entering hibernate never fails due to invalid configuration or capability checking
- For all active M-TXs, TX_HIBERN8_Control shall be set to ENTER, other Attributes shall not be
set
- For all active M-RXs, RX_Enter_HIBERN8 shall be set to YES, other Attributes shall not be set
The concurrency and error recovery methods are as in the normal Link Configuration procedure. If the Link Startup Sequence has not been started, a PA_LM_HIBERNATE_ENTER.req is not executed and the PA Layer shall return PA_LM_HIBERNATE_ENTER.cnf_L(FAILURE). The PA Layer shall generate the PA_LM_HIBERNATE_ENTER.cnf_L and PA_LM_HIBERNATE_ENTER.ind primitives as described previously.

![Figure 51 — Entering Hibernate (After Link Startup)](images/fig-51.png)

**Figure 51 — Entering Hibernate (After Link Startup)**


##### 5.7.13.2 Retained State Information

While in HIBERNATE_STATE, the following information shall be retained:
- PHY configuration (retained by M-PHY MODULEs)
- Information gathered during Link Startup Sequence:
- PA_ConnectedTxDataLanes, PA_ConnectedRxDataLanes
- PA_LogicalLaneMap
- PA_MaxRxPWMGear, PA_MaxRxHSGear
- PA_RemoteVerInfo
- PA_SleepNoConfigTime, PA_StallNoConfigTime, PA_SaveConfigTime
- PA_RxHSUnterminationCapability, PA_RxLSTerminationCapability
- PA_TActivate
- PA_Granularity
- PA_TxTrailingClocks
- PA_PACPReqTimeout, PA_PACPReqEoBTimeout
- PA_PeerScrambling
- PA_TxSkip
- PA_TxSkipPeriod
- PA_Local_TX_LCC_Enable
- PA_Peer_TX_LCC_Enable
- PA_TxMk2Extension
- PA_Hibern8Time
- PA_TxHsG1SyncLength
- PA_TxHsG1PrepareLength
- PA_TxHsG2SyncLength
- PA_TxHsG2PrepareLength
- PA_TxHsG3SyncLength
- PA_TxHsG3PrepareLength
- PA_TxHsG4SyncLength
- PA_TxHsG4PrepareLength
- PA_PeerRxHsAdaptRefresh
- PA_PeerRxHsAdaptInitial
- PA_MK2ExtensionGuardBand
In addition, the PA Layer shall retain the Link configuration active before entering HIBERNATE_STATE which is gettable through the following Attributes (see Section 5.8):
- PA_PWRMode
- PA_ActiveTxDataLanes, PA_ActiveRxDataLanes
- PA_TxGear, PA_RxGear
- PA_HSSeries
- PA_TxTermination, PA_RxTermination
- PA_Scrambling
- PA_TxHsAdaptType
- PA_AdaptAfterLRSTInPA_INIT

##### 5.7.13.3 Exiting Hibernate

The DME may request the PA Layer exit hibernate by issuing a PA_LM_HIBERNATE_EXIT.req primitive. The PA Layer shall confirm the request with a PA_LM_HIBERNATE_EXIT.cnf_L primitive. When the exit hibernate procedure has completed, the local PA Layer shall issue a PA_LM_HIBERNATE_EXIT.ind primitive to the local DME with the parameter set to PWR_LOCAL. Similarly, when the peer PA Layer detects the end of hibernate, it shall issue a PA_LM_HIBERNATE_EXIT.ind primitive to the peer DME with the parameter set to PWR_REMOTE. The PA_LM_HIBERNATE_EXIT.ind primitive indicates that the Link is restored and is using the configuration that was active before hibernation. The PA Layer uses M-PHY signaling to exit HIBERNATE_STATE. First, all active TX Lanes shall be woken up by setting TX_HIBERN8_Control to EXIT. This causes the M-TXs to begin driving DIF-N to the Lanes. The local PA Layer shall wait for PA_TActivate, and then start a timer WAIT_HIBERN8EXIT_TIMER set to PA_PeerWakeTimeout. When the peer M-RX detects DIF-N, it wakes up and informs the peer PA Layer with a M-LANE- HIBERN8Exit.indication primitive. The M-LANE-HIBERN8Exit.indication primitive shall cause the peer PA Layer to wake up and issue PA_LM_PRE_HIBERNATE_EXIT.ind to the DME. The DME shall perform hibernate exit preparations on DL, N and T Layer according to and issue Section 9.5.2 PA_LM_PRE_HIBERNATE_EXIT.rsp_L to the peer PA Layer. When the peer PA Layer receives PA_LM_PRE_HIBERNATE_EXIT.rsp_L, it shall wake up its M-TXs by setting TX_HIBERN8_Control to EXIT on all active Lanes. The peer PA TX shall start a timer set to PA_TActivate. If the timer expires, indicating that the hibernate has ended, the PA Layer shall send PA_LM_HIBERNATE_EXIT.ind(PWR_REMOTE) to the peer DME. After reception of PA_LM_PRE_HIBERNATE_EXIT.rsp_L, the peer PA RX shall be able to receive symbol data from the M- RX and forward it to the DL Layer. When the local M-RX detects DIF-N, it wakes up and sends the local PA Layer a M-LANE-HIBERN8Exit.indication primitive. The local PA Layer shall stop WAIT_HIBERN8EXIT_TIMER and indicate that the hibernate has ended by sending the local DME PA_LM_HIBERNATE_EXIT.ind(PWR_LOCAL). If WAIT_HIBERN8EXIT_TIMER expires, the hibernate exit has failed and the local PA Layer shall issue a PA_LM_HIBERNATE_EXIT.ind(PWR_FATAL_ERROR) to the local DME. At this point, the Link is in unknown, possibly inoperable state. Immediately after the local PA Layer issues PA_LM_HIBERNATE_EXIT.ind(PWR_LOCAL), the local DL layer may request transmission from the local PA Layer. This transmission granted by the local PA may cause M-LANE-PREPARE.indication and M-LANE-SYMBOL.indication arriving at the peer PA Layer during the time the peer PA TX still waits for PA_TActivate. Provisions initiated by the peer DME between PA_LM_PRE_HIBERNATE_EXIT.ind and PA_LM_PRE_HIBERNATE_EXIT.rsp_L shall ensure that the peer DL Layer shall correctly receive this data. The peer DL Layer shall, however, only request transmission from the peer PA after PA_LM_HIBERNATE_EXIT.ind(PWR_REMOTE). If the Link Startup Sequence has not been started, a PA_LM_HIBERNATE_EXIT.req primitive shall cause the PA Layer to skip the wake-up procedure previously described, i.e. driving DIF-N and waiting for incoming DIF-N. Similarly, if the PA Layer receives a M-LANE-HIBERN8Exit.indication primitive while the Link Startup Sequence has not begun, the PA Layer shall skip the wake-up procedure previously described, i.e. driving DIF-N. The PA Layer shall generate the PA_LM_HIBERNATE_EXIT.cnf_L and PA_LM_HIBERNATE_EXIT.ind primitives as described previously. Exiting hibernate is depicted in Figure 52.

![Figure 52 — Exiting Hibernate (After Link Startup)](images/fig-52.png)

**Figure 52 — Exiting Hibernate (After Link Startup)**

