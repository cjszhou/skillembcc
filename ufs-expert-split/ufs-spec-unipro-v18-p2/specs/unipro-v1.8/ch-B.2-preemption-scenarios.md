---
spec: UniPro
spec_version: "v1.8"
section: "B.2"
title: "B.2 Preemption Scenarios"
parent_sections: ["Annex B Data Link Layer (informative)"]
pdf_pages: "349-349"
printed_pages: "327-327"
has_tables: true
figures: ["127", "128", "129"]
---

# B.2 Preemption Scenarios

B.2.1

#### B.2.1 Forward Link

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

