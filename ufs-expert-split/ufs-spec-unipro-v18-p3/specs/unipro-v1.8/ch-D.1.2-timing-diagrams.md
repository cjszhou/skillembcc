---
spec: UniPro
spec_version: "v1.8"
section: "D.1.2"
title: "D.1.2 Timing Diagrams"
parent_sections: ["Annex D CPort Signal Interface (informative)", "D.1 Multiplexed CPort Signal Interface"]
pdf_pages: "368-372"
printed_pages: "346-350"
has_tables: false
figures: ["144", "145", "146", "147", "148"]
---

# D.1.2 Timing Diagrams

This section illustrates the functionality of the multiplexed CPort signal interface with timing diagrams. An example of a Message Fragment transfer from the Application to the UniPro stack is shown in Figure 144. The UniPro stack indicates that it is ready to accept data by setting t_tx_accept to ‘1’. t_tx_byte_en is set to 0b1111, which indicates that all four bytes of the interface contain valid data. The data in this Message Fragment is transferred to CPort 0 as indicated by t_tx_cportid. As t_tx_valid and t_tx_accept remain set to’1’, the Message Fragment continues to be transferred until t_tx_eof is set to ‘1’ in Cycle N. The data transfer in Cycle N contains only three valid bytes (Dn-2, Dn-1 and Dn) as indicated by 0b1110 on t_tx_byte_en. These three bytes are transferred on the most significant byte lines of t_tx_data. In this example, t_tx_eom is also set to ‘1’ in Cycle N, indicating that the Fragment is the last Fragment in the Message. In Cycle N+1, the transfer continues with a second Message Fragment for CPort 1 as indicated by t_tx_cportid. In this transfer, the UniPro stack uses t_tx_accept to delay the data transfer in Cycle N+2. A transmitter transfer can be delayed in this way when, for example, the core inserts a header symbol.

![Figure 144 — Transmitter Data Transfer Example for Multiplexed CPort Signal Interface](images/fig-144.png)

**Figure 144 — Transmitter Data Transfer Example for Multiplexed CPort Signal Interface**

An example of a Message transferred as multiple Message Fragments from an Application to the UniPro stack is shown in Figure 145. This example shows a Message being transferred as two Message Fragments. Hence, the second Message Fragment is the last Fragment of the Message.
(Last Message Fragment)

![Figure 145 — Transmission of a Message as Multiple Fragments](images/fig-145.png)

**Figure 145 — Transmission of a Message as Multiple Fragments**

Upon transmitting the last word of the first Message Fragment, the Application asserts t_tx_eof to indicate the end of Fragment (Cycle f(last)). Upon transmitting the second (last) Message Fragment the Application asserts both t_tx_eof and t_tx_eom to indicate end of Fragment, as well as end of Message transmission (Cycle m(last)). Note that t_tx_byte_en is set to 0b1111 throughout the first Message Fragment transmission; it can take other values (see Table 108) only at the final cycle of the last Message Fragment transmission (Cycle m(last)). Other than the aforementioned signal behavior, all signal behavior remains the same as described in Figure 144.
A receiver data transfer is shown in Figure 146, first on CPort 0 (Cycle 1 through Cycle N), then CPort 1 (Cycle N+1 onwards) as indicated by t_rx_cportid. The data is transferred when both t_rx_valid and t_rx_accept are '1'. Thus, data is transferred in all cycles, except Cycle 2. In Cycle N, the end of Fragment is indicated by setting t_rx_eof to '1'. In Cycle N, only the two most significant bytes of t_rx_data are enabled, as indicated by 0b1100 on t_rx_byte_en. FRAGMENT_CORRECT on t_rx_fragment_status indicates that the Fragment was correctly received. In Cycle N+1, the transfer continues with a second Message Fragment to CPort 1, as indicated by t_tx_cportid. In Cycle N+2 of this Message, t_rx_fragment_status has a value of FRAGMENT_CORRUPT, indicating that the data transfer was corrupted due to a CSD or CSV.

![Figure 146 — Receiver Data Transfer Example](images/fig-146.png)

**Figure 146 — Receiver Data Transfer Example**

A flow control credit transfer is shown in Figure 147. The first flow control credit C0 is made available by the Application to CPort 0 on Cycle 1 by setting t_fc_valid to ‘1’. The credit is accepted in Cycle 2 by setting t_fc_accept to ‘1’. As a result, in the following Cycle, the UniPro stack indicates that the credits have been correctly processed by setting t_fc_credits_accepted to the same credit value, C0, as the value of transferred credits, and by setting t_fc_result to SUCCESS. In Cycle 3 and Cycle 4, t_fc_valid is ‘0’, which indicates t_fc_credits does not contain meaningful value. As shown in Cycle 4, the UniPro stack can set the t_fc_accept to ‘1’ indicating it can accept a new credit value even if credit is not available. In Cycle 5 and Cycle 6, new credit values C1 and C2 are transferred for CPort 1 and CPort 2, respectively. The credits are acknowledged by t_fc_credits_accepted on Cycle after the credit transfer, in Cycle 6 and Cycle 7, respectively. The user of a CPort might transfer credits on t_fc_credits, while the UniPro stack acknowledges the credits from the previous Cycle on t_fc_credits_accepted, as shown in Cycle 6.

![Figure 147 — Flow Control Credit Transfer Example](images/fig-147.png)

**Figure 147 — Flow Control Credit Transfer Example**

D.2

### D.2 Non-Multiplexed CPort Signal Interface

A CPort signal interface supporting internal arbitration is in Figure 148. Internal arbitration is Segment based. This version of the CPort signal interface is dedicated to a single CPort. If more CPorts are needed, more CPort signal interface instances are used. Some of the signals can, however, be shared among many instances of the CPort signal interface.

![Figure 148 — Top Level Non-multiplexed CPort Signal Interface Diagram](images/fig-148.png)

**Figure 148 — Top Level Non-multiplexed CPort Signal Interface Diagram**

D.2.1

#### D.2.1 Signal Definition

The non-multiplexed CPort signal interface, depicted in Figure 149, consists of four signal groups:
- Global, which includes the clock
- T_CO_DATA.req, which includes the short-header data transmission signals
- T_CO_DATA.ind, which includes the short-header data reception signals
- T_CO_FLOWCONTROL.req, which includes the flow-control transmission signals
All signals of the CPort signal interface are synchronous to the rising edge of t_clk.
