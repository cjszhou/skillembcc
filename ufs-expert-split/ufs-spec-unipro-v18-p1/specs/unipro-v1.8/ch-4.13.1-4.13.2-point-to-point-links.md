---
spec: UniPro
spec_version: "v1.8"
section: "4.13.1-4.13.2"
title: "4.13.1 Point-to-Point Links ... 4.13.2 UniPro Networks"
parent_sections: ["4 Architecture Overview (informative)", "4.13 Supported Topologies"]
pdf_pages: "52-55"
printed_pages: "30-33"
has_tables: false
figures: ["12", "13"]
---

# 4.13.1 Point-to-Point Links

At the physical level, UniPro only supports point-to-point Links between pairs of Devices as these support the required high data rates. As shown in Figure 12, a Device such as a host processor can use a UniPro Link to connect to multiple other Devices. However, the UniPro Links are independent and do not work together to form a Network as, in this example, because there is no provision in UniPro to route data from one Link to another. In the figure, this means that Device D cannot communicate with Device C using only UniPro protocols.

![Figure 12 — Point-to-Point Configuration Example](images/fig-12.png)

**Figure 12 — Point-to-Point Configuration Example**


#### 4.13.2 UniPro Networks

For more complex systems, particularly those requiring a true Network, a Switch can be added to route data between the Devices. The Switch is not covered by this version of UniPro, but is relevant to understand the overall architecture. Networked topologies might be desirable to reduce the cabling in systems where the components are located in physically separate chambers such as in a mobile flip-phone. In the example shown in Figure 13, two independent Links connect Device A to other Devices in the system. While Device B can only communicate using UniPro protocols with Device A, Device D can communicate directly with Device A, Device C and Device E. Note that Figure 13 essentially shows two independent Networks. One Network consists of the Link between Devices A and B. The other Network consists of the Links connecting Devices A, C, D, E, and the intermediate Switch. Any communication between these two Networks is outside the scope of this document. A Device on one Network, e.g. Device B, may have the same DeviceID as a Device on the other Network, e.g. Device D. Figure 13 shows the Switch as a logically separate component for clarity. Although Switches can be implemented as discrete components on separate integrated circuits, they may alternatively be integrated onto the same die as Devices to avoid increasing the component count. Since the PHY Layer is designed for off- chip communication, the connection between a Switch and a Device on the same die might likely avoid using a high-speed serial PHY Layer, and might instead use, for example, a parallel CMOS interface.

![Figure 13 — UniPro Network Configuration Example](images/fig-13.png)

**Figure 13 — UniPro Network Configuration Example**

