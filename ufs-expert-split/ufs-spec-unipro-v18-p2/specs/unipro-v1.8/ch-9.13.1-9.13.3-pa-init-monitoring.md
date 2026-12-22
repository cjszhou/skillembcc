---
spec: UniPro
spec_version: "v1.8"
section: "9.13.1-9.13.3"
title: "9.13.1 PA_INIT Monitoring ... 9.13.3 Outbound Link Monitoring"
parent_sections: ["9 Device Management Entity (DME)", "9.13 Quality of Service Monitoring"]
pdf_pages: "322-324"
printed_pages: "300-302"
has_tables: false
figures: ["109"]
---

# 9.13.1 PA_INIT Monitoring

The number of PA_INIT.req or PA_INIT.ind [as notified by DL_LM_ERROR.ind(PA_INIT)] is measured against the sum of received valid PHY symbols (as notified by PA_LM_RX_SYMBOL_CNT.ind, plus transmitted PHY symbols notified by PA_LM_TX_SYMBOL_CNT.ind and counted by the TXRX QoS counter).

#### 9.13.2 Inbound Link Monitoring

The Link quality is measured by comparing the number of received valid PHY symbols (as notified by PA_LM_RX_SYMBOL_CNT.ind and counted by the RX QoS counter) with the number of detected DL Layer CRC errors [from DL_LM_ERROR.ind(CRC_ERROR)]. PACP frames are not factored into this error count, as PACP errors are already counted and can be monitored in the PA Layer.

![Figure 109 — DME_QoS.ind Generation for Inbound Link Monitoring](images/fig-109.png)

**Figure 109 — DME_QoS.ind Generation for Inbound Link Monitoring**


#### 9.13.3 Outbound Link Monitoring

Link quality is measured by comparing the number of transmitted PHY symbols (as notified by PA_LM_TX_SYMBOL_CNT.ind and counted by the TX QoS counter) with the number of received NAC errors [as notified by DL_LM_ERROR.ind(NAC_RECEIVED)]. The number of received L2 NAC errors is related in first approximation to the number of packet reception errors at the peer. PACP frames are not factored into this error count.
