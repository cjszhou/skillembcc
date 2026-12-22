---
spec: UniPro
spec_version: "v1.8"
section: "4.9.1-4.9.2"
title: "4.9.1 L3 Packets ... 4.9.2 L3 Devices and DeviceIDs"
parent_sections: ["4 Architecture Overview (informative)", "4.9 Network Layer (L3)"]
pdf_pages: "48-49"
printed_pages: "26-27"
has_tables: true
figures: ["10"]
---

# 4.9.1 L3 Packets

The Network Layer introduces a new PDU known as a Packet. When a Packet is passed down to L2, the Packet is encapsulated between an L2 header and an L2 trailer to form a single L2 Frame (see Figure 10). There are two types of Packets, Long Header Packets, which will be defined in a future UniPro Specification, and Short Header Packets.

##### 4.9.1.1 Short Header Packets

Most Packets on a UniPro Network are typically Short Header Packets. These Packets consist of a one byte Short Header followed by L3 payload bytes (see Figure 7). This header byte contains a 7-bit destination
| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | SOF |  |  | TC |  | Reserved |  |  |
| 0 | L3s=1 | DestDeviceID_Enc |  |  |  |  |  |  | L3 payload |  |  |  |  |  |  |  |
| 0 | L3 payload |  |  |  |  |  |  |  | L3 payload |  |  |  |  |  |  |  |
| 0 | L3 payload |  |  |  |  |  |  |  | L3 payload |  |  |  |  |  |  |  |
| 1 | ESC_DL |  |  |  |  |  |  |  | EOF_EVEN |  |  | Frame Seq. Number |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 10 — Example Short Header Packet Encapsulated within an L2 Data Frame](images/fig-10.png)

**Figure 10 — Example Short Header Packet Encapsulated within an L2 Data Frame**


##### 4.9.1.2 Long Header Packets

A future UniPro Specification will include support for Long Header Packets (L3s=0). Layer 3 provides a Long Header trap to allow software extensions to support certain future UniPro mechanisms. This Long Header trap feature allows Packets where the L3s=0 to be passed to a software entity (not covered by the
UniPro Specification). It also allows software to provide the entire payload of the L2 Data Frame. This feature is intended to allow Devices that support the UniPro v1.8 Specification to handle Packets with long headers via a software change only. This software entity is also known as the Network Layer extension.

#### 4.9.2 L3 Devices and DeviceIDs

UniPro supports Networks of up to 128 Devices. Because Device identifiers (DeviceIDs) need to be unique within a Network they are either assigned at design time or when the Network is initialized. Note that a Device is not necessarily a physical component: a single integrated circuit can contain multiple individually addressable Devices interconnected by a Network Switch. Similarly a multi-die package may at the package level have a single off-chip UniPro Link, but may be addressable as multiple Devices.
