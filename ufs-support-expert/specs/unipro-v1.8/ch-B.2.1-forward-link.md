---
spec: UniPro
spec_version: "v1.8"
section: "B.2.1"
title: "B.2.1 Forward Link"
parent_sections: ["Annex B Data Link Layer (informative)", "B.2 Preemption Scenarios"]
pdf_pages: "349-350"
printed_pages: "327-328"
has_tables: true
figures: ["127", "128", "129", "130", "131"]
---

# B.2.1 Forward Link

Figure 127 explains the forward Link use-case. The TC0 is requested to transmit a bulk of data. Just after the TC0 Frame started on the Link a small Message, i.e. high priority request like IRQ, is requested to send over TC1. Figure 128 shows the further behavior of the Link without preemption. The transmission of the IRQ Message is delayed until the TC0 Frame is finalized. Figure 129 and Figure 130 show the behavior of the Link with preemption. Figure 129 shows that the IRQ Message preempts TC0 Frame transmission as it has a higher priority. After the IRQ Message is finalized the

| Upper Layer | DL |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |


| DL | Upper Layer |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |


![Figure 127 — Forward Link Use-Case](images/fig-127.png)

**Figure 127 — Forward Link Use-Case**


| Upper Layer | DL |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |


| DL | Upper Layer |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |


![Figure 128 — Forward Link Use-Case Without Preemption](images/fig-128.png)

**Figure 128 — Forward Link Use-Case Without Preemption**


| Upper Layer | DL |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |


| DL | Upper Layer |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |


![Figure 129 — Forward Link Use-Case with Preemption – Start of Preemption](images/fig-129.png)

**Figure 129 — Forward Link Use-Case with Preemption – Start of Preemption**


| Upper Layer | DL |
|---|---|
|  |  |
|  |  |
|  |  |
|  |  |
|  |  |



![Figure 130 — Forward Link Use-Case with Preemption – End of Preemption](images/fig-130.png)

**Figure 130 — Forward Link Use-Case with Preemption – End of Preemption**

B.2.2

#### B.2.2 Reverse Link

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

