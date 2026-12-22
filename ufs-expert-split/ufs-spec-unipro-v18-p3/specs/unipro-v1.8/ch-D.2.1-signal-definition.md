---
spec: UniPro
spec_version: "v1.8"
section: "D.2.1"
title: "D.2.1 Signal Definition"
parent_sections: ["Annex D CPort Signal Interface (informative)", "D.2 Non-Multiplexed CPort Signal Interface"]
pdf_pages: "372-378"
printed_pages: "350-356"
has_tables: true
figures: ["149", "150"]
---

# D.2.1 Signal Definition

The non-multiplexed CPort signal interface, depicted in Figure 149, consists of four signal groups:
- Global, which includes the clock
- T_CO_DATA.req, which includes the short-header data transmission signals
- T_CO_DATA.ind, which includes the short-header data reception signals
- T_CO_FLOWCONTROL.req, which includes the flow-control transmission signals
All signals of the CPort signal interface are synchronous to the rising edge of t_clk.

![Figure 149 — Non-Multiplexed CPort Signal Interface Example](images/fig-149.png)

**Figure 149 — Non-Multiplexed CPort Signal Interface Example**

The T_CO_DATA.req, T_CO_DATA.ind and T_CO_FLOWCONTROL.req reflect the UniPro T_CO_SAP. The CPort signal interface shown is for single CPort. If more CPorts are needed, each additional CPort requires one physical signal interface. Some signal can be shared between separate CPort interfaces. They are marked as “global” signals. The shown configuration is based on particular design choices, which lead to this particular CPort signal interface design. Other choices are obviously possible. Moreover, signals can be added or removed as needed. There is no assumption on the amount of knowledge in the Application level. The Application can try to drive data to each CPort without the need to know the Segment size of the internal arbitration algorithm or how busy each CPort is. UniPro can handle all traffic using the t_tx_accept signal. (see Section D.2.2). A detailed description of all the CPort interface signals is shown in Table 109.


**Table 109 — Non-multiplexed CPort Interface Signal Definition**
| Signal Name | Driver | Description |
|---|---|---|
| Global Group |  |  |
| t_clk | Clock source | Main Clock All the signals of the CPort signal interface are synchronous to the rising edge of t_clk. |
| T_CO_DATA.req Group |  |  |
| t_tx_valid |  | Application Transmitter Valid When '1', this signal indicates that t_tx_cportid, t_tx_data, t_tx_byte_en and t_tx_eom are valid, and will remain valid, until they are accepted by the CPort by setting t_tx_accept to '1'. Data is transferred when t_tx_valid and t_tx_accept are both '1'. |
| t_tx_accept | CPort | Transmitter Accept When '1', this signal indicates that the CPort is ready to accept data. t_tx_accept is intended for byte level transmit control. The CPort may set t_tx_accept to ‘1’ before t_tx_valid is set to ‘1’. |
| t_tx_data[(8*N-1):0] |  | Application Transmitter Data This signal width is a multiple of 8, and is implementation-specific. The byte transmission order is t_tx_data[(8*N- 1):(8*N-8)] (MS byte), t_tx_data[(8*N-9):(8*N-16)], … t_tx_data[7:0] (LS byte). |
| t_tx_byte_en[(N-1):0] |  | Application Transmitter Byte Enable In the case of a multi-byte data interface, this signal contains one bit per data byte. The t_tx_byte_en[i] values of '1' and '0' indicate the presence and absence of valid data for the i-th byte (t_tx_data[(i*8+7):(i*8)]), respectively. The t_tx_byte_en bits for a Fragment shall be contiguous. Thus, in the last data transfer of a Fragment, the permissible values for t_tx_byte_en are only those values with adjacent valid bytes starting from the MS byte. For example with N = 4, the permissible t_tx_byte_en values are 0b1111, 0b1110, 0b1100 and 0b1000. The Application may defer termination of a Message transmitting an isolated End Of Message without the need to present payload at t_tx_data. In this case t_tx_eom is set to 0b1 and t_tx_byte_en is set to 0b0000. A Message carries no payload at all if such an isolated End Of Message transfer is directly preceded by another transfer with t_tx_eom set. |

352

| Signal Name | Driver | Description |
|---|---|---|
| t_tx_result[2:0] | CPort | Transmitter Result This is the CPort response to the Application’s T_CO_DATA.req. t_tx_result is valid one cycle after t_tx_valid was asserted. t_tx_result uses the values for L4CPortResultCode as shown Table 68. The following values are valid: 0: SUCCESS: The data was received by the CPort successfully 1: NO_CONNECTION: The given CPort number is not connected 2: CREDITS_EXCEEDED: The maximum number of Credits is exceeded 7: INVALID_FRAGMENT: The given Fragment is corrupted |
| t_tx_eof |  | Application Transmitter End Of Fragment When '1', this signal indicates that the last byte of the Fragment is sent on the t_tx_data lines. The least significant- enabled byte is the final byte of the Message Fragment. The current Fragment is finalized, and any new data to the same CPort starts a new Fragment. This signal can be used to control the size of Segments on the Link. |
| t_tx_eom |  | Application Transmitter End Of Message When '1', this signal indicates the end of the Message. The last Message byte is the least significant enabled byte transferred by t_tx_data. The last Message byte is either transferred in the same clock cycle as t_tx_eom or in a previous clock cycle with t_tx_eom = 0b0 followed by the transfer of t_tx_eom = 0b1 together with t_tx_byte_en = 0b0000). Setting t_tx_eom to '1' results in the EOM flag being set to '1' for the Segment containing the last Message byte. A Segment with the EOM flag set is also transmitted if the Message contains zero payload bytes. |
| T_CO_DATA.ind Group |  |  |
| t_rx_valid | CPort | Receiver Valid When '1', this signal indicates that t_rx_cportid, t_rx_data, t_rx_byte_en, and t_rx_eom are valid, and will remain valid, until they are accepted by the Application by setting t_rx_accept to '1'. The data is transferred when t_rx_valid and t_rx_accept are both '1'. |
| t_rx_accept |  | Application Receiver Accept When '1', this signal indicates that the Application is ready to accept data. The Application may set t_rx_accept to '1' before t_rx_valid is set to '1'. |
| t_rx_data[(8*N-1):0] | CPort | Receiver Data This signal width is a multiple of 8, and is implementation-specific. The byte transmission order is t_rx_data[(8*N- 1):(8*N-8)] (MS byte), t_rx_data[(8*N-9):(8*N-16)], … t_rx_data[7:0] (LS byte). |

353

| Signal Name | Driver | Description |
|---|---|---|
| t_rx_byte_en[(N-1):0] | CPort | Receiver Byte Enable In the case of a multi-byte data interface, this signal contains one bit per data byte. The t_rx_byte_en[i] values of '1' and '0' indicate the presence and absence of valid data for the i-th byte (t_rx_data[(i*8+7):(i*8)]), respectively. The t_rx_byte_en bits for a Fragment shall be contiguous. Thus, in the last data transfer of a Fragment, the permissible values for t_rx_byte_en are only those values with adjacent valid bytes starting from the MS byte. For example with N = 4, the permissible t_rx_byte_en values are 0b1111, 0b1110, 0b1100, and 0b1000. The value t_rx_byte_en = 0b0000 is only permissible when t_rx_eom is set. |
| t_rx_som | CPort | Receiver Start Of Message When '1', this signal informs the Application Layer that the MS byte of this access is the first byte of a new Message. |
| t_rx_eom | CPort | Receiver End Of Message When '1', this signal indicates that the last valid byte in t_rx_byte_en is the LS byte of the Fragment that is also the last valid byte of the Message. A Message containing no payload is indicated by t_rx_som and t_rx_eom both being set, and t_rx_byte_en = 0b0000. |
| t_rx_eof | CPort | Receiver End Of Fragment When ‘1’, this signal indicates reception of the last byte of a Message Fragment, which is the least significant enabled byte transferred by t_rx_data in the same clock cycle. Note: A Message Segment in L4 might be mapped to a single Message Fragment in the Application Layer. |
| t_rx_fragment_status[1:0] | CPort | Receiver Fragment Status This signal indicates whether the currently received Fragment is valid or corrupt due to Fragments being dropped in the CPort (by the CPort Safety Valve or Controlled Segment Dropping). t_rx_fragment_status uses the values for FragmentStatus as shown Table 68. The following values are valid:<br>0: FRAGMENT_CORRECT: The current Fragment transfer is correct<br>1: FRAGMENT_CORRUPT: The current Fragment transfer is corrupted as a CSD or CSV occurred after the start of current Fragment transfer<br>2: FRAGMENT_AFTER_GAP: The current Fragment transfer is correct but one or more Fragments were dropped due to a CSD or CSV before the start of current Fragment<br>3: FRAGMENT_CORRUPT_AFTER_GAP: The current Fragment is corrupted as a CSD or CSV occurred after the start of current Fragment transfer. In addition, one or more Fragments were dropped due to aCSD or CSV before the start of current Fragment. The signal is set to '0' or '2' at the start of current Fragment depending on whether the previous Fragment was correctly delivered or not. Once the signal changes from '0' to '1', it stays constant until t_rx_eof is set to '1'. Once the signal changes from a value '2' to '3', it stays constant until t_rx_eof is set to '1'. |

354

| Signal Name | Driver | Description |
|---|---|---|
| T_CO_FLOWCONTROL.req Group |  |  |
| t_fc_valid |  | Application Flow Control Valid When '1', this signal indicates that t_fc_credits is valid, and will remain valid, until it is accepted by the CPort by setting t_fc_accept to '1'. The data is transferred when t_fc_valid and t_fc_accept are both '1'. |
| t_fc_accept | CPort | Flow Control Accept When '1', this signal indicates that the CPort is ready to accept credits. The CPort may set t_fc_accept to '1' before t_fc_valid is set '1'. |
| t_fc_credits[F:0] |  | Application Flow Control Credits This signal indicates the number of credits for a CPort. The credits represent the free buffer space in bytes that became available from the last time t_fc_credits was asserted for the same CPort. The signal width, F + 1, is implementation-specific, and relates to the number of credits that can be issued at one time. When more credits than the t_fc_credits capacity needs to be transferred, the t_fc_credits signal must be asserted multiple times. |
| t_fc_credits_accepted[F:0] | CPort | Flow Control Credits Accepted This signal is valid one cycle after t_fc_credits was transferred, and indicates the number of credits accepted by the CPort. The credit transfer is correct when t_fc_credits_accepted is equal to t_fc_credits from the previous cycle (equivalent to the SUCCESS value of L4CPortResultCode of T_CO_FLOWCONTROL.cnf_L). The credit transfer is erroneous when t_fc_credits_accepted is less than t_fc_credits from the previous cycle (equivalent to the CREDITS_EXCEEDED value of L4CPortResultCode of T_CO_FLOWCONTROL.cnf_L). The width of the t_fc_credits_accepted signal is identical to the t_fc_credits signal width. |
| t_fc_result[2:0] | CPort | Flow Control Result This is the CPort response to the Application's T_CO_FLOWCONTROL.req. This result code is valid one cycle after the t_fc_valid and t_fc_accept were asserted. t_fc_result uses the values for L4CPortResultCode as shown Table 68. The following values are valid: 0: SUCCESS: The data was received by the CPort successfully 1: NO_CONNECTION: The given local CPort number is not connected 2: CREDITS_EXCEEDED: The given credits exceed the maximum number of allowed credits for the given local CPort number 4 to 7: Invalid values |

355
D.2.2

#### D.2.2 Timing Diagrams

This section illustrates the functionality of the non-multiplexed CPort signal interface with timing diagrams. Figure 150 shows an example of data flow to two different CPorts. In this case, two instances of the T_CO_SAP are used. All T_CO_DATA.req group signals are duplicated, with one set for each CPort. The UniPro stack has a dedicated buffer for each CPort, and can accept data from the Application simultaneously for both CPorts. From Cycle 3 the Application is ready to send data to CPort 1 on t_tx_data(1). The Application sets t_tx_valid(1) and t_tx_data(1). The UniPro stack in this example could have accepted data for CPort 1 during Cycle 1, if it set t_tx_accept(1) to ‘1’ at the start of the Cycle. On Cycle 3, both t_tx_valid(1) and t_tx_accept(1) are set to ‘1’, and data can be passed between the Application and CPort 1 until Cycle 9, when t_tx_eof(1) is set to ‘1’, indicating the end of the Fragment. The second interface, for CPort 2, sets t_tx_valid(2) to ‘1’ on Cycle 6, and transmits data to CPort(2) from Cycle 6 to Cycle 10 (as the CPort sets t_tx_accept(2) to ‘1’ on Cycle 6). Note that t_tx_accept(2) stops only the Fragment on t_tx_data(2) for one cycle.
Cycle 2 Cycle 4 Cycle 8 Cycle 1 Cycle 3 Cycle 5 Cycle 6 Cycle 7 Cycle 9 Cycle 10

![Figure 150 — Example of Data Transmitted Simultaneously From Two CPorts](images/fig-150.png)

**Figure 150 — Example of Data Transmitted Simultaneously From Two CPorts**

