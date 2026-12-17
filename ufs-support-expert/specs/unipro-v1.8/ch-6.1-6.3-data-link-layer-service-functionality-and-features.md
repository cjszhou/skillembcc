---
spec: UniPro
spec_version: "v1.8"
section: "6.1-6.3"
title: "6.1 Data Link Layer Service Functionality and Features ... 6.3 DL_TCx_SAP"
parent_sections: ["6 Data Link Layer (L2)"]
pdf_pages: "159-160"
printed_pages: "137-138"
has_tables: false
figures: []
---

# 6.1 Data Link Layer Service Functionality and Features

The DL Layer provides services to assure the transparent and reliable transfer of user-data between DL Service Users. The way in which the supporting communication resources are utilized to achieve this transfer is invisible to the DL Service Users. The DL Layer provides following key features. Key features for transmit direction:
- Frame composition
- Optional Frame preemption
- Triggering of PHY initialization
- Flow control
- Support for up to two Traffic Classes by priority-based arbitration, Traffic Class 0 shall always be
present
- CRC generation
- Retransmission of a Frame in case of errors
Key features for receive direction:
- Frame decomposition
- Capability to receive preempted Frames
- Generation of flow control credit information
- Support for two Traffic Classes reception
- CRC verification
- Detection of various errors and autonomous reaction to them
- Autonomous acknowledgment of all unacknowledged Frames

### 6.2 Services Assumed from PHY Adapter Layer

The DL Layer assumes following services from PHY Adapter Layer to fulfill its services to DL Service User:
- Sending and receiving a control symbol
- Sending and receiving a data symbol
- PHY initialization

### 6.3 DL_TCx_SAP

Services to a DL Service User are provided via the DL_TCx_SAP. Each Traffic Class uses a dedicated Service Access Point (SAP) for transferring data. The two defined SAPs are DL_TC0_SAP and DL_TC1_SAP. The Traffic Class identification is performed based on the used SAP. At the sending side, data is passed via the DL_TCx_SAP in DL_SDUs to the DL Layer to transfer it to a peer DL Layer. At the recipient side, the DL Layer delivers received data in DL_SDUs to the upper layer.
