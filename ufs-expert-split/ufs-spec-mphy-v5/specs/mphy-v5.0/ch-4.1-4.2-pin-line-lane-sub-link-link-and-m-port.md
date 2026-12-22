---
spec: M-PHY
spec_version: "v5.0"
section: "4.1-4.2"
title: "4.1 PIN, LINE, LANE, SUB-LINK, LINK, and M-PORT ... 4.2 LINE States"
parent_sections: ["4 Architecture and Operation"]
pdf_pages: "29-31"
printed_pages: "9-11"
has_tables: true
figures: ["1"]
---

# 4.1 PIN, LINE, LANE, SUB-LINK, LINK, and M-PORT

A LANE is a unidirectional, single-signal, physical transmission channel used to transport information from point A to point B. A LANE consists of an M-PHY transmit MODULE (M-TX), an M-PHY receive MODULE (M-RX), and a LINE, which is the point-to-point interconnect between the M-TX and M-RX. An M-TX or M-RX has only one differential electrical output or input LINE interface, respectively, which corresponds with two signaling PINs for each MODULE. The PINs are individually denoted as DP and DN, where DP is defined as the positive node of the differential signal. An optional prefix, TX or RX, can be used to indicate the M-TX or M-RX PINs, respectively. Specifications in this document are defined at the PINs of the M-TX and M-RX, and PINs-to-PINs through the LINE. Figure 1 illustrates the relationship between different parts of an M-PHY LINK.
|  |  |  |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |
| M-RX M-RX PIF |  | M-TX M-TX PIF M-PORT |
|  | PINs LINE RXDP TXDP RXDN TXDN PINs LANE |  |
|  |  |  |


![Figure 1 — M-PHY Lane Example](images/fig-1.png)

**Figure 1 — M-PHY Lane Example**

The LINE consists of two differentially-routed wires connecting the LINE interface PINs of the M-TX and M-RX. Typically, these wires are transmission lines. Guidelines for LINE characteristics are described in Section 6. For data transfer purposes, such a LINE might be considered as a black box with end-to-end signal transfer requirements defined at the PINs. An interface based on M-PHY technology shall contain at least one LANE in each direction. There are no symmetry requirements from an M-PHY perspective for the number of LANEs in each direction. All LANEs in the same direction within a LINK are denoted as a SUB-LINK. Two SUB-LINKs with opposite directions plus additional LANE management, which provides bidirectional data transport functionality agnostic to the actual LANE composition, is called a LINK. A set of M-TXs and M-RXs in a device that compose one interface port is denoted as an M-PORT. This document specifies LANEs and their individual parts including M-TX, M-RX, interconnect. Furthermore, this specification sets some boundary conditions for M-TX and M-RX inside a single M-PORT,
which puts some constraints for the usage of LANEs within SUB-LINKs. This document does not specify the LANE management function in order to allow maximum flexibility of LANE exploitation by protocols. Therefore, the composition of LANEs in the two SUB-LINKs and the specification of LANE management, which completes the LINK, is left to protocols applying M-PHY technology.

### 4.2 LINE States

M-PHY technology exploits only differential signaling. A LINE can show the following states:
- 
A positive differential voltage, driven by the M-TX, which is denoted by LINE state DIF-P
- 
A negative differential voltage, driven by the M-TX, which is denoted by LINE state DIF-N
- 
A weak zero differential voltage, maintained by M-RX, which is denoted by LINE state DIF-Z
- 
An unknown, floating LINE voltage, or no LINE drive, which is denoted by LINE state DIF-Q Table 1 list all possible LINE conditions with the resulting LINE state


**Table 1 — LINE Conditions and Resulting LINE States**
| Differential LINE Voltage | M-TX Output Impedance | M-RX Input Impedance | LINE State Set by | LINE State Name |
|---|---|---|---|---|
| Positive | Low | Any | M-TX | DIF-P |
| Negative | Low | Any | M-TX | DIF-N |
| Zero | High | Medium | M-RX | DIF-Z |
| Unknown or floating | High | High | None | DIF-Q |

For data transmission, only DIF-P and DIF-N are exploited. DIF-Z can only occur during power-up and power-saving states. The transition point between DIF-Z and DIF-N is defined by the squelch threshold level, which is positioned between the DIF-N and DIF-Z electrical LINE levels (Section 5.2.5).The transition point between DIF-P and DIF-N is defined at the zero crossing of the differential signal.
