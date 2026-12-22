---
spec: UniPro
spec_version: "v1.8"
section: "4.8.1-4.8.2"
title: "4.8.1 L2 Data Frames ... 4.8.2 L2 Control Frames"
parent_sections: ["4 Architecture Overview (informative)", "4.8 Data Link Layer (L2)"]
pdf_pages: "46-47"
printed_pages: "24-25"
has_tables: true
figures: ["6", "7", "8", "9"]
---

# 4.8.1 L2 Data Frames

The Data Link Layer clusters the 17-bit PA_PDU symbols into Data Frames. See Figure 6. Every Data Frame consists of a 1-symbol header, a payload of up to 144 symbols and a 2-symbol trailer including a checksum
| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | SOF |  |  | TC |  | Reserved |  |  |
| 0 | L2 payload |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | L2 payload |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | L2 payload |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 1 | ESC_DL |  |  |  |  |  |  |  | EOF_EVEN |  |  | Frame Seq. Number |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 6 — Example Data Frame with an Even Number of Payload Bytes](images/fig-6.png)

**Figure 6 — Example Data Frame with an Even Number of Payload Bytes**

Payloads with an odd number of bytes are extended with an extra padding byte at the end of the L2 payload

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | SOF |  |  | TC |  | Reserved |  |  |
| 0 | L2 payload |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | L2 payload |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |
| 0 | L2 payload |  |  |  |  |  |  |  | Padding Byte = 0x00 |  |  |  |  |  |  |  |
| 1 | ESC_DL |  |  |  |  |  |  |  | EOF_ODD |  |  | Frame Seq. Number |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 7 — Example Data Frame with an Odd Number of Payload Bytes](images/fig-7.png)

**Figure 7 — Example Data Frame with an Odd Number of Payload Bytes**


#### 4.8.2 L2 Control Frames

Several types of Control Frames are also used to allow L2 to talk to its peer L2, to enable L2 flow control and to handle transmission errors. Unlike Data Frames, Control Frames do not contain Application data. These Control Frames are known as AFC (for Acknowledgment and L2 Flow Control) and NAC (for signaling errors and triggering retransmission) Frames and can be identified using bits [7:5] in the first symbol of the L2 header. See Figure 8 and Figure 9.

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | AFC |  |  | TC |  | CReq | Reserved |  |
| 0 | Frame Seq. Number |  |  |  |  | Reserved |  |  | Credit Value |  |  |  |  |  |  |  |
| 0 | CCITT CRC-16 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 8 — AFC Frame Structure](images/fig-8.png)

**Figure 8 — AFC Frame Structure**

AFC Frames are generally encountered as a result of Data Frame transmission: as Data Frames are sent, the receiver of the Data Frames will send AFC Frames back to the peer transmitter to acknowledge correct receipt (the Frame Sequence Number field) and to inform the transmitter about available L2 buffer space (the Credit

![Figure 9 — NAC Control Frame Structure](images/fig-9.png)

**Figure 9 — NAC Control Frame Structure**

NAC Frames are sent back to the transmitter after certain L2 error conditions are detected by the receiver. In contrast, a stream of AFC Frames generally indicates that things are going well.
