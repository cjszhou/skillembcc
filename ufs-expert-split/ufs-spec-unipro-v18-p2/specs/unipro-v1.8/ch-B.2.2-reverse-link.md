---
spec: UniPro
spec_version: "v1.8"
section: "B.2.2"
title: "B.2.2 Reverse Link"
parent_sections: ["Annex B Data Link Layer (informative)", "B.2 Preemption Scenarios"]
pdf_pages: "350-354"
printed_pages: "328-332"
has_tables: true
figures: ["131", "132", "133", "134", "135", "136", "137", "138"]
---

# B.2.2 Reverse Link


| Upper Layer | DL |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |


Besides the forward Link use-case explained earlier, the reverse Link use case (see Figure 131) also benefits from the preemption. Without preemption the reverse traffic can block the forward Link by a significant factor compared to preemption case. Because an AFC Frame can only be sent after a current transmitted Frame is finalized and on the forward Link the Frame cannot be transmitted when the forward Link is waiting for an AFC Frame (no credits available or max outstanding acknowledgments (DL_TCxOutAckThreshold) are reached). With preemption the AFC Frame is transmitted immediately in consideration of the arbitration scheme and the IDLE time of the forward Link is reduced to a minimum if no higher priorities traffic is ongoing on the

| Upper Layer | DL |  |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  | Ack and Credits |
|  |  |  |
|  |  |  |
|  |  |  |


| DL | Upper Layer |
|---|---|
|  |  |
|  |  |
|  |  |
| AFC FSM |  |
|  |  |
|  |  |
|  |  |


![Figure 131 — Reverse Link Use-Case](images/fig-131.png)

**Figure 131 — Reverse Link Use-Case**

The behavior of the use-case is described here without preemption. Figure 132 shows that TC0 Frame is started on reverse Link just before the completion of the TC1 data on forward Link. The received TC1 data is consumed by the upper layer and the buffer is empty now. AFC1 Frame cannot be sent immediately as TC0 occupies the reverse Link. In Figure 133 the TC1 buffer at the receiver is empty and it is not yet communicated to the sender side. The sender has new TC1 data to send. It cannot be sent due to the undelivered AFC1 Frame from receiver side. This results in an IDLE state of the forward Link. After completion of TC0, the AFC1 Frame is transmitted on the reverse Link (see Figure 134). After the reception of the flow control the forward Link is able to transmit new TCx Data Frame on the forward Link.

| Upper Layer | DL |  |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  | Ack and Credits |
|  |  |  |
|  |  |  |
|  |  |  |


| DL | Upper Layer |
|---|---|
|  |  |
|  |  |
|  |  |
| AFC FSM |  |
|  |  |
|  |  |
|  |  |


![Figure 132 — Reverse Link Use-Case Without Preemption – AFC1 is Blocked](images/fig-132.png)

**Figure 132 — Reverse Link Use-Case Without Preemption – AFC1 is Blocked**


| Upper Layer | DL |  |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  | Ack and Credits |
|  |  |  |
|  |  |  |
|  |  |  |


| DL | Upper Layer |
|---|---|
|  |  |
|  |  |
|  |  |
| AFC FSM |  |
|  |  |
|  |  |
|  |  |


![Figure 133 — Reverse Link Use-Case Without Preemption – TC1 Data is Blocked](images/fig-133.png)

**Figure 133 — Reverse Link Use-Case Without Preemption – TC1 Data is Blocked**


|  |
|---|
|  |
| Ack and Credits |
|  |
|  |


![Figure 134 — Reverse Link Use-Case Without Preemption – AFC1 Transmission](images/fig-134.png)

**Figure 134 — Reverse Link Use-Case Without Preemption – AFC1 Transmission**

With preemption the behavior is different. As the AFC1 is higher priority than the TC0, the AFC1 preempts immediately the ongoing TC0 transmission (see Figure 135). The sender can serve TC1 Data Frame transmission after the AFC1 is received (see Figure 136). The preempted Frame is continued after the AFC Frame transmission is finalized (see Figure 137). IDLE time of the forward Link is reduced to a minimum.

| Upper Layer | DL Credits |  |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  | Ack and |
|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |


|  |
|---|
|  |
| AFC FSM |
|  |
|  |
|  |


![Figure 135 — Reverse Link Use-Case With Preemption – AFC1 Transmission](images/fig-135.png)

**Figure 135 — Reverse Link Use-Case With Preemption – AFC1 Transmission**


| Upper Layer | DL |  |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  | Ack and Credits |
|  |  |  |
|  |  |  |
|  |  |  |


| DL | Upper Layer |
|---|---|
|  |  |
|  |  |
|  |  |
| AFC FSM |  |
|  |  |
|  |  |
|  |  |


![Figure 136 — Reverse Link Use-Case With Preemption – AFC1 Reception](images/fig-136.png)

**Figure 136 — Reverse Link Use-Case With Preemption – AFC1 Reception**


| Upper Layer | DL |  |
|---|---|---|
|  |  |  |
|  |  |  |
|  |  |  |
|  |  | Ack and Credits |
|  |  |  |
|  |  |  |
|  |  |  |


| DL | Upper Layer |
|---|---|
|  |  |
|  |  |
|  |  |
| AFC FSM |  |
|  |  |
|  |  |
|  |  |


![Figure 137 — Reverse Link Use-Case with Preemption – End of Preemption](images/fig-137.png)

**Figure 137 — Reverse Link Use-Case with Preemption – End of Preemption**

B.3

### B.3 CCITT CRC-16 Example

An illustrative example of the CCITT CRC-16 is given in Figure 138. The example shows a TC0 Frame with ASCII characters ‘1’ through ‘9’, ‘A’, ‘B’ and ‘C’.

| 16 | 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | ESC_DL |  |  |  |  |  |  |  | SOF |  |  | TC=TC0 |  | Reserved |  |  |
| 0 | L3s=1 | DestDeviceID_Enc = 2 |  |  |  |  |  |  | L4s=1 | DestCPortID_Enc = 1 |  |  |  |  | FCT=0 | ECM=0 |
| 0 | ‘1’ (0x31) |  |  |  |  |  |  |  | ‘2’ (0x32) |  |  |  |  |  |  |  |
| 0 | ‘3’ (0x33) |  |  |  |  |  |  |  | ‘4’ (0x34) |  |  |  |  |  |  |  |
| 0 | ‘5’ (0x35) |  |  |  |  |  |  |  | ‘6’ (0x36) |  |  |  |  |  |  |  |
| 0 | ‘7’ (0x37) |  |  |  |  |  |  |  | ‘8’ (0x38) |  |  |  |  |  |  |  |
| 0 | ‘9’ (0x39) |  |  |  |  |  |  |  | ‘A’ (0x41) |  |  |  |  |  |  |  |
| 0 | ‘B’ (0x42) |  |  |  |  |  |  |  | ‘C’ (0x43) |  |  |  |  |  |  |  |
| 1 | ESC_DL |  |  |  |  |  |  |  | EOF_EVEN |  |  | Frame Seq. Number=0x0A |  |  |  |  |
| 0 | CCITT CRC-16 = 0x4A20 |  |  |  |  |  |  |  |  |  |  |  |  |  |  |  |


![Figure 138 — CCITT CRC Example](images/fig-138.png)

**Figure 138 — CCITT CRC Example**

