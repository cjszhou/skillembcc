---
spec: UniPro
spec_version: "v1.8"
section: "5.6.1-5.6.2"
title: "5.6.1 UniPro Link Management ... 5.6.2 Lane Distribution and Merging"
parent_sections: ["5 PHY Adapter Layer (L1.5)", "5.6 Protocol Features"]
pdf_pages: "83-86"
printed_pages: "61-64"
has_tables: true
figures: ["21", "22", "23", "24"]
---

# 5.6.1 UniPro Link Management

An available Lane is a Lane that is implemented in the PHY. A Lane can be either connected or unconnected, depending of the interconnection between the local PHY and the peer PHY. The connection state is automatically discovered during the Link Startup Sequence. An active Lane is used for data transfers while an inactive or unused Lane is not. The number of active Lanes is set by PA_ActiveTxDataLanes and PA_ActiveRxDataLanes.

##### 5.6.1.1 Power Modes

UniPro defines six Power Modes that are abstracted from the Power Modes provided by the underlying PHY. Each of the UniPro Power Modes Fast_Mode, Slow_Mode, Hibernate_Mode and Off_Mode map to exactly one UniPro Power State. Each of the UniPro Power Modes Fast_AutoMode and Slow_AutoMode map to two UniPro Power States, which can be switched autonomously. UniPro supports up to four PHY Data Lanes per direction in all modes. Unused Lanes shall be kept in HIBERNATE_STATE. Unconnected Lanes shall be kept in OFF_STATE.
Table 12 summarizes the different UniPro Power Modes, their properties and their mapping to UniPro Power States.


**Table 12 — UniPro Power Modes**
| Power Mode | Description | UniPro Power State |
|---|---|---|
| Fast_Mode | The Fast_Mode is capable of the highest data transmission rate of all Power Modes. The Link is always ready to send and receive data while providing a well-defined latency, which is the lowest of any UniPro Power Modes. The actual data rate per Data Lane in the Fast_Mode is PHY-specific. | FAST_STATE |
| Slow_Mode | The Slow_Mode is also capable of transmitting data. It should be less than, or equal to, the data rate in Fast_Mode and consume less, or equal, power. The provided latency is well- defined but might be higher than in the Fast_Mode. The actual data rate in the Slow_Mode is PHY-specific. | SLOW_STATE |
| FastAuto_Mode | The FastAuto_Mode allows the UniPro stack to autonomously switch between the FAST_STATE and the SLEEP_STATE, depending whether or not the DL Layer has data to send. By switching between states, the FastAuto_Mode might save power compared to the Fast_Mode, but at the cost of a possibly less well-defined latency. UniPro does not dictate a certain method for the autonomous switching. In any case, aPA Layer shall be able to transmit DL Layer data when in FastAuto_Mode. | FAST_STATE, SLEEP_STATE |
| SlowAuto_Mode | The SlowAuto_Mode allows the UniPro stack to autonomously switch between the SLOW_STATE and the SLEEP_STATE, depending on whether or not the DL Layer has data to send. By switching between states, the SlowAuto_Mode might save power compared to the Slow_Mode, but at the cost of a possibly less well-defined latency. UniPro does not dictate a certain method for the autonomous switching. In case a UniPro stack does not provide any method for autonomous switching, its SlowAuto_Mode shall be strictly mapped to the SLOW_STATE. In any case, a PA Layer shall be able to transmit DL Layer data when in SlowAuto_Mode. | SLOW_STATE, SLEEP_STATE |
| Hibernate_Mode | The Hibernate_Mode is a low Power Mode in which no data transmission is possible. There may be a long latency returning from this mode to one of the other modes. The Hibernate_Mode should consume less power than any of the other modes in this table, except Off_Mode. | HIBERNATE_STATE |
| Off_Mode | The Off_Mode prepares for the removal of power. When a Device is ready to have its power removed it enters the OFF_STATE. | OFF_STATE |

A UniPro Power Mode is assigned per Link direction, thus the Power Mode of the forward Link may be different from the Power Mode of the reverse Link. Note that all active Lanes per direction shall have the same power configuration. In M-PHY, a UniPro stack is able to set the Power Mode of its forward and reverse Links via the Link Configuration Procedure described in Section 5.7.12.

#### 5.6.2 Lane Distribution and Merging

UniPro allows transmitting data over multiple PHY Data Lanes, when the bandwidth of a single Lane is not sufficient. The PHY Adapter Layer distributes the transmitted data over multiple PHY Data Lanes on the sending side and merges the data again on the receiving side. Figure 21 shows the single Data Lane case. In terms of Lane distribution this is the trivial case; the PHY Adapter Protocol Data Units (PA_PDUs) shall be delivered in order over the only existing PHY Data Lane (PHY Data Lane 0). In the following figures, PA_PDU #0 is the earliest generated PDU. When multiple Lanes are used, PA symbols shall be transmitted in order, starting from Lane 0 through Lane (PA_ActiveTxDataLanes - 1). Similarly, PA symbols shall be received in order starting from Lane 0 through Lane (PA_ActiveRxDataLanes - 1). When a single Lane is used, Lane 0 shall be used to transmit and receive PA symbols. Note that a L2 Frame may begin from any active Lane N given that Lanes 0 through Lane N-1 contain data and the Lane distribution order is followed.

![Figure 21 — PHY Adapter PDU Ordering in a Single Lane Configuration](images/fig-21.png)

**Figure 21 — PHY Adapter PDU Ordering in a Single Lane Configuration**

Figure 22 defines the PHY Adapter Layer PDU ordering for two Data Lanes. The diagram shows that the PDU #0 and PDU #1 are transferred simultaneously on the two Data Lanes.

![Figure 22 — PHY Adapter PDU Ordering in a Dual Lane Configuration](images/fig-22.png)

**Figure 22 — PHY Adapter PDU Ordering in a Dual Lane Configuration**

Figure 23 defines the PDU ordering for a three Data Lane configuration. Here, the PDU #0, PDU #1 and PDU #2 are transferred simultaneously on the three Data Lanes.

![Figure 23 — PHY Adapter PDU Ordering in a Three Lane Configuration](images/fig-23.png)

**Figure 23 — PHY Adapter PDU Ordering in a Three Lane Configuration**

The PDU ordering for a four Data Lane configuration is depicted in Figure 24. Here, the PDU #0, PDU #1, PDU #2 and PDU #3 are transferred simultaneously on the four Data Lanes.

![Figure 24 — PHY Adapter PDU Ordering in a Four Lane Configuration](images/fig-24.png)

**Figure 24 — PHY Adapter PDU Ordering in a Four Lane Configuration**

The described Lane distribution scheme is independent of the actual PHY type. The mapping of PHY Adapter PDUs to PHY bits is defined in Section 5.7.3.
