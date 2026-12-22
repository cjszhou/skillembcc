---
spec: UniPro
spec_version: "v1.8"
section: "7.1-7.6"
title: "7.1 Network Layer Service Functionality and Features ... 7.6 N_TCx_SAP"
parent_sections: ["7 Network Layer (L3)"]
pdf_pages: "209-213"
printed_pages: "187-191"
has_tables: false
figures: ["74", "75", "76"]
---

# 7.1 Network Layer Service Functionality and Features

The Network Layer shall provide the following features and services to provide for the transfer of user-data between Network Service Users.
- Addressing
- Packet Composition and Packet Decomposition
- Packet format recognition
- Error handling
- Support for at least one Traffic Class
- Long Header trap to enable L3 and L4 extensions to future versions of UniPro
The Network Layer shall not limit the user-data with regard to its content and its representation.

### 7.2 Network Layer Addressing

This section defines the abstract syntax and semantics of the Network address. Although the current version of UniPro only provides limited capabilities in the Network Layer, a DeviceID concept is provided for

![Figure 74 — N_SAPs, Network Address and DeviceID](images/fig-74.png)

**Figure 74 — N_SAPs, Network Address and DeviceID**

In general a Network address, defined as DeviceID, identifies one Network Layer SAP group (N_TCx_SAP) (refer to Figure 74). By means of the used entity, namely TC0 or TC1, and addressed by the Network Service User, e.g. Transport Layer – L4, the DeviceID identifies uniquely any individual Network Layer SAP, i.e. N_TC0_SAP or N_TC1_SAP. The uniqueness of DeviceIDs within a UniPro Network shall be ensured. The DeviceID, uniquely identifying a specific Device, is a 7-bit value, ranging from 0 to N_MaxDeviceID (see Table 65), which is the highest possible DeviceID supported in the current version of UniPro.

### 7.3 Data Communication Between Devices

Data is passed between the Network Layer and its users in Network Service Data Units (N_SDUs) qualified by certain parameters via SAPs by means of Service Primitives, defined later on. An N_SDU is the only unit, which can be exchanged between Network Service Users. The transport is performed by means of Network Protocol Data Units (N_PDUs), which are also referred to as Packets. Every single Packet is transmitted independently from each other Packet. Packets shall only be exchanged between SAPs belonging to the same Traffic Class as depicted in Figure 75. In addition, N_SDUs may be discarded upon any occurrence of certain conditions, e.g. unsupported header type, specified in Section 7.9.4. The order of Packets shall not be changed and Packets shall not be duplicated during transmission. The maximum size of a Packet depends on the N_MaxPacketSize value defined in Table 65. The maximum size of user-data is limited by the Network Layer Maximum Transfer Unit (N_MTU) size, also defined in Table 65. These values represent the largest sizes defined for the protocol. A UniPro stack may support a smaller user-data size than N_MTU. The maximum transmit payload size per Packet for TC0 supported by a UniPro stack is held in T_TC0TxMaxSDUSize. Similarly, T_TC1TxMaxSDUSize holds the maximum transmit payload size per Packet for TC1. The values of N_TC0TxMaxSDUSize and N_TC1TxMaxSDUSize shall not exceed (DL_TC0TxMaxSDUSize – N_MaxHdrSize) and (DL_TC1TxMaxSDUSize – N_MaxHdrSize),

![Figure 75 — Network Layer Data Transfer Using Different Traffic Classes](images/fig-75.png)

**Figure 75 — Network Layer Data Transfer Using Different Traffic Classes**


### 7.4 Services Assumed From the Data Link Layer

The Data Link Layer provides its services to the Network Layer via DL_TCx_SAP. The DL_TCx_SAP is defined in Section 6.3. The Network Layer requires the following services and properties provided by the Data Link Layer:
- Reliable data transmission
- In-order delivery of data belonging to the same TC
Data transmission and reception by means of Packets are supported by the exchange of parameters and indications between the Network Layer and the Data Link Layer. These parameters and indications allow the Network Layer to control and be informed of the data transmission and reception. The Network Layer inherits characteristics from the underlying Data Link Layer services as shown in Figure

![Figure 76 — Relationship of Network Service Characteristics and Underlying Services](images/fig-76.png)

**Figure 76 — Relationship of Network Service Characteristics and Underlying Services**

In order to support the given characteristics and to keep them independent, the Network Layer model consists of two identical TCx entities. Note, although there are two separate entities TC0 and TC1 drawn, this does not imply any implementation choice.

### 7.5 Limitations and Compatibility Issues

As already specified, the Network Layer’s responsibility is to provide the transport of Packets from the transmitting resource through the Network to the receiving resource, i.e. routing Packets based on logical Device identifiers, namely DeviceID. In the current version of UniPro only point-to-point Links are supported, that means no routing and switching is necessary and therefore these Network Layer-specific features and protocols are not specified here. To ensure interoperability between the different versions of UniPro, the Network Layer services supported by the current version of UniPro are targeted to be a sub-set of any forthcoming UniPro Network Layer services.

### 7.6 N_TCx_SAP

The N_TCx_SAP provides the services for basic data transmission. At the sending side, data is passed via the N_TCx_SAP in N_SDUs to the Network Layer to transfer it to the peer Network Layer. At the recipient side, the Network Layer delivers received data in N_SDUs to the upper layer. The Traffic Class identification is done based on the used SAP. The N_TCx_SAP shall support the transmission of user-supplied data between users, which shall not be modified and shall not be re-ordered by the provider. The user may transmit any integral number of bytes greater than zero up to the N_MTU.
