---
spec: UniPro
spec_version: "v1.8"
section: "D.2.2"
title: "D.2.2 Timing Diagrams"
parent_sections: ["Annex D CPort Signal Interface (informative)", "D.2 Non-Multiplexed CPort Signal Interface"]
pdf_pages: "378-381"
printed_pages: "356-359"
has_tables: false
figures: ["150", "151"]
---

# D.2.2 Timing Diagrams

This section illustrates the functionality of the non-multiplexed CPort signal interface with timing diagrams. Figure 150 shows an example of data flow to two different CPorts. In this case, two instances of the T_CO_SAP are used. All T_CO_DATA.req group signals are duplicated, with one set for each CPort. The UniPro stack has a dedicated buffer for each CPort, and can accept data from the Application simultaneously for both CPorts. From Cycle 3 the Application is ready to send data to CPort 1 on t_tx_data(1). The Application sets t_tx_valid(1) and t_tx_data(1). The UniPro stack in this example could have accepted data for CPort 1 during Cycle 1, if it set t_tx_accept(1) to ‘1’ at the start of the Cycle. On Cycle 3, both t_tx_valid(1) and t_tx_accept(1) are set to ‘1’, and data can be passed between the Application and CPort 1 until Cycle 9, when t_tx_eof(1) is set to ‘1’, indicating the end of the Fragment. The second interface, for CPort 2, sets t_tx_valid(2) to ‘1’ on Cycle 6, and transmits data to CPort(2) from Cycle 6 to Cycle 10 (as the CPort sets t_tx_accept(2) to ‘1’ on Cycle 6). Note that t_tx_accept(2) stops only the Fragment on t_tx_data(2) for one cycle.
Cycle 2 Cycle 4 Cycle 8 Cycle 1 Cycle 3 Cycle 5 Cycle 6 Cycle 7 Cycle 9 Cycle 10

![Figure 150 — Example of Data Transmitted Simultaneously From Two CPorts](images/fig-150.png)

**Figure 150 — Example of Data Transmitted Simultaneously From Two CPorts**

Figure 151 shows an example of a data flow to two different CPorts. The Application sets t_tx_valid(1) to ‘1’ on Cycle 1 and t_tx_valid(2) to ‘1’ on Cycle 2, to start sending data on t_tx_data(1) and t_tx_data(2) from Cycle 1 and Cycle 2, respectively. In this case, the UniPro stack can accept data for one CPort at a time. To control data flow, the UniPro stack can set only one t_tx_accept signal to ‘1’ at a time; the remaining t_tx_accept signal is set to ‘0’. At Cycle 3 t_tx_accept(2) is set to ‘1’ until the end of t_tx_data(2), t_tx_eof(2) Fragment (Cycle 6). At that time t_tx_accept(2) is set to ‘0’ and t_tx_accept(1) is set to ‘1’ to allow data transfer for t_tx_data(1).
Cycle 2 Cycle 4 Cycle 8 Cycle 1 Cycle 3 Cycle 5 Cycle 6 Cycle 7 Cycle 9 Cycle 10

![Figure 151 — Example of Data Transmitted from One CPort at a Time](images/fig-151.png)

**Figure 151 — Example of Data Transmitted from One CPort at a Time**

For T_CO_DATA.ind and T_CO_FLOWCONTROL.req interfaces example, refer to Figure 146 and Figure 147. These interfaces do not depend on the method of arbitration.
This page intentionally left blank.
