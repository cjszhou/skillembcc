---
spec: UniPro
spec_version: "v1.8"
section: "6.6.7"
title: "6.6.7 Flow Control"
parent_sections: ["6 Data Link Layer (L2)", "6.6 Protocol Features"]
pdf_pages: "188-194"
printed_pages: "166-172"
has_tables: true
figures: ["67", "68"]
---

# 6.6.7 Flow Control

The Data Link Layer utilizes a dedicated credit flow control scheme per Traffic Class. The transmitter shall keep track of the amount of free logical buffer space in the receiver. This allows the transmitter to start a Data Frame of a Traffic Class if the peer receiver has free logical buffer space for this TC for the complete Frame. The credits are used only for Data Frame payload and padding byte and shall not be used for transmitting SOF, EOF_EVEN, EOF_ODD, COF and CRC symbols, and Control Frames. The credit flow control scheme used in DL Layer requires that the DL transmitter shall keep track of the space available in the peer RX logical buffer per Traffic Class (logical buffer to store Frames). The system is based on registers that represent the total number of credits that have been available since boot up/reset. This amount of credits is then compared to the total amount of credit used since power-up or reset to determine if a Frame shall or shall not be transmitted. Note that the number of credits received is often pessimistic. It is delayed in time and often does not reflect the actual amount of credit available at the receiver, but a slightly older version of this number. This creates a conservative view of the space available. This ‘error’ may actually impact system performance, as data may be held in the transmitter when space exists in the receiver. However, it will always be robust, as this error only understates the space available and never overstates it. Credits are self-healing. That is, if a credit Frame is dropped due to either CRC checksum failure of AFC Frame or AFC Frame is not detected, it will be corrected by the transmission of a next, or new, more up-to-date AFC Frame. This works because the credits represent the total number of credits since boot time. During the boot procedure, each side exchanges, for each Traffic Class, AFC Frames with CReq set to ‘1’ and a Credit Value field equal to the size of their receiving logical buffer in credit units (see Section 6.7). Each node shall maintain, for each TC, the following register values:
- R; Stores the number of credits received
- U; Stores the total number of credits used
- S; Stores the total number of credits sent
- A; Stores the total number of credits available
- Part_U; Stores the number of partial credits of U
- Part_A; Stores the number of partial credits of A
The transmitter part of a node handles the registers R and U, whereas the receiver block of a node handles the registers S and A. The initial values of R, U, and S are 0. A is initialized to the size of the receiving logical
buffer in credit units (DL_CreditUnitSize). If the logical buffer size is not an integer multiple of the credit unit size then the available logical buffer space to be specified shall be rounded down to the nearest integer multiple of credit unit size, e.g., if the logical buffer size is 1000 bytes, then A shall be set to 31. The size of credit registers R, S, U and A shall be the same as the credit value size of an AFC Frame (see Figure 60), which is 8-bits, whereas the granularity of their representation is one credit unit size. Note that the 8-bit R, U, S, A registers actually contain the number of total credits received, used, sent or available, respectively, modulo 256. Overflow of the 8-bit registers shall be ignored. When a node receives an error-free AFC Frame for a Traffic Class, the value received in credit value field of the AFC Frame shall replace the value of R. When an L2 transmitter sends payload or padding bytes to the L1.5 layer, the node shall increment U by the number of whole credit units sent, i.e. the integer quotient of the number of bytes sent divided by DL_CreditUnitSize. The node shall internally track the number of partial credits sent, i.e. data sent to the other end which is less than DL_CreditUnitSize bytes, in Part_U. One partial credit represents one byte. Whenever the sum of partial credits sent in Part_U exceeds DL_CreditUnitSize bytes, U shall be incremented by one and Part_U shall be decremented by DL_CreditUnitSize, i.e. the Part_U value is replaced by the number of partial credits sent modulo DL_CreditUnitSize. The partial credit sum shall be less than one credit unit size at any time. The payload bytes fetched by the upper layer from the DL Layer and the padding bytes discarded by the DL Layer represent the logical buffer empty space created in the DL Layer receiver's logical buffer. The DL Layer shall increment A by the integer quotient of the newly created logical buffer empty space in bytes divided by DL_CreditUnitSize. The remainder of the division shall be accumulated in bytes as partial credits in Part_A. Whenever the sum of partial credits in Part_A exceeds DL_CreditUnitSize bytes, A shall be incremented by one and Part_A shall be decremented by DL_CreditUnitSize. The AFC sending node shall set the AFC credit value field with the contents of A when an AFC Frame is sent. At the same time, the value of S shall be replaced by the value of A. For the original transmission of a Data Frame, a node is allowed to send at most the number of bytes given by Equation 1. Equation 1: [((R + 2DL_CreditValSizeBits – U) mod 2DL_CreditValSizeBits) × DL_CreditUnitSize – Part_U] bytes where, DL_CreditValSizeBits is the number of bits used to represent Credit Value field in AFC Frame and DL_CreditUnitSize is the size of one credit unit in bytes. Note, the term ‘(R + 2DL_CreditValSizeBits – U) mod 2DL_CreditValSizeBits’ addresses wrap-around issues, and avoids negative numbers in the result. In the case of the original transmission of a Data Frame that belongs to a given TC, the DL Layer shall not start transmission if the size of the Frame payload, including the padding byte, is larger than the value given by Equation 1. For each transmitted Frame, its associated credit value shall be counted only once in the U and Part_U credit registers, independent of the number of times the Frame is retransmitted. Since credits were consumed during the original transmission of a Data Frame that belongs to a given TC, the DL Layer shall not check for credits in case of a retransmission of the Data Frame. That is, the DL Layer transmits a Data Frame that is part of a retransmission, even if the Frame payload including the padding byte is larger than the value given by Equation 1. A node shall transmit an AFC Frame due to flow control when the following condition occurs: [(A + 2DL_CreditValSizeBits – S) mod 2DL_CreditValSizeBits] > DL_AFCxCreditThreshold
where, x represents the Traffic Class number, 0 or 1, A and S belong to the same Traffic Class as DL_AFCxCreditThreshold. If DL transmitter has a Data Frame to send and fewer credits than DL_TCxTXFCThreshold, it shall send an AFCx Frame with CReq bit set to ’1’ after expiration of FCx_PROTECTION_TIMER to request the peer DL Layer to send flow control information. The following formula is used to compare the number of credits available to DL_TCxTXFCThreshold: [((R + 2DL_CreditValSizeBits – U) mod 2DL_CreditValSizeBits) × DL_CreditUnitSize – Part_U] < DL_TCxTXFCThreshold × DL_CreditUnitSize The FCx_PROTECTION_TIMER is used for protecting against loss of credits due to the loss of the AFCx Frame. The timeout value of FCx_PROTECTION_TIMER is denoted as DL_FCxProtectionTimeOutVal. FCx_PROTECTION_TIMER shall be reset when at least one of the following conditions is valid:
- With the expiration of FCx_PROTECTION_TIMER
- With the reception of an error-free AFCx Frame
FCx_PROTECTION_TIMER shall run when at least one of the following conditions is valid:
- The TCx of the peer node is present (see Section 6.7), TX of a TCx has less credits than
DL_TCxTXFCThreshold and data to send
- The Data Link Layer is in the initialization phase, and no AFCx Frame was received for TCx
The FCx_PROTECTION_TIMER shall be stopped when all of the above run conditions are not satisfied or if the DL Layer is waiting for PA_INIT.cnf_L as a result of a request for PHY (re-)initialization (PA_INIT.req). After sending an AFCx Frame with CReq bit set to ‘1’, if the FCx_PROTECTION_TIMER expires without receiving the AFCx Frame, then PA_INIT.req shall be triggered and NAC transmission shall be enabled. After receiving PA_INIT.cnf_L with PAReverseLinkInitialized set to FALSE, a NAC Frame with the RReq bit set to ‘1’ shall be transmitted before the transmission of an AFCx Frame with CReq bit set to ‘1’. After receiving PA_INIT.cnf_L with PAReverseLinkInitialized set to TRUE, a NAC Frame with the RReq bit set to ‘0’ shall be transmitted before the transmission of an AFCx Frame with CReq bit set to ‘1’. Note: The priority of the AFCx Frame is raised when responding to an AFCx Frame with CReq bit set to ‘1’. See Section 6.6.4. More details are given in Section 6.6.8.2. All AFC Frame transmission rules are explained in Section 6.6.9. Table 44 provides an example of the changes in the various credit-tracking registers after boot up. In the example, the receiver’s initial credit value, e.g. for TC0, is given by DL_TC0RxInitCreditVal which is assumed to be sixteen, and the DL_AFCxCreditThreshold is set to fourteen. The local node transmits AFC0 Frames to the peer node, and the peer node transmits Data Frames of TC0 to the local node. Figure 67 illustrates the same example as Table 44 using a Message Sequence Chart. Figure 68 depicts the difference between R and U credits at peer node TX. The graph shows the variation of (R – U) credits during data transmission and AFC Frame reception.


**Table 44 — Example of Flow Control Register Changes after Boot Up**
| Time | Comments / Event | Local Node |  |  |  |  |  | Peer Node |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  | RX |  |  | TX |  |  | RX |  |  | TX |  |  |
|  |  | Avail (A) | Partial Credits of A | Sent (S) | Rcvd (R) | Used (U) | Partial Credits of U | Avail (A) | Partial Credits of A | Sent (S) | Rcvd (R) | Used (U) | Partial Credits of U |
| T0 | Init | 16 | 0 | 0 | 0 | 0 | 0 | 16 | 0 | 0 | 0 | 0 | 0 |
| T1 | Local node sends an AFC Frame with a value of 16 | 16 | 0 | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 0 | 0 | 0 |
| T2 | Peer node receives the AFC Frame and updates its value | 16 | 0 | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 0 | 0 |
| T3 | Peer node sends 256 bytes | 16 | 0 | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 8 | 0 |
| T4 | Local node receives 256 bytes | 16 | 0 | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 8 | 0 |
| T5 | Local node L3 reads 256 bytes Local node could send an AFC Frame but in this example, it is considered that it must wait for 15 new available credits, i.e. it must read 480 bytes | 24 | 0 | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 8 | 0 |
| T6 | Peer node sends 218 bytes | 24 | 0 | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 14 | 26 |
| T7 | Local node receives 218 bytes | 24 | 0 | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 14 | 26 |
| T8 | Local node reads 212 bytes | 30 | 20 | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 14 | 26 |
| T9 | Peer node sends 32 bytes | 30 | 20 | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 15 | 26 |
|  | T10 Local node receives 32 bytes | 30 | 20 | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 15 | 26 |
| T11 | Local node reads 38 bytes. Local node can send an AFC Frame now | 31 | 26 | 16 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 15 | 26 |
| T12 | Local node sends an AFC Frame with a value of 31 (adding 15 credits = 480 bytes) | 31 | 26 | 31 | 0 | 0 | 0 | 16 | 0 | 0 | 16 | 15 | 26 |

169

| Time | Comments / Event | Local Node |  |  |  |  |  | Peer Node |  |  |  |  |  |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  | RX |  |  | TX |  |  | RX |  |  | TX |  |  |
|  |  | Avail (A) | Partial Credits of A | Sent (S) | Rcvd (R) | Used (U) | Partial Credits of U | Avail (A) | Partial Credits of A | Sent (S) | Rcvd (R) | Used (U) | Partial Credits of U |
|  | T13 Peer node receives the AFC Frame | 31 | 26 | 31 | 0 | 0 | 0 | 16 | 0 | 0 | 31 | 15 | 26 |
|  | T14 Peer node sends 6 bytes | 31 | 26 | 31 | 0 | 0 | 0 | 16 | 0 | 0 | 31 | 16 | 0 |
|  | T15 Local node receives 6 bytes | 31 | 26 | 31 | 0 | 0 | 0 | 16 | 0 | 0 | 31 | 16 | 0 |
|  | T16 Local node reads 6 bytes | 32 | 0 | 31 | 0 | 0 | 0 | 16 | 0 | 0 | 31 | 16 | 0 |
| … | … | … | … | … | … | … | … | … | … | … | … | … | … |

170

| R=0 | U=0 | PU=0 |  | A=16 | PA=0 | S=0 |  |  |  | R=0 | U=0 | PU=0 |  | A=16 | PA=0 | S=0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|  |  |  |  |  |  |  |  |  |  |  |  |  | A=16 PA=0 S=16 |  |  |  |
|  |  |  | AFC |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | TC0 0#31 CV16 |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  | AFC |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  | TC0 0#31 |  |  |  |  |  |  |  |  |  |
|  |  |  | CRC |  |  |  | CV16 |  | R=16 U=0 PU=0 R=16 U=8 PU=0 R=16 U=14 PU=26 R=16 U=15 PU=26 |  |  |  | Local upper layer reads 256 bytes (8 credits) from buffer A=24 PA=0 S=16 Local upper layer reads 212 bytes (6 credits + 20 bytes) from buffer A=30 PA=20 S=16 Local upper layer reads 38 bytes (1 credit + 6 bytes) from buffer A=31 PA=26 S=16 |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  | CRC |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | SOF |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | TC0 #0 256 |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | SOF |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | TC0 #0 256 |  |  |  |
|  |  |  |  |  |  |  |  | EOF |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | CRC |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | EOF |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | CRC |  |  |  |
|  |  |  |  |  |  |  |  | SOF |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | TC0 #1 218 |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | SOF |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | TC0 #1 218 |  |  |  |
|  |  |  |  |  |  |  |  | EOF |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | CRC |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | EOF |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | CRC |  |  |  |
|  |  |  |  |  |  |  |  | SOF |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | TC0 #2 32 |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | SOF |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | TC0 #2 32 |  |  |  |
|  |  |  |  |  |  |  |  | EOF |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | CRC |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | EOF |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | CRC |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | AFC |  |  |  |  |  |  |  |  |  | A=31 PA=26 S=31 |  |  |  |
|  |  |  | TC0 0#2 CV31 |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  | AFC |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  | TC0 0#2 |  |  |  |  |  |  |  |  |  |
|  |  |  | CRC |  |  |  | CV31 |  | R=31 U=15 PU=26 R=31 U=16 PU=0 |  |  |  | Local upper layer reads 6 bytes from buffer |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  | CRC |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | SOF |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | TC0 #3 6 |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | SOF |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | TC0 #3 6 |  |  |  |
|  |  |  |  |  |  |  |  | EOF |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  | CRC |  |  |  |  |  |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | EOF |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  | CRC |  |  |  |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  | A=32 | PA=0 | S=31 |
|  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 67 — Message Sequence Chart for Flow Control Register Changes After Boot Up](images/fig-67.png)

**Figure 67 — Message Sequence Chart for Flow Control Register Changes After Boot Up**

Example
Time Time

![Figure 68 — Variation of Credits During Data Transmission Example](images/fig-68.png)

**Figure 68 — Variation of Credits During Data Transmission Example**

The padding byte, if it is used in a Data Frame at transmitter side, shall consume a partial credit (partial credits of U). At the receiver the padding byte shall be discarded and available partial credits (partial credits of A) incremented by one. An alternative way to handle credits during retransmission is known as the roll-back credit method. Using the roll-back credit method, in the case of retransmission, the number of credits of all Frames to be replayed is evaluated, and the total amount is decremented from the U and Part_U credit registers. In this case, the DL Layer shall not transmit a Data Frame that belongs to a given TC if the size of the Frame payload, including the padding byte, is larger than the value given by Equation 1. The U and Part_U credit registers shall be updated according to the number of credits consumed during retransmission.
