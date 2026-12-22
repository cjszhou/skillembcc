---
spec: UniPro
spec_version: "v1.8"
section: "D.1.1"
title: "D.1.1 Signal Definition"
parent_sections: ["Annex D CPort Signal Interface (informative)", "D.1 Multiplexed CPort Signal Interface"]
pdf_pages: "361-368"
printed_pages: "339-346"
has_tables: true
figures: ["143", "144"]
---

# D.1.1 Signal Definition

The multiplexed CPort signal interface, depicted in Figure 143, consists of five signal groups:
- Global, which includes the clock
- T_CO_DATA.req, which includes the short-header data transmission signals
- T_CO_DATA.ind, which includes the short-header data reception signals
- T_CO_FLOWCONTROL.req, which includes the flow-control transmission signals
- TX Status and Arbitration, which includes optional signals for external TX CPort arbitration

![Figure 143 — Multiplexed CPort Signal Interface Example](images/fig-143.png)

**Figure 143 — Multiplexed CPort Signal Interface Example**

All signals of the CPort signal interface are synchronous to the rising edge of t_clk. The T_CO_DATA.req, T_CO_DATA.ind and T_CO_FLOWCONTROL.req reflect the UniPro T_CO_SAP. The Application has a TX CPort arbiter that controls which Fragment is sent to which CPort, and at what time. If the interface consists of multiple CPorts, this Application controlled arbitration cannot control nor effect the UniPro Transport Layer CPort arbitration between multiple physically implemented multiplexed CPorts. For example, if there are a few Fragments queued at more than one UniPro CPort, only the Application layer defines the order of transmission of these Fragments. The CPort signal interface multiplexes CPort data transfers in order to limit the number of signals, and because data is serialized by the UniPro stack. The UniPro stack can assist the arbitration through the Status and Arbitration signal group. There is no need for similar arbitration signals at the RX side, as the data is serialized before being transferred over the UniPro Link. A detailed description of the CPort interface signals is shown in Table 108.


**Table 108 — Multiplexed CPort Interface Signal Definition**
| Signal Name | Driver | Description |
|---|---|---|
| Global Group |  |  |
| t_clk | Clock source Main Clock | All the signals of the CPort signal interface are synchronous to the rising edge of t_clk. |
| T_CO_DATA.req Group |  |  |
| t_tx_valid | Application | Transmitter Valid When '1', this signal indicates that t_tx_cportid, t_tx_data, t_tx_byte_en, t_tx_eof and t_tx_eom are valid, and will remain valid, until they are accepted by the CPort by setting t_tx_accept to '1'. Data is transferred when t_tx_valid and t_tx_accept are both '1'. |
| t_tx_accept | CPort | Transmitter Accept When '1', this signal indicates that the CPort is ready to accept data. The UniPro stack may set t_tx_accept to '1' before t_tx_valid is set to '1' by Application. |
| t_tx_cportid[C:0] | Application | Transmitted CPort ID This signal indicates the local CPort ID to which the data is destined. This signal is sampled when t_tx_valid is '1', and is driven with each data element. The signal width depends on the number ofCPorts in the UniPro stack, e.g., if sixteen CPorts are implemented, C = 3. The t_tx_cportid value remains constant for all valid clocks in a Message Fragment, and only changes after the t_tx_eof has indicated an End Of Fragment to the UniPro Stack. |
| t_tx_data[(8*N-1):0] | Application | Transmitter Data This signal width is a multiple of 8, and is implementation-specific. The byte transmission order is t_tx_data[(8*N-1):(8*N-8)] (MS byte), t_tx_data[(8*N-9):(8*N-16)], … t_tx_data[7:0] (LS byte). |
| t_tx_byte_en[(N-1):0] | Application | Transmitter Byte Enable In the case of a multi-byte data interface, this signal contains one bit per data byte. The t_tx_byte_en[i] values of '1' and '0' indicate the presence and absence of valid data for the i-th byte (t_tx_data[(i*8+7):(i*8)]), respectively. The t_tx_byte_en bits for a Fragment shall be contiguous. Thus, in the last data transfer of a Fragment, the permissible values for t_tx_byte_en are only those values with adjacent valid bytes starting from the MS byte. For example with N = 4, the permissible t_tx_byte_en values are 0b1111, 0b1110, 0b1100 and 0b1000. The Application may defer termination of a Message transmitting an isolated End Of Message without the need to present payload at t_tx_data. In this case t_tx_eom is set to 0b1 together with t_tx_byte_en being set to 0b0000. A Message carries no payload at all, if such an isolated End Of Message transfer is directly preceded by another transfer with t_tx_eom being set. |

340

| Signal Name | Driver | Description |
|---|---|---|
| t_tx_result[2:0] | CPort | Transmitter Request Result This is the CPort response to the Application's T_CO_DATA.req. t_tx_result is valid one cycle after both t_tx_valid and t_tx_accept were set to ‘1’. t_tx_result uses the values for L4CPortResultCode as shown in Table 68. The following values are valid: 0: SUCCESS; The data was received by the CPort successfully. 1: NO_CONNECTION; The given CPort number is not connected. 3: NO_CPORT; The given CPort number does not exist. 6: NO_PEER_TC; The peer Device does not support the given TC. 7: INVALID_FRAGMENT; The given Fragment is corrupted. |
| t_tx_eof | Application | Transmitter End Of Fragment When '1', this signal indicates that the last byte of the Fragment is sent on the t_tx_data lines. The least significant-enabled byte is the final byte of the Message Fragment. The current Fragment is finalized, and any new data to the same CPort starts a new Fragment. This signal can be used to control the size of Segments on the Link. |
| t_tx_eom | Application | Transmitter End Of Message When '1', this signal indicates the end of the Message. The last Message byte is the least significant enabled byte transferred by t_tx_data. The last Message byte is either transferred in the same clock cycle as t_tx_eom or in a previous clock cycle with t_tx_eom = 0b0 followed by the transfer of t_tx_eom = 0b1 together with t_tx_byte_en = 0b0000). Setting t_tx_eom to '1' results in the EOM flag being set to '1' for the Segment containing the last Message byte. A Segment with EOM flag being set is also transmitted, if the Message contains zero payload bytes. |
| T_CO_DATA.ind Group |  |  |
| t_rx_valid | CPort | Receiver Valid When '1', this signal indicates that t_rx_cportid, t_rx_data, t_rx_byte_en, t_tx_eof, t_rx_som and t_rx_eom are valid, and will remain valid, until they are accepted by the Application by setting t_rx_accept to '1'. The data is transferred when t_rx_valid and t_rx_accept are both '1'. |
| t_rx_accept | Application | Receiver Accept When '1', this signal indicates that the Application is ready to accept data. The Application may set t_rx_accept to '1' before t_rx_valid is set to '1'. |

341

| Signal Name | Driver | Description |
|---|---|---|
| t_rx_cportid[C:0] | CPort | Receiver CPort ID This signal indicates the CPort ID to which the data belongs. This signal is sampled when t_rx_valid is '1', and is driven with each data element. The signal width depends on the number of CPorts in the UniPro stack, e.g., if sixteen CPorts are implemented, C = 3. A CPORT ‘N’ that receives a message containing no payload is indicated by t_rx_valid, t_rx_som, t_rx_eof and t_rx_eom being set while t_rx_byte_en = 0b0000 and t_rx_cportid = N |
| t_rx_data[(8*N-1):0] | CPort | Receiver Data This signal width is a multiple of 8, and is implementation-specific. The byte transmission order is t_rx_data[(8*N-1):(8*N-8)] (MS byte), t_rx_data[(8*N-9):(8*N-16)], … t_rx_data[7:0] (LS byte). |
| t_rx_byte_en[(N-1):0] | CPort | Receiver Byte Enable In the case of a multi-byte data interface, this signal contains one bit per data byte. The t_rx_byte_en[i] values of '1' and '0' indicate the presence and absence of valid data for the i-th byte (t_rx_data[(i*8+7):(i*8)]), respectively. The t_rx_byte_en bits for a Fragment shall be contiguous. Thus, in the last data transfer of a Fragment, the permissible values for t_rx_byte_en are only those values with adjacent valid bytes starting from the MS byte. For example with N = 4, the permissible t_rx_byte_en values are 0b1111, 0b1110, 0b1100 and 0b1000. The value t_rx_byte_en = 0b0000 is permissible only, when t_rx_eom is set. |
| t_rx_som | CPort | Receiver Start Of Message When '1', this signal informs the Application Layer that the MS byte of this access is the first byte of a new Message. |
| t_rx_eom | CPort | Receiver End Of Message When '1', this signal indicates that the last valid byte in t_rx_byte_en is the LS byte of the Fragment that is also the last valid byte of the Message. A Message containing no payload is indicated by t_rx_som and t_rx_eom being set while t_rx_byte_en = 0b0000. |
| t_rx_eof | CPort | Receiver End Of Fragment When '1', this signal indicates reception of the last byte of a Message Fragment, which is the least significant enabled-byte transferred by t_rx_data in the same clock cycle. Note: A Message Segment in L4 might be mapped to a single Message Fragment in the Application Layer. |

342

| Signal Name | Driver | Description |
|---|---|---|
| t_rx_fragment_status[1:0] | CPort | Receiver Fragment Status This signal indicates whether the currently received Fragment is valid or corrupt due to Fragment(s) being dropped in the CPort (by the CPort Safety Valve or Controlled Segment Dropping). t_rx_fragment_status uses the values for FragmentStatus as shown Table 68. The following values are valid: 0: FRAGMENT_CORRECT: The current Fragment transfer is correct 1: FRAGMENT_CORRUPT: The current Fragment transfer is corrupted as a CSD or CSV occurred after the start of current Fragment transfer 2: FRAGMENT_AFTER_GAP: The current Fragment transfer is correct but one or more Fragments were dropped due to a CSD or CSV before the start of current Fragment 3: FRAGMENT_CORRUPT_AFTER_GAP: The current Fragment is corrupted as a CSD orCSV occurred after the start of current Fragment transfer. In addition, one or more Fragments were dropped due to a CSD or CSV before the start of current Fragment The signal is set to '0' or '2' at the start of current Fragment depending on whether the previous Fragment was correctly delivered or not. Once the signal changes from '0' to '1', it stays constant until t_rx_eof is set to '1'. Once the signal changes from a value '2' to '3', it stays constant until t_rx_eof is set to '1'. |
| T_CO_FLOWCONTROL.req Group |  |  |
| t_fc_valid | Application | Flow Control Valid When '1', this signal indicates that t_fc_cportid and t_fc_credits are valid, and will remain valid, until they are accepted by the CPort by setting t_fc_accept to '1'. The data is transferred when t_fc_valid and t_fc_accept are both '1'. |
| t_fc_accept | CPort | Flow Control Accept When '1', this signal indicates that the CPort is ready to accept credits. The CPort may set t_fc_accept to '1' before t_fc_valid is set '1'. |
| t_fc_cportid[C:0] | Application | Flow Control CPort ID This signal indicates the CPort ID to which the credits are destined. The signal width depends on the number of CPorts in the UniPro stack, e.g., if sixteen CPorts are implemented, C = 3. |
| t_fc_credits[F:0] | Application | Flow Control Credits This signal indicates the number of credits for a CPort. The credits represent the free buffer space in bytes that became available from the last time t_fc_credits was asserted for the same CPort. The signal width, F + 1, is implementation-specific, and relates to the number of credits that can be issued at one time. When more credits than the t_fc_credits capacity needs to be transferred, the t_fc_credits signal must be asserted multiple times. |

343

| Signal Name | Driver | Description |
|---|---|---|
| t_fc_credits_accepted[F:0] | CPort | Flow Control Credits Accepted This signal is valid one cycle after t_fc_credits was transferred, and indicates the number of credits accepted by the CPort. All credits are transferred when t_fc_credits_accepted is equal to t_fc_credits from the previous cycle (equivalent to the SUCCESS value of L4CPortResultCode of T_CO_FLOWCONTROL.cnf_L). Only a partial number of credits are transferred when t_fc_credits_accepted is less than t_fc_credits from the previous cycle (equivalent to the CREDITS_EXCEEDED value of L4CPortResultCode of T_CO_FLOWCONTROL.cnf_L). The width of the t_fc_credits_accepted signal is identical to the t_fc_credits signal width. |
| t_fc_result[2:0] | CPort | Flow Control Result This is the CPort response to the Application's T_CO_FLOWCONTROL.req. This result code is valid one cycle after the t_fc_valid and t_fc_accept were asserted. t_fc_result uses the values for L4CPortResultCode as shown in Table 68. The following values are valid:<br>0: SUCCESS: The data was received by the CPort successfully<br>1: NO_CONNECTION: The given local CPort number is not connected<br>2: CREDITS_EXCEEDED: The given credits exceed the maximum number of allowed credits for the given local CPort number<br>3: NO_CPORT: The given local CPort number does not exist. 4 to 7: Invalid values |

344

| Signal Name | Driver | Description |
|---|---|---|
| TX Status / Arbitration Group |  |  |
| t_txsa_cport_status[(2*P-1):0] | CPort | CPort Status This signal reflects the status of each CPort, with t_txsa_cport_status[2*i+1:2*i] reflecting the status of the i-th CPort (P is the total number of CPorts). 0b00: SUCCESS; Indicates that the CPort is configured and usable for data transmission and reception. 0b01: NO_CONNECTION; Indicates that the CPort is not connected 0b11: NO_PEER_TC; Indicates that the CPort is connected to a Traffic Class which is not present in the peer UniPro node . 0b10: RESERVED; Value is reserved. |
| t_txsa_fc_for_maxsegment[(P-1):0] | CPort | Credits for Maximum Segment If the t_txsa_fc_for_maxsegment[i] signal is '1', the i-th CPort has enough end-to-end credits to send a maximum Segment (as determined by T_TCxTxMaxSDUSize), otherwise the i-th CPort has less credits (P is the total number of CPorts). |
| t_txsa_end_segment[(P-1):0] | CPort | End Of Segment The t_txsa_end_segment[i] signal is set to '1' for a single cycle every time Layer 4 introduces an end of Segment. |

345
D.1.2

#### D.1.2 Timing Diagrams

This section illustrates the functionality of the multiplexed CPort signal interface with timing diagrams. An example of a Message Fragment transfer from the Application to the UniPro stack is shown in Figure 144. The UniPro stack indicates that it is ready to accept data by setting t_tx_accept to ‘1’. t_tx_byte_en is set to 0b1111, which indicates that all four bytes of the interface contain valid data. The data in this Message Fragment is transferred to CPort 0 as indicated by t_tx_cportid. As t_tx_valid and t_tx_accept remain set to’1’, the Message Fragment continues to be transferred until t_tx_eof is set to ‘1’ in Cycle N. The data transfer in Cycle N contains only three valid bytes (Dn-2, Dn-1 and Dn) as indicated by 0b1110 on t_tx_byte_en. These three bytes are transferred on the most significant byte lines of t_tx_data. In this example, t_tx_eom is also set to ‘1’ in Cycle N, indicating that the Fragment is the last Fragment in the Message. In Cycle N+1, the transfer continues with a second Message Fragment for CPort 1 as indicated by t_tx_cportid. In this transfer, the UniPro stack uses t_tx_accept to delay the data transfer in Cycle N+2. A transmitter transfer can be delayed in this way when, for example, the core inserts a header symbol.

![Figure 144 — Transmitter Data Transfer Example for Multiplexed CPort Signal Interface](images/fig-144.png)

**Figure 144 — Transmitter Data Transfer Example for Multiplexed CPort Signal Interface**

