---
spec: UniPro
spec_version: "v1.8"
section: "5.7.15"
title: "5.7.15 PHY Testing"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.7 PHY Adapter to MPHY Interaction"]
pdf_pages: "143-147"
printed_pages: "121-125"
has_tables: true
figures: []
---

# 5.7.15 PHY Testing

This section describes the PA Layer’s operation in the PHY test-mode. The behavior and functionalities may differ from the normal operation. To be able to define a generic way to test the M-PHY, a specific M-PHY Test Feature is required. This Test Feature is essentially a controllable state machine, which can generate and send certain patterns of M-PHY symbols to the M-PHYs, which can be received and analyzed by a specialized tool. These test patterns are encapsulated into PACP frames, so that in receiver testing, the Test Feature shall use the frame verification of a PACP frame. The number of passed and failed test patterns can be read from the PA_PACPFrameCount and PA_PACPErrorCount counters (see Section 5.7.7). Since the PA Layer and the M-PHY Test Feature need to be both in direct contact with the M-PHY, the PA Layer shall support two modes of operation: the normal operating mode and a dedicated mode for testing the M-PHY. To put the PA Layer of a DUT in a testing mode, the Tester shall send a PACP_TEST_MODE_req frame. When a UniPro Device, the DUT, receives the PACP_TEST_MODE_req frame, the PA Layer of the DUT shall go to the testing mode. The PA Layer of the DUT shall stop to forward any PA Symbols to the Data Link Layer and shall not accept any PA Symbols from the Data Link Layer. The PA Layer shall be able to receive a PACP_TEST_MODE_req frame until the end of Phase 0 of the Link Startup Sequence. This capability provides a mechanism for test equipment to bypass the Link Startup Sequence of the UniPro stack. In addition, the PA Layer may be able to receive the frame after Phase 0, but shall not receive a PACP_TEST_MODE_req frame after completing the Link Startup Sequence. A UniPro Device shall implement the PHY test mode as DUT, and may implement the PHY test mode acting as Tester. A DUT shall implement the following operations in the PHY test mode:
- Lane merging, distribution, and synchronization
- Reception and decoding of the following PACP frames:
- PACP_TEST_MODE_req
- PACP_GET_req and PACP_SET_req
- PACP_TEST_DATA
- Transmission and encoding of the following PACP frames:
- PACP_GET_cnf
- PACP_SET_cnf in response to a PACP_SET_req with the Cnf flag set to `1´
- PACP_TEST_DATA
A Tester shall implement the following operations in addition to above list:
- Reception and decoding of the following PACP frames:
- PACP_GET_cnf
- PACP_SET_cnf
- Transmission and encoding of the following PACP frames:
- PACP_GET_req
- PACP_SET_req (mandated: Cnf flag = `0´)
- PACP_TEST_MODE_req
The Tester prepares entry into PHY test mode by applying a reset to the DUT and a PA_LM_RESET.req followed by a PA_LM_ENABLE_LAYER.req. Then, the Tester drives the outbound M-TXs out of HIBERN8 by applying PA_LM_SET.req(, TX_HIBERN8_Control, ”EXIT”,) to all available M-TX Lanes, followed by a PA_LM_SET.req(, PA_PHYTestControl, CfgReady=1,). The Tester waits for the M-TX to complete the exit from HIBERN8, then continues requesting test mode entry via PA_LM_TEST_MODE_req. The PA Layer shall send the PACP_TEST_MODE_req frame on a single Lane before or during the Link Startup Sequence initiated by a DUT. The reception of the frame shall cause the PA
Layer to cancel an active Link Startup Sequence immediately and enter into test mode. The PA Layer maps the inbound Logical Lane number 0 to the single Lane at which the PACP_TEST_MODE_req is received. The DUT may signal successful entry into test mode by waking up its own outbound M-TXs, if it has not yet started the Link Startup sequence. The PA Layer shall exit from the test-mode with power-on reset or with PA_LM_RESET.req. The following information, which is normally gathered during the Link Startup Sequence, shall be manually set via PACP_SET_req frames:
- PA_ConnectedTxDataLanes
- PA_ConnectedRxDataLanes
- PA_ActiveTxDataLanes
- PA_ActiveRxDataLanes
- PA_LogicalLaneMap
- PA_SleepNoConfigTime
- PA_StallNoConfigTime
In the test mode, the M-PHY MODULE’s power configuration is not handled by the PA Layer’s normal Power Mode change operation. Instead, the M-PHY MODULE’s configuration shall be set via PACP_SET_req frames directly to the M-PHY MODULE’s Attributes. Therefore, the PA Layer shall allow all access to M-PHY MODULE’s Attributes, including those that are specified to be write-protected in the normal mode. The M-CTRL-CFGREADY.request primitive is controlled via PA_PHYTestControl. M-TXs shall be controlled as follows:
- If ContBurst in PA_PHYTestControl is set to ‘0’, the PA Layer TX shall create a new burst for
each transmitted PACP frame. When there is no data to be sent, the M-TX shall be in SAVE state.
- If ContBurst is set to ‘1’ in PA_PHYTestControl, the PA Layer TX shall keep the M-TX in
BURST mode. When there is no data to be sent, the PA Layer TX shall send FILLERs. PACP frames comprising payload data with repetitive character, like CRPAT or CJTPAT, should be sent back to back with a minimum amount of FILLERs being inserted between successive Frames.
- When LineReset is set to ‘1’ in PA_PHYTestControl, the PA Layer TX shall issue an M-CTRL-
LINERESET.request on all PA_ConnectedTxDataLanes. Note, the bit is automatically cleared.
- When CfgReady is set to ‘1’ in PA_PHYTestControl, the PA Layer TX shall issue an M-CTRL-
CFGREADY.request to all M-TXs and M-RXs. Note, the bit is automatically cleared.
- When Adapt is set to ‘1’ in PA_PHYTestControl, the PA Layer TX shall issue a M-LANE-
AdaptStart.request becoming effective on the next outbound BURST on all PA_ActiveTxDataLanes. Before applying this setting, all Adapt related attributes in M-PHY must be configured in local M-TX and peer M-RX. Adapt condition checks for Mode and Gear prerequisites are not automated. Note that the bit is automatically cleared after the M-TX has finished Adapt.
- Scrambling should always be switched off.
In the case that multiple bits in PA_PHYTestControl are set, the bits should be processed in the above order. An implementation may restrict the setting of certain multiple bit combinations. In test mode, Link timing is no longer controlled by the PA Layer, but by the Tester Application. For this reason, the Tester Application shall respect necessary processing latencies inferred by the Device Under Test, applying gap times between subsequent PACP frames. The PA Layer shall send test patterns when TestPatternTransmit is set in PA_PHYTestControl. The PA Layer shall encode the test pattern data into a PACP_TEST_DATA frame as shown in Table 19. The PA Layer supports two Test Patterns, CJTPAT and CRPAT with four variations for different lane counts. The generated test pattern sequence is selected with the TestPatternSelect parameter in PA_PHYTestControl. The PA Layer shall generate the CJTPAT sequence when TestPatternSelect is set to’0’ and the CRPAT sequence when TestPatternSelect is set to ‘1’. The PA Layer shall select the variation based on the value in
PA_ActiveTxDataLanes. The CJTPAT and CRPAT test sequences are given in Section 5.7.15.1 and Section 5.7.15.2, respectively.


**Table 19 — PHY Test Pattern PACP frames**
| Pattern | Active Lanes | PACP frame | Payload | CRC-16 |
|---|---|---|---|---|
| CJTPAT | 1 | PACP_TEST_DATA_0 | CJTPAT_1 | 0xAE43 |
| CRPAT |  |  | CRPAT_1 | 0xFFA6 |
| CJTPAT | 2 | PACP_TEST_DATA_1 | CJTPAT_2 | 0x9AE7 |
| CRPAT |  |  | CRPAT_2 | 0xE543 |
| CJTPAT | 3 | PACP_TEST_DATA_2 | CJTPAT_3 | 0x6A6C |
| CRPAT |  |  | CRPAT_3 | 0xBBBE |
| CJTPAT | 4 | PACP_TEST_DATA_3 | CJTPAT_4 | 0x68D4 |
| CRPAT |  |  | CRPAT_4 | 0x43E6 |


##### 5.7.15.1 CJTPAT Sequences

The payload of the CJTPAT Test Pattern PACP frames shall be as specified in Table 20. The left column specifies the PA Layer Symbol while the value in the CJTPAT_n column specifies how many times that symbol is transmitted. Empty cell equals zero (i.e. the symbol is not transmitted at all). These symbols shall be transmitted in the order shown in the table from top to bottom.


**Table 20 — CJTPAT Test Patterns**
| PA Symbol | Repeat Count |  |  |  |
|---|---|---|---|---|
|  | CJTPAT_1 | CJTPAT_2 | CJTPAT_3 | CJTPAT_4 |
| 0x0ABD | – | – | 1 | – |
| 0x0AFD | – | – | – | 2 |
| 0x7E7E | 21 | 42 | 63 | 84 |
| 0x7E74 | 1 | 2 | 3 | 4 |
| 0x7EAB | 1 | 2 | 3 | 4 |
| 0xB5B5 | 6 | 12 | 18 | 24 |
| 0xB55E | 1 | 2 | 3 | 4 |
| 0x4A7E | 1 | 2 | 3 | 4 |
| 0x7E7E | 21 | 42 | 63 | 84 |
| 0x7E6B | 1 | 2 | 3 | 4 |
| 0x7E54 | 1 | 2 | 3 | 4 |
| 0x4A4A | 6 | 12 | 18 | 24 |
| 0x4ABE | 1 | 2 | 3 | 4 |
| 0xB57E | 1 | 2 | 3 | 4 |
| 0x9AAB | 1 | 1 | 1 | 2 |
| 0x9AE7 | – | – | 1 | – |
| 0x0AAB | – | – | – | 1 |


##### 5.7.15.2 CRPAT Sequences

The payload of the CRPAT Test Pattern PACP frames shall be as follows:
- CRPAT_1: 10*(ABCDEF) + 1*(ABG)
- CRPAT_2: 10*(ABBCCDDEEFFA) + 1*(ABBCG)
- CRPAT_3: 1*(H) + 10*(ABCBCDCDEDEFEFAFAC) + 1*(ABCBCDGG)
- CRPAT_4: 2*(K) + 10*(ABCDBCDECDEFDEFAEFABFABC) + 1*(ABCDBCDEGLG)
In the above sequences, the number defines the repeat count of the symbol vectors given in the parenthesis. The symbols are abbreviated to capital letters for editorial reason. The mapping of letters to PA Symbols is given in Table 21.


**Table 21 — CRPAT Test Pattern PA Symbols**
| A | B | C | D | E | F | G | H | K | L |
|---|---|---|---|---|---|---|---|---|---|
| 0xB314 | 0x5EFB | 0x3559 | 0xBED7 | 0x2347 | 0x6B8F | 0xAAB8 | 0x0ABD | 0x0AFD | 0xAAB1 |

