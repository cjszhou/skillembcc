# UniPro — 图表结构化描述（分片 1/3：ufs-spec-unipro-v18-p1）

> 拆分说明：本文件仅包含本分片所含图片对应的图表描述（94/151 张）；其他图表位于同规范的其他分片 Skill。

本文件把 PDF 中的图（矢量图/位图）转成可检索的结构化文本。图片本身对文本检索不可见，
状态机、时序图、流程图里的知识只有落到这里才进入语料。

**生成方式**：每条描述由「图题 + 图框内的印刷文字（PDF 文本层按阅读顺序提取）+ 所属章节」
程序化合成。图内文字是逐字转录、无损的；但**箭头方向、分支条件、时序先后无法从文本层
取得**，因此每条都标注 `未校对`，其转换/流向语义在 `ufs-support-expert` 中只会作为
【推断】/【待确认】输出，除非正文有对应的状态转换表或时序表印证（有表以表为准）。


## Figure 1 — Scope of the UniPro Specification

- 图号: Figure 1
- 类型: 框图
- 所属章节: 1.1-1.2
- 图片: images/fig-1.png
- PDF 页: 23
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | references are to the UniPro layering scheme unless otherwise indicated. |
| 2 | Application-specific Protocols |
| 3 | Scope of UniPro Specificaton |
| 4 | Device Management Entity |
| 5 | Transport (L4) |
| 6 | Network (L3) |
| 7 | (DME) |
| 8 | Data Link (L2) |
| 9 | PHY Adapter (L1.5) |
| 10 | PHY (L1) |
| 11 | Medium |



## Figure 2 — Comparison of UniPro and OSI/RM Layers

- 图号: Figure 2
- 类型: 框图
- 所属章节: 4.1-4.3
- 图片: images/fig-2.png
- PDF 页: 36
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | unless explicitly stated otherwise. |
| 2 | Application (L7) |
| 3 | Application-specific Protocols |
| 4 | Presentation (L6) |
| 5 | (LA) |
| 6 | Session (L5) |
| 7 | Device Management Entity |
| 8 | Transport (L4) |
| 9 | Network (L3) |
| 10 | Scope of UniPro |
| 11 | (DME) |
| 12 | Data Link (L2) |
| 13 | PHY Adapter (L1.5) |
| 14 | Physical (L1) |
| 15 | M-PHY (L1) |
| 16 | Medium |
| 17 | OSI Reference Model |
| 18 | UniPro |



## Figure 3 — Simplified Model of a Single UniPro Link Connecting Two Devices

- 图号: Figure 3
- 类型: 结构图
- 所属章节: 4.3.1-4.3.3
- 图片: images/fig-3.png
- PDF 页: 37
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Data Flow Through the Stack |
| 2 | Device A |
| 3 | Device B |
| 4 | Application-specific Protocols |
| 5 | Messages (A_PDU) |
| 6 | (LA) |
| 7 | DME |
| 8 | T_SAP |
| 9 | SAP |
| 10 | T_LM |
| 11 | Transport (L4) |
| 12 | Segments (T_PDU) |
| 13 | Transport (L4) |
| 14 | T_LM |
| 15 | Device Management Entity |
| 16 | SAP |
| 17 | Device Management Entity |
| 18 | N_SAP |
| 19 | N_LM |
| 20 | Network (L3) |
| 21 | Packets (N_PDU) |
| 22 | Network (L3) |
| 23 | N_LM |
| 24 | SAP |
| 25 | (DME) |
| 26 | DL_SAP |
| 27 | DL_LM |
| 28 | Data Link (L2) |
| 29 | Frames (DL_PDU) |
| 30 | Data Link (L2) |
| 31 | SAP |
| 32 | PA_SAP |
| 33 | PA_LM |
| 34 | PHY Adapter (L1.5) |
| 35 | Symbols (PA_PDU) |
| 36 | PHY Adapter (L1.5) |
| 37 | SAP |
| 38 | PHY_SAP |
| 39 | PHY (L1) |
| 40 | PHY-encoded Symbols |
| 41 | PHY (L1) |
| 42 | Medium |



## Figure 4 — 17-bit PHY Adapter Layer Symbol Example

- 图号: Figure 4
- 类型: 结构图
- 所属章节: 4.7.1-4.7.4
- 图片: images/fig-4.png
- PDF 页: 44
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | interface, L1.5 uses 17-bit symbols. See Figure 4. |
| 2 | L1.5 payload |
| 3 | L1.5 payload |



## Figure 5 — PACP Frame Structure

- 图号: Figure 5
- 类型: 结构图
- 所属章节: 4.7.1-4.7.4
- 图片: images/fig-5.png
- PDF 页: 44
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | other end of the Link. This requires the exchange of messages known as PACP frames (see Figure 5). |
| 2 | ESC_PA |
| 3 | EscParam_PA=PACP_BEGIN |
| 4 | PACP_FunctionID |
| 5 | Parameters |
| 6 | ... |
| 7 | CCITT CRC-16 |



## Figure 6 — Example Data Frame with an Even Number of Payload Bytes

- 图号: Figure 6
- 类型: 结构图
- 所属章节: 4.8.1-4.8.2
- 图片: images/fig-6.png
- PDF 页: 46
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | (a 16-bit CRC). |
| 2 | ESC_DL |
| 3 | SOF |
| 4 | TC |
| 5 | Reserved |
| 6 | L2 payload |
| 7 | L2 payload |
| 8 | L2 payload |
| 9 | ESC_DL |
| 10 | EOF_EVEN |
| 11 | Frame Seq. Number |
| 12 | CCITT CRC-16 |



## Figure 7 — Example Data Frame with an Odd Number of Payload Bytes

- 图号: Figure 7
- 类型: 结构图
- 所属章节: 4.8.1-4.8.2
- 图片: images/fig-7.png
- PDF 页: 46
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | area. The presence of the padding byte is flagged in the Frame’s trailer. See Figure 7. |
| 2 | ESC_DL |
| 3 | SOF |
| 4 | TC |
| 5 | Reserved |
| 6 | L2 payload |
| 7 | L2 payload |
| 8 | L2 payload |
| 9 | Padding Byte = 0x00 |
| 10 | ESC_DL |
| 11 | EOF_ODD |
| 12 | Frame Seq. Number |
| 13 | CCITT CRC-16 |



## Figure 8 — AFC Frame Structure

- 图号: Figure 8
- 类型: 结构图
- 所属章节: 4.8.1-4.8.2
- 图片: images/fig-8.png
- PDF 页: 47
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | ESC_DL |
| 2 | AFC |
| 3 | TC |
| 4 | CReq |
| 5 | Reserved |
| 6 | Frame Seq. Number |
| 7 | Reserved |
| 8 | Credit Value |
| 9 | CCITT CRC-16 |



## Figure 9 — NAC Control Frame Structure

- 图号: Figure 9
- 类型: 结构图
- 所属章节: 4.8.1-4.8.2
- 图片: images/fig-9.png
- PDF 页: 47
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Value field). |
| 2 | ESC_DL |
| 3 | NAC |
| 4 | Reserved |
| 5 | RReq |
| 6 | CCITT CRC-16 |



## Figure 10 — Example Short Header Packet Encapsulated within an L2 Data Frame

- 图号: Figure 10
- 类型: 结构图
- 所属章节: 4.9.1-4.9.2
- 图片: images/fig-10.png
- PDF 页: 48
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | address to enable Packet routing. |
| 2 | ESC_DL |
| 3 | SOF |
| 4 | TC |
| 5 | Reserved |
| 6 | DestDeviceID_Enc |
| 7 | L3 payload |
| 8 | L3s=1 |
| 9 | L3 payload |
| 10 | L3 payload |
| 11 | ESC_DL |
| 12 | EOF_EVEN |
| 13 | Frame Seq. Number |
| 14 | CCITT CRC-16 |



## Figure 11 — Example of a Short Header Segment in a Short Header Packet in an L2 Frame

- 图号: Figure 11
- 类型: 结构图
- 所属章节: 4.10.1-4.10.5
- 图片: images/fig-11.png
- PDF 页: 50
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | ESC_DL |
| 2 | SOF |
| 3 | TC |
| 4 | Reserved |
| 5 | DestDeviceID_Enc |
| 6 | DestCPortID_Enc |
| 7 | FCT EOM |
| 8 | L3s=1 |
| 9 | L4s=1 |
| 10 | L4 Payload |
| 11 | L4 Payload |
| 12 | ESC_DL |
| 13 | EOF_EVEN |
| 14 | Frame Seq. Number |
| 15 | CCITT CRC-16 |



## Figure 12 — Point-to-Point Configuration Example

- 图号: Figure 12
- 类型: 结构图
- 所属章节: 4.13.1-4.13.2
- 图片: images/fig-12.png
- PDF 页: 53
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Display |
| 2 | Module #1 |
| 3 | Camera |
| 4 | Display |
| 5 | Non-UniPro |
| 6 | Host Processor |
| 7 | Sensor |
| 8 | Processor |
| 9 | Unidirectional |
| 10 | (Device A) |
| 11 | (Device D) |
| 12 | (Device C) |
| 13 | Link |
| 14 | Display |
| 15 | UniPro |
| 16 | Bidirectional |
| 17 | Module #2 |
| 18 | Link |
| 19 | UniPro |
| 20 | Bidirectional |
| 21 | Link |
| 22 | Cellular |
| 23 | RF PHY |
| 24 | MODEM |
| 25 | (Device B) |
| 26 | Non-UniPro |
| 27 | Bidirectional |
| 28 | Link |



## Figure 13 — UniPro Network Configuration Example

- 图号: Figure 13
- 类型: 结构图
- 所属章节: 4.13.1-4.13.2
- 图片: images/fig-13.png
- PDF 页: 54
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | UniPro |
| 2 | Bidirectional |
| 3 | Link |
| 4 | Display |
| 5 | Module #1 |
| 6 | (Device E) |
| 7 | Display |
| 8 | Switch |
| 9 | Non-UniPro |
| 10 | Host Processor |
| 11 | Processor |
| 12 | Unidirectional |
| 13 | (Device A) |
| 14 | (Device C) |
| 15 | Link |
| 16 | Display |
| 17 | UniPro |
| 18 | Module #2 |
| 19 | Bidirectional |
| 20 | Link |
| 21 | Cellular |
| 22 | RF PHY |
| 23 | MODEM |
| 24 | Camera |
| 25 | (Device B) |
| 26 | Sensor |
| 27 | (Device D) |
| 28 | Non-UniPro |
| 29 | Bidirectional |
| 30 | Link |



## Figure 14 — PHY Adapter Layer SAP Model

- 图号: Figure 14
- 类型: 结构图
- 所属章节: 5
- 图片: images/fig-14.png
- PDF 页: 55
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | (PA_LM_SAP) is provided to the Device Management Entity (DME) for configuration and control purposes. |
| 2 | Data Link Layer (L2) |
| 3 | Device |
| 4 | Management |
| 5 | PA_SAP |
| 6 | Entity |
| 7 | Management Plane |
| 8 | Data Plane |
| 9 | (DME) |
| 10 | PA_LM |
| 11 | SAP |
| 12 | PA_LM Entity |
| 13 | PHY Adapter Layer Entity |
| 14 | PA_ |
| 15 | MIB |
| 16 | PHY Adapter Layer (L1.5) |
| 17 | PHY |
| 18 | SAP |
| 19 | PHY |
| 20 | Lane 0 |
| 21 | Lane 1 |
| 22 | Lane 2 |
| 23 | Lane 3 |
| 24 | Optional Data Lanes |



## Figure 15 — Data PA_PDU

- 图号: Figure 15
- 类型: 框图
- 所属章节: 5.5.1-5.5.2
- 图片: images/fig-15.png
- PDF 页: 82
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | This PDU has the structure shown in Figure 15. |
| 2 | Data |



## Figure 16 — Escaped Data PA_PDU

- 图号: Figure 16
- 类型: 框图
- 所属章节: 5.5.1-5.5.2
- 图片: images/fig-16.png
- PDF 页: 82
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Figure 16 shows the general structure of this PDU. |
| 2 | EscType |
| 3 | EscParam |



## Figure 17 — DL Escaped Data PA_PDU

- 图号: Figure 17
- 类型: 框图
- 所属章节: 5.5.1-5.5.2
- 图片: images/fig-17.png
- PDF 页: 82
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | structure of a DL Escaped Data PA_PDU. |
| 2 | ESC_DL |
| 3 | EscParam_DL |



## Figure 18 — DL Escaped Data PA_PDU with EscType = ESC_DL

- 图号: Figure 18
- 类型: 框图
- 所属章节: 5.5.1-5.5.2
- 图片: images/fig-18.png
- PDF 页: 83
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | layer, which is described in Section 5.7.3. |
| 2 | EscParam_DL |



## Figure 19 — PA Escaped Data PA_PDU

- 图号: Figure 19
- 类型: 框图
- 所属章节: 5.5.1-5.5.2
- 图片: images/fig-19.png
- PDF 页: 83
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | PA_ESCDATA.ind. |
| 2 | ESC_PA |
| 3 | EscParam_PA |



## Figure 20 — PA Escaped Data PA_PDU with EscType = ESC_PA

- 图号: Figure 20
- 类型: 框图
- 所属章节: 5.5.1-5.5.2
- 图片: images/fig-20.png
- PDF 页: 83
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | PA_ESCDATA.ind. |
| 2 | ESC_PA |
| 3 | EscParam_PA |
| 4 | Figure 19 PA Escaped Data PA_PDU |
| 5 | For PDU composition and CRC calculation, the ESC_PA is encoded to ‘0b11111110’. |
| 6 | EscParam_PA |



## Figure 21 — PHY Adapter PDU Ordering in a Single Lane Configuration

- 图号: Figure 21
- 类型: 框图
- 所属章节: 5.6.1-5.6.2
- 图片: images/fig-21.png
- PDF 页: 85
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Lane 0 |
| 2 | PA_PDU 0 |
| 3 | PA_PDU 1 |
| 4 | PA_PDU 2 |
| 5 | PA_PDU N-3 |
| 6 | PA_PDU N-2 |
| 7 | PA_PDU N-1 |



## Figure 22 — PHY Adapter PDU Ordering in a Dual Lane Configuration

- 图号: Figure 22
- 类型: 框图
- 所属章节: 5.6.1-5.6.2
- 图片: images/fig-22.png
- PDF 页: 85
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Lane 0 |
| 2 | PA_PDU 0 |
| 3 | PA_PDU 2 |
| 4 | PA_PDU 4 |
| 5 | PA_PDU N-6 |
| 6 | PA_PDU N-4 |
| 7 | PA_PDU N-2 |
| 8 | Lane 1 |
| 9 | PA_PDU 1 |
| 10 | PA_PDU 3 |
| 11 | PA_PDU 5 |
| 12 | PA_PDU N-5 |
| 13 | PA_PDU N-3 |
| 14 | PA_PDU N-1 |



## Figure 23 — PHY Adapter PDU Ordering in a Three Lane Configuration

- 图号: Figure 23
- 类型: 框图
- 所属章节: 5.6.1-5.6.2
- 图片: images/fig-23.png
- PDF 页: 85
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Lane 0 |
| 2 | PA_PDU 0 |
| 3 | PA_PDU 3 |
| 4 | PA_PDU 6 |
| 5 | PA_PDU N-9 |
| 6 | PA_PDU N-6 |
| 7 | PA_PDU N-3 |
| 8 | Lane 1 |
| 9 | PA_PDU 1 |
| 10 | PA_PDU 4 |
| 11 | PA_PDU 7 |
| 12 | PA_PDU N-8 |
| 13 | PA_PDU N-5 |
| 14 | PA_PDU N-2 |
| 15 | Lane 2 |
| 16 | PA_PDU 2 |
| 17 | PA_PDU 5 |
| 18 | PA_PDU 8 |
| 19 | PA_PDU N-7 |
| 20 | PA_PDU N-4 |
| 21 | PA_PDU N-1 |



## Figure 24 — PHY Adapter PDU Ordering in a Four Lane Configuration

- 图号: Figure 24
- 类型: 框图
- 所属章节: 5.6.1-5.6.2
- 图片: images/fig-24.png
- PDF 页: 86
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Lane 0 |
| 2 | PA_PDU 0 |
| 3 | PA_PDU 4 |
| 4 | PA_PDU 8 |
| 5 | PA_PDU N-12 |
| 6 | PA_PDU N-8 |
| 7 | PA_PDU N-4 |
| 8 | Lane 1 |
| 9 | PA_PDU 1 |
| 10 | PA_PDU 5 |
| 11 | PA_PDU 9 |
| 12 | PA_PDU N-11 |
| 13 | PA_PDU N-7 |
| 14 | PA_PDU N-3 |
| 15 | Lane 2 |
| 16 | PA_PDU 2 |
| 17 | PA_PDU 6 |
| 18 | PA_PDU 10 |
| 19 | PA_PDU N-10 |
| 20 | PA_PDU N-6 |
| 21 | PA_PDU N-2 |
| 22 | Lane 3 |
| 23 | PA_PDU 3 |
| 24 | PA_PDU 7 |
| 25 | PA_PDU 11 |
| 26 | PA_PDU N-9 |
| 27 | PA_PDU N-5 |
| 28 | PA_PDU N-1 |



## Figure 25 — End of Burst Sequence with PA_TxTrailingClocks = 3,

- 图号: Figure 25
- 类型: 时序图
- 所属章节: 5.7.3
- 图片: images/fig-25.png
- PDF 页: 92
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | End of Burst Sequence |
| 2 | Lane 0 |
| 3 | PA_PDU 0 |
| 4 | PA_PDU N-3 |
| 5 | PA_PDU N-1 |
| 6 | MK2 |
| 7 | FLR |
| 8 | Lane 1 |
| 9 | PA_PDU 1 |
| 10 | PA_PDU N-2 |
| 11 | FLR |
| 12 | MK2 |
| 13 | FLR |
| 14 | Tail of Burst is padded with FILLER symbols to align MK2s |



## Figure 26 — Example for Scrambler and PA_PDU Data Scrambling (Informative)

- 图号: Figure 26
- 类型: 结构图
- 所属章节: 5.7.3
- 图片: images/fig-26.png
- PDF 页: 94
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | scrambling in Lane #0. |
| 2 | Reset for Lane #0 |
| 3 | G(x) |
| 4 | : |
| 5 | SET |
| 6 | D |
| 7 | Q |
| 8 | D0 |
| 9 | D1 |
| 10 | D2 |
| 11 | D3 |
| 12 | D4 |
| 13 | D5 |
| 14 | D6 |
| 15 | D15 |
| 16 | Q |
| 17 | CLR |
| 18 | Bit Clock |
| 19 | G(x) bit stream: |
| 20 | 0,0,0,0,0,0,0,0,0,1,0,0,0,0,0,0,0,0,0,0,1,1,1,0,0,1,0,0,0,0,0,1,0,1,0,1,0,0,0,0 |
| 21 | G(x)[7:0], LSBit first: |
| 22 | 0x00 0x02 0x70 0x82 0x0A |
| 23 | Bit-wise XOR: |
| 24 | : |
| 25 | PA_PDU: |
| 26 | PA_PDU[15:8] |
| 27 | PA_PDU[7:0] |
| 28 | = |
| 29 | PHY SAP |
| 30 | HGFEDCBA |
| 31 | data |
| 32 | time |



## Figure 27 — Scrambling and Skip Sequence Insertion (Two-Lane Example)

- 图号: Figure 27
- 类型: 时序图
- 所属章节: 5.7.3
- 图片: images/fig-27.png
- PDF 页: 96
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Lane 0 |
| 2 | MK0, MK1 |
| 3 | PA_PDU 0 |
| 4 | FLR,FLR |
| 5 | PA_PDU 3 |
| 6 | PA_PDU 5 |
| 7 | FLR, FLR |
| 8 | FLR,FLR |
| 9 | PA_PDU 6 |
| 10 | Lane 1 |
| 11 | MK0, MK1 |
| 12 | PA_PDU 1 |
| 13 | PA_PDU 2 |
| 14 | PA_PDU 4 |
| 15 | FLR, FLR |
| 16 | FLR,FLR |
| 17 | PA_PDU 7 |
| 18 | FLR sequence encoding |
| 19 | PA_ALIGN, HoB |
| 20 | Lane 0 |
| 21 | MK0, MK1 |
| 22 | PA_PDU 0 |
| 23 | MK3, FLR |
| 24 | PA_PDU 3 |
| 25 | PA_PDU 5 |
| 26 | MK3, D07.3 |
| 27 | D07.3, FLR |
| 28 | PA_PDU 6 |
| 29 | Lane 1 |
| 30 | MK0, MK1 |
| 31 | PA_PDU 1 |
| 32 | PA_PDU 2 |
| 33 | PA_PDU 4 |
| 34 | MK3, D07.3 |
| 35 | D07.3, D07.3 |
| 36 | D07.3, FLR |
| 37 | PA_PDU 7 |
| 38 | Scrambling Byte generation from LFSR |
| 39 | (Shaded bytes are NOT used in scrambling process) |
| 40 | LFSR reset |
| 41 | LFSR |
| 42 | Any |
| 43 | LFSR |
| 44 | Lane 0 |
| 45 | 0x32 |
| 46 | 0xFE |
| 47 | 0x79 |
| 48 | value |
| 49 | 0xE6 |
| 50 | 0x00 |
| 51 | 0x02 |
| 52 | 0x70 |
| 53 | 0x82 |
| 54 | 0x0A |
| 55 | 0x2E |
| 56 | 0x5B |
| 57 | 0x20 |
| 58 | 0x57 |
| 59 | 0x0F |
| 60 | LFSR |
| 61 | Any |
| 62 | LFSR |
| 63 | Lane 1 |
| 64 | 0x19 |
| 65 | value |
| 66 | 0x7F |
| 67 | 0xF3 |
| 68 | 0xBC |
| 69 | 0x00 |
| 70 | 0x01 |
| 71 | 0x38 |
| 72 | 0x41 |
| 73 | 0x05 |
| 74 | 0x97 |
| 75 | 0x2D |
| 76 | 0x90 |
| 77 | 0xAB |
| 78 | 0x07 |
| 79 | Skip sequence insertion |
| 80 | Lane 0 |
| 81 | MK0, MK1 |
| 82 | PA_PDU 0 |
| 83 | MK3, FLR |
| 84 | PA_PDU 3 |
| 85 | PA_PDU 5 |
| 86 | MK4, MK4 |
| 87 | MK3, D07.3 |
| 88 | D07.3, FLR |
| 89 | PA_PDU 6 |
| 90 | Lane 1 |
| 91 | MK0, MK1 |
| 92 | PA_PDU 1 |
| 93 | PA_PDU 2 |
| 94 | PA_PDU 4 |
| 95 | MK3, D07.3 |
| 96 | MK4, MK4 |
| 97 | D07.3, D07.3 |
| 98 | D07.3, FLR |
| 99 | PA_PDU 7 |
| 100 | LFSR |
| 101 | Any |
| 102 | LFSR |
| 103 | Lane 0 |
| 104 | 0x32 |
| 105 | 0xFE |
| 106 | 0x79 |
| 107 | value |
| 108 | 0xE6 |
| 109 | 0x00 |
| 110 | 0x02 |
| 111 | 0x70 |
| 112 | 0x82 |
| 113 | 0x0A |
| 114 | 0x2E |
| 115 | 0x5B |
| 116 | 0x20 |
| 117 | 0x57 |
| 118 | 0x0F |
| 119 | LFSR |
| 120 | Any |
| 121 | LFSR |
| 122 | Lane 1 |
| 123 | 0x19 |
| 124 | value |
| 125 | 0x7F |
| 126 | 0xF3 |
| 127 | 0xBC |
| 128 | 0x00 |
| 129 | 0x01 |
| 130 | 0x38 |
| 131 | 0x41 |
| 132 | 0x05 |
| 133 | 0x97 |
| 134 | 0x2D |
| 135 | 0x90 |
| 136 | 0xAB |
| 137 | 0x07 |



## Figure 28 — PACP Frame Structure

- 图号: Figure 28
- 类型: 结构图
- 所属章节: 5.7.7
- 图片: images/fig-28.png
- PDF 页: 99
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | ESC_PA |
| 2 | EscParam_PA = PACP_BEGIN |
| 3 | PACP_FunctionID |
| 4 | Parameters |
| 5 | ... |
| 6 | CCITT CRC-16 |



## Figure 29 — PACP_PWR_req

- 图号: Figure 29
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-29.png
- PDF 页: 103
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | ESC_PA |
| 2 | EscParam_PA = PACP_BEGIN |
| 3 | PACP_FunctionID = PACP_PWR_req |
| 4 | DevID |
| 5 | Flags |
| 6 | Adapt |
| 7 | TxMode |
| 8 | TxLane |
| 9 | TxGear |
| 10 | RxMode |
| 11 | RxLane |
| 12 | RxGear |
| 13 | PAPowerModeUserData[0] |
| 14 | PAPowerModeUserData[1] |
| 15 | PAPowerModeUserData[2] |
| 16 | PAPowerModeUserData[3] |
| 17 | PAPowerModeUserData[4] |
| 18 | PAPowerModeUserData[5] |
| 19 | PAPowerModeUserData[6] |
| 20 | PAPowerModeUserData[7] |
| 21 | PAPowerModeUserData[8] |
| 22 | PAPowerModeUserData[9] |
| 23 | PAPowerModeUserData[10] |
| 24 | PAPowerModeUserData[11] |
| 25 | CCITT CRC-16 |



## Figure 30 — PACP_PWR_cnf

- 图号: Figure 30
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-30.png
- PDF 页: 104
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | ESC_PA |
| 2 | EscParam_PA = PACP_BEGIN |
| 3 | PACP_FunctionID = PACP_PWR_cnf |
| 4 | Reserved |
| 5 | FC |
| 6 | Status |
| 7 | PAPowerModeUserData[0] |
| 8 | PAPowerModeUserData[1] |
| 9 | PAPowerModeUserData[2] |
| 10 | PAPowerModeUserData[3] |
| 11 | PAPowerModeUserData[4] |
| 12 | PAPowerModeUserData[5] |
| 13 | PAPowerModeUserData[6] |
| 14 | PAPowerModeUserData[7] |
| 15 | PAPowerModeUserData[8] |
| 16 | PAPowerModeUserData[9] |
| 17 | DevID |
| 18 | Flags |
| 19 | Adapt |
| 20 | TxMode |
| 21 | TxLane |
| 22 | TxGear |
| 23 | RxMode |
| 24 | RxLane |
| 25 | RxGear |
| 26 | CCITT CRC-16 |



## Figure 31 — PACP_CAP_ind

- 图号: Figure 31
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-31.png
- PDF 页: 105
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | • TSaveConfig: M-PHY timing information (RX_Min_SAVE_Config_Time_Capability) |
| 2 | • VersionInfo: Local UniPro version (PA_LocalVerInfo) |
| 3 | ESC_PA |
| 4 | EscParam_PA = PACP_BEGIN |
| 5 | PACP_FunctionID = PACP_CAP_ind |
| 6 | TSleepNoConfig |
| 7 | Reserved |
| 8 | Flags |
| 9 | MaxHS |
| 10 | MaxPWM |
| 11 | TStallNoConfig |
| 12 | TSaveConfig |
| 13 | VersionInfo |
| 14 | Reserved |
| 15 | Reserved |
| 16 | Reserved |
| 17 | CCITT CRC-16 |



## Figure 32 — PACP_CAP_EXT1_ind

- 图号: Figure 32
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-32.png
- PDF 页: 106
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | • Unsupported or non-existing M-PHY capability attributes are reported with every bit set to '1'. |
| 2 | ESC_PA |
| 3 | EscParam_PA = PACP_BEGIN |
| 4 | PACP_FunctionID = PACP_CAP_EXT1_ind |
| 5 | THibern8 |
| 6 | TMinActivate |
| 7 | Status |
| 8 | TAdvHibern8 |
| 9 | TAdvMinActivate |
| 10 | RxAdvGranularity |
| 11 | MinRxTrailingClocks |
| 12 | RxPwmBurstClosureLength |
| 13 | RxLsPrepareLength |
| 14 | RxPwmG6G7SyncLength |
| 15 | RxHsG1PrepareLength |
| 16 | RxHsG1SyncLength |
| 17 | RxHsG2PrepareLength |
| 18 | RxHsG2SyncLength |
| 19 | RxHsG3PrepareLength |
| 20 | RxHsG3SyncLength |
| 21 | Reserved |
| 22 | Reserved |
| 23 | CCITT CRC-16 |



## Figure 33 — PACP_CAP_EXT2_ind

- 图号: Figure 33
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-33.png
- PDF 页: 107
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | • Unsupported or non-existing M-PHY capability attributes are reported with every bit set to '1'. |
| 2 | ESC_PA |
| 3 | EscParam_PA = PACP_BEGIN |
| 4 | PACP_FunctionID = PACP_CAP_EXT2_ind |
| 5 | Reserved |
| 6 | MaxHS |
| 7 | RxHsG4PrepareLength |
| 8 | RxHsG4SyncLength |
| 9 | RxHsAdaptRefresh |
| 10 | RxHsAdaptInitial |
| 11 | Reserved |
| 12 | Reserved |
| 13 | Reserved |
| 14 | Reserved |
| 15 | Reserved |
| 16 | Reserved |
| 17 | Reserved |
| 18 | CCITT CRC-16 |
| 19 | Reserved |
| 20 | Reserved |
| 21 | CCITT CRC-16 |



## Figure 34 — PACP_EPR_ind

- 图号: Figure 34
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-34.png
- PDF 页: 108
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | The PACP_EPR_ind frame is shown in Figure 34. It does not have any parameters. |
| 2 | ESC_PA |
| 3 | EscParam_PA = PACP_BEGIN |
| 4 | PACP_FunctionID = PACP_EPR_ind |
| 5 | CCITT CRC-16 |



## Figure 35 — PACP_TEST_MODE_req

- 图号: Figure 35
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-35.png
- PDF 页: 108
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | mode. The frame does not have any parameters. |
| 2 | ESC_PA |
| 3 | EscParam_PA = PACP_BEGIN |
| 4 | PACP_FunctionID = PACP_TEST_MODE_req |
| 5 | CCITT CRC-16 |



## Figure 36 — PACP_GET_req

- 图号: Figure 36
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-36.png
- PDF 页: 108
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | • GenSelectorIndex: the index required for certain Attributes |
| 2 | ESC_PA |
| 3 | EscParam_PA = PACP_BEGIN |
| 4 | PACP_FunctionID = PACP_GET_req |
| 5 | MIBattribute |
| 6 | GenSelectorIndex |
| 7 | CCITT CRC-16 |



## Figure 37 — PACP_GET_cnf

- 图号: Figure 37
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-37.png
- PDF 页: 109
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | • ConfigResultCode: returns the result of the operation. The values taken by this field are defined in |
| 2 | the context of the PA_LM_PEER_GET.rsp primitive in Table 8 |
| 3 | • MIBvalue: holds the value of the Attribute |
| 4 | ESC_PA |
| 5 | EscParam_PA = PACP_BEGIN |
| 6 | PACP_FunctionID = PACP_GET_cnf |
| 7 | ConfigResultCode |
| 8 | Reserved |
| 9 | MIBvalue (high word) |
| 10 | MIBvalue (low word) |
| 11 | CCITT CRC-16 |



## Figure 38 — PACP_SET_req

- 图号: Figure 38
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-38.png
- PDF 页: 109
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | • GenSelectorIndex: the index required for certain Attributes |
| 2 | • MIBvalue: holds the value which the Attribute shall take |
| 3 | ESC_PA |
| 4 | EscParam_PA = PACP_BEGIN |
| 5 | PACP_FunctionID = PACP_SET_req |
| 6 | Cnf |
| 7 | T |
| 8 | Reserved |
| 9 | MIBattribute |
| 10 | GenSelectorIndex |
| 11 | MIBvalue (high word) |
| 12 | MIBvalue (low word) |
| 13 | CCITT CRC-16 |



## Figure 39 — PACP_SET_cnf

- 图号: Figure 39
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-39.png
- PDF 页: 110
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | • ConfigResultCode: returns the result of the operation. The values taken by this field are defined in |
| 2 | the context of the PA_LM_PEER_SET.rsp primitive in Table 8 |
| 3 | ESC_PA |
| 4 | EscParam_PA = PACP_BEGIN |
| 5 | PACP_FunctionID = PACP_SET_cnf |
| 6 | ConfigResultCode |
| 7 | Reserved |
| 8 | CCITT CRC-16 |



## Figure 40 — PACP_TEST_DATA

- 图号: Figure 40
- 类型: 框图
- 所属章节: 5.7.7
- 图片: images/fig-40.png
- PDF 页: 110
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | while ignoring the content of TestPattern. |
| 2 | ESC_PA |
| 3 | EscParam_PA = PACP_BEGIN |
| 4 | PACP_FunctionID = PACP_TEST_DATA |
| 5 | TestPattern[0] |
| 6 | TestPattern[1] |
| 7 | TestPattern[2] |
| 8 | TestPattern[3] |
| 9 | ... |
| 10 | TestPattern[n-2] |
| 11 | TestPattern[n-1] |
| 12 | CCITT CRC-16 |



## Figure 41 — M-PHY Lanes Discovery

- 图号: Figure 41
- 类型: 框图
- 所属章节: 5.7.8
- 图片: images/fig-41.png
- PDF 页: 112
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Node A |
| 2 | Node B |
| 3 | Rx |
| 4 | Tx |
| 5 | TRG_UPR0 (TxLaneNumber = 11) |
| 6 | LocalTxConnectedLanesMask |
| 7 | PeerTxConnectedLanesMask |
| 8 | PL#3 |
| 9 | X |
| 10 | TRG_UPR0 (TxLaneNumber = 10) |
| 11 | X |
| 12 | PL#2 |
| 13 | X |
| 14 | X |
| 15 | TRG_UPR0 (TxLaneNumber = 01) |
| 16 | X |
| 17 | PL#1 |
| 18 | X |
| 19 | X |
| 20 | TRG_UPR0 (TxLaneNumber = 00) |
| 21 | PL#0 |
| 22 | X |
| 23 | TRG_UPR0 (TxLaneNumber = 11) |
| 24 | X |
| 25 | PL#3 |
| 26 | X |
| 27 | TRG_UPR0 (TxLaneNumber = 10) |
| 28 | X |
| 29 | PL#2 |
| 30 | X |
| 31 | X |
| 32 | TRG_UPR0 (TxLaneNumber = 01) |
| 33 | X |
| 34 | PL#1 |
| 35 | X |
| 36 | TRG_UPR0 (TxLaneNumber = 00) |
| 37 | X |
| 38 | PL#0 |
| 39 | Tx |
| 40 | Rx |
| 41 | PeerTxConnectedLanesMask |
| 42 | LocalTxConnectedLanesMask |



## Figure 42 — Repeated Transmission of TRG_UPR1 Messages

- 图号: Figure 42
- 类型: 时序图
- 所属章节: 5.7.8
- 图片: images/fig-42.png
- PDF 页: 113
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Node A |
| 2 | Node B |
| 3 | Rx |
| 4 | Tx |
| 5 | TRG_UPR1 (PeerTxConnectedLanesMask = 0100) |
| 6 | LocalTxConnectedLanesMask |
| 7 | PeerTxConnectedLanesMask |
| 8 | PL#3 |
| 9 | LL#1 |
| 10 | TRG_UPR1 (PeerTxConnectedLanesMask = 0100) |
| 11 | PL#2 |
| 12 | LL#0 |
| 13 | TRG_UPR1 (PeerTxConnectedLanesMask = 0100) |
| 14 | PL#1 |
| 15 | X |
| 16 | TRG_UPR1 (PeerTxConnectedLanesMask = 0100) |
| 17 | PL#0 |
| 18 | X |
| 19 | TRG_UPR1 (PeerTxConnectedLanesMask = 1100) |
| 20 | X |
| 21 | PL#3 |
| 22 | TRG_UPR1 (PeerTxConnectedLanesMask = 1100) |
| 23 | LL#0 |
| 24 | PL#2 |
| 25 | TRG_UPR1 (PeerTxConnectedLanesMask = 1100) |
| 26 | X |
| 27 | PL#1 |
| 28 | TRG_UPR1 (PeerTxConnectedLanesMask = 1100) |
| 29 | X |
| 30 | PL#0 |
| 31 | Rx |
| 32 | Tx |
| 33 | PeerTxConnectedLanesMask |
| 34 | LocalTxConnectedLanesMask |



## Figure 43 — Repeated Transmission of TRG_UPR2 Messages

- 图号: Figure 43
- 类型: 时序图
- 所属章节: 5.7.8
- 图片: images/fig-43.png
- PDF 页: 114
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Node A |
| 2 | Node B |
| 3 | Rx |
| 4 | TRG_UPR2 |
| 5 | Tx |
| 6 | LocalTxConnectedLanesMask |
| 7 | PeerTxConnectedLanesMask |
| 8 | LL#1 |
| 9 | TRG_UPR2 |
| 10 | LL#0 |
| 11 | TRG_UPR2 |
| 12 | X |
| 13 | TRG_UPR2 |
| 14 | X |
| 15 | TRG_UPR2 |
| 16 | X |
| 17 | TRG_UPR2 |
| 18 | LL#0 |
| 19 | TRG_UPR2 |
| 20 | X |
| 21 | TRG_UPR2 |
| 22 | X |
| 23 | Rx |
| 24 | Tx |
| 25 | PeerTxConnectedLanesMask |
| 26 | LocalTxConnectedLanesMask |



## Figure 44 — Single Ended Link Startup Initiation (Informative)

- 图号: Figure 44
- 类型: 框图
- 所属章节: 5.7.9-5.7.11
- 图片: images/fig-44.png
- PDF 页: 118
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `0`, `0b`, `1`, `2`, `3`, `4`, `5`（图例 "Link Startup Phase"，即 Link Startup 的相位号）

转换关系（已依正文校正，2026-09-24）: 见下表。有正文转换表者以表为准（Table 13 为 Link Startup Sequence 的相位定义；本图为该序列的时序展开，属 Informative）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | （起始，无相位） | Phase 0 | PA_LM_LINKSTARTUP.req：全部 M-TX 退出 HIBERN8、发 LINE-RESET，本地 PA 进入 phase 0，启动 PA_LINKSTARTUP_TIMER | §5.6.3.1、§5.7.8.1 |
| 2 | Phase 0 | Phase 0b | 收到对端 TRG_UPR0（Lane discovery 完成，PeerTxConnectedLanesMask 已更新） | Table 13（Phase 0） |
| 3 | Phase 0b | Phase 1 | 额外发送两个 TRG_UPR0 | Table 13（Phase 0b） |
| 4 | Phase 1 | Phase 2 | 收到对端 TRG_UPR1（Lane numbering realignment 完成，LocalTxConnectedLanesMask 已更新） | Table 13（Phase 1） |
| 5 | Phase 2 | Phase 3 | 额外发送两个 TRG_UPR1 | Table 13（Phase 2） |
| 6 | Phase 3 | Phase 4 | 在 PHY RX Data Lane 0 收到对端 TRG_UPR2 | Table 13（Phase 3） |
| 7 | Phase 4 | Phase 5 | 额外发送两个 TRG_UPR2 | Table 13（Phase 4） |
| 8 | Phase 5 | （退出序列，进 SlowAuto_Mode） | 按序收到 PACP_CAP_EXT2_ind、PACP_CAP_EXT1_ind、PACP_CAP_ind 后关闭 Burst，回 PA_LM_LINKSTARTUP.cnf_L(SUCCESS) | Table 13（Phase 5）、§5.7.8.5 |
| 9 | Phase 5 | Phase 5（超时） | 未收到任一预期的 PACP_CAP_*_ind：停留在 Phase 5 并超时，回 PA_LM_LINKSTARTUP.cnf_L(FAILURE) | §5.6.3.3 |

备注:
- 相位号以方框绘在两条 PA Layer 生命线上，箭头方向已视读确认；图例「Single trigger event」对应 TRG_UPR0/1/2 的单向箭头，「RX event that initiates a change in phase」对应跨越两条生命线的双向箭头。
- 本图只画「单端发起」：Node A 先发 PA_LM_LINKSTARTUP.req，Node B 收到 TRG_UPR0 后才回 PA_LM_LINKSTARTUP.req，并执行 M-LANE-HIBERN8 Exit + M-CTRL-LINE-RESET。
- 图内没有相位回退箭头，与 §5.6.3.3「shall only advance the Link Startup Phase, but never revert to an earlier Phase」一致。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | n |
| 2 | Phy burst structure |
| 3 | Link Startup Phase |
| 4 | Single trigger event |
| 5 | RX event that initiates a change in phase |
| 6 | Node A |
| 7 | Node B |
| 8 | DME |
| 9 | PA Layer |
| 10 | DME |
| 11 | PA_LM_ RESET .req |
| 12 | PA_LM_ RESET.cnf_L |
| 13 | PA _LM_ ENABLE _ LAYER .req |
| 14 | PA _LM_ ENABLE _ LAYER .req |
| 15 | PA_LM_ ENABLE _ LAYER .cnf_L |
| 16 | PA_LM_ ENABLE _ LAYER .cnf_L |
| 17 | PA_LM_ LINKSTARTUP .req |
| 18 | M- LANE - HIBERN 8 Exit |
| 19 | M- CTRL- LINE - RESET |
| 20 | PA_LM_ PHY _ RESET .ind |
| 21 | PA_LM_ PHY_ RESET.ind |
| 22 | TRG _ UPR0 |
| 23 | PA_LM_ LINKSTARTUP .ind |
| 24 | TRG_ UPR 0 |
| 25 | PA_LM_ LINKSTARTUP .ind |
| 26 | PA_LM_ LINKSTARTUP .req |
| 27 | M- LANE - HIBERN 8 Exit |
| 28 | M- CTRL- LINE - RESET |
| 29 | PA_LM_ PHY_ RESET.ind |
| 30 | PA_LM_ PHY _ RESET .ind |
| 31 | TRG_ UPR 0 |
| 32 | TRG_ UPR 0 |
| 33 | TRG _ UPR0 |
| 34 | TRG_ UPR 0 |
| 35 | 0 b |
| 36 | TRG _ UPR0 |
| 37 | TRG_ UPR 0 |
| 38 | TRG_ UPR 1 |
| 39 | : |
| 40 | : |
| 41 | TRG _ UPR0 |
| 42 | 0b |
| 43 | : |
| 44 | TRG _ UPR0 |
| 45 | : |
| 46 | TRG_ UPR 1 |
| 47 | : |
| 48 | : |
| 49 | : |
| 50 | TRG _ UPR1 |
| 51 | TRG_ UPR 1 |
| 52 | TRG _ UPR1 |
| 53 | TRG _ UPR1 |
| 54 | TRG_ UPR 1 |
| 55 | TRG _ UPR1 |
| 56 | TRG_ UPR 1 |
| 57 | TRG _ UPR2 |
| 58 | TRG _ UPR2 |
| 59 | TRG _ UPR2 |
| 60 | TRG _ UPR2 |
| 61 | TRG _ UPR2 |
| 62 | PACP _ CAP_ EXT2_ind |
| 63 | PACP _ CAP_ EXT2_ind |
| 64 | PACP _ CAP_ EXT1_ind |
| 65 | PACP _ CAP_ EXT1_ind |
| 66 | PACP _ CAP_ind |
| 67 | PACP _ CAP _ind |
| 68 | PA_LM_ LINKSTARTUP .cnf_L |



## Figure 45 — Link Startup Initiation from Both Ends (Informative)

- 图号: Figure 45
- 类型: 框图
- 所属章节: 5.7.9-5.7.11
- 图片: images/fig-45.png
- PDF 页: 119
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `0`, `0b`, `1`, `2`, `3`, `4`, `5`（图例 "Link Startup Phase"，即 Link Startup 的相位号）

转换关系（已依正文校正，2026-09-24）: 见下表。有正文转换表者以表为准（Table 13 为 Link Startup Sequence 的相位定义；本图为该序列的时序展开，属 Informative）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | （起始，无相位） | Phase 0 | 两端各自收到 PA_LM_LINKSTARTUP.req：M-TX 退出 HIBERN8、发 LINE-RESET，进入 phase 0 | §5.6.3.1、§5.7.8.1 |
| 2 | Phase 0 | Phase 0b | 收到对端 TRG_UPR0（Lane discovery 完成） | Table 13（Phase 0） |
| 3 | Phase 0b | Phase 1 | 额外发送两个 TRG_UPR0 | Table 13（Phase 0b） |
| 4 | Phase 1 | Phase 2 | 收到对端 TRG_UPR1（Lane numbering realignment 完成） | Table 13（Phase 1） |
| 5 | Phase 2 | Phase 3 | 额外发送两个 TRG_UPR1 | Table 13（Phase 2） |
| 6 | Phase 3 | Phase 4 | 在 PHY RX Data Lane 0 收到对端 TRG_UPR2 | Table 13（Phase 3） |
| 7 | Phase 4 | Phase 5 | 额外发送两个 TRG_UPR2 | Table 13（Phase 4） |
| 8 | Phase 5 | （退出序列，进 SlowAuto_Mode） | 按序收到 PACP_CAP_EXT2_ind、PACP_CAP_EXT1_ind、PACP_CAP_ind 后关闭 Burst，回 PA_LM_LINKSTARTUP.cnf_L(SUCCESS) | Table 13（Phase 5）、§5.7.8.5 |
| 9 | Phase 5 | Phase 5（超时） | 未收到任一预期的 PACP_CAP_*_ind：停留在 Phase 5 并超时，回 PA_LM_LINKSTARTUP.cnf_L(FAILURE) | §5.6.3.3 |

备注:
- 相位号以方框绘在两条 PA Layer 生命线上，箭头方向已视读确认；图例「Single trigger event」对应 TRG_UPR0/1/2 的单向箭头，「RX event that initiates a change in phase」对应跨越两条生命线的双向箭头。
- 与 Figure 44 的差别：本图两端同时发起（Node A 与 Node B 都先发 PA_LM_LINKSTARTUP.req，都各自执行 M-LANE-HIBERN8 Exit + M-CTRL-LINE-RESET），对应 §5.6.3.1「Both ends of a Link might enter the Link Startup Sequence at the same time」。
- 图内没有相位回退箭头，与 §5.6.3.3「never revert to an earlier Phase」一致。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | n |
| 2 | Link Startup Phase |
| 3 | phy burst structure |
| 4 | Single trigger event |
| 5 | RX event that initiates a change in phase |
| 6 | Node A |
| 7 | Node B |
| 8 | DME |
| 9 | PA Layer |
| 10 | DME |
| 11 | PA_LM_ RESET .req |
| 12 | PA_LM_ RESET.cnf_L |
| 13 | PA _LM_ ENABLE _ LAYER .req |
| 14 | PA_LM_ ENABLE _ LAYER .cnf_L |
| 15 | PA_LM_ LINKSTARTUP .req |
| 16 | PA_LM_ LINKSTARTUP .req |
| 17 | M- LANE - HIBERN 8 Exit |
| 18 | M- LANE - HIBERN 8 Exit |
| 19 | M- CTRL- LINE - RESET |
| 20 | PA_LM_ PHY _ RESET.ind |
| 21 | PA_LM_ PHY_ RESET.ind |
| 22 | M- CTRL- LINE - RESET |
| 23 | PA_LM_ PHY _ RESET.ind |
| 24 | PA_LM_ PHY_ RESET.ind |
| 25 | TRG _ UPR0 |
| 26 | TRG _ UPR0 |
| 27 | TRG_ UPR 0 |
| 28 | TRG_ UPR 0 |
| 29 | 0 b |
| 30 | TRG_ UPR 0 |
| 31 | TRG _ UPR0 |
| 32 | TRG_ UPR 0 |
| 33 | TRG_ UPR 1 |
| 34 | : |
| 35 | : |
| 36 | TRG _ UPR0 |
| 37 | 0b |
| 38 | : |
| 39 | TRG _ UPR0 |
| 40 | : |
| 41 | TRG_ UPR 1 |
| 42 | : |
| 43 | : |
| 44 | : |
| 45 | TRG _ UPR1 |
| 46 | TRG_ UPR 1 |
| 47 | TRG _ UPR1 |
| 48 | TRG _ UPR1 |
| 49 | TRG_ UPR 1 |
| 50 | TRG _ UPR1 |
| 51 | TRG_ UPR 1 |
| 52 | TRG _ UPR2 |
| 53 | TRG _ UPR2 |
| 54 | TRG _ UPR2 |
| 55 | TRG _ UPR2 |
| 56 | TRG _ UPR2 |
| 57 | PACP _ CAP_ EXT2_ind |
| 58 | PACP _ CAP_ EXT2_ind |
| 59 | PACP _ CAP_ EXT1_ind |
| 60 | PACP _ CAP_ EXT1_ind |
| 61 | PACP _ CAP_ind |
| 62 | PACP _ CAP_ind |
| 63 | PA_LM_ LINKSTARTUP .cnf_L |
| 64 | PA_LM_ LINKSTARTUP .cnf_L |



## Figure 46 — Power Mode Change Using PACP_PWR_req and PACP_PWR_cnf

- 图号: Figure 46
- 类型: 状态机
- 所属章节: 5.7.12
- 图片: images/fig-46.png
- PDF 页: 124
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `Idle`, `Check Capability`, `PA_DL_PAUSE`, `Burst TX`, `WaitCnf`, `Check cnf`, `Configure MODULEs`, `End TX Burst`, `WaitEoB`（Local PA 与 Remote PA 两条生命线上的框；另以 PA_DL_RESUME.ind 标注恢复事件）

转换关系（已依正文校正，2026-09-24）: 见下表。本图无独立状态转换表，以 §5.7.12.2.1 的分步描述为准（该节明确以 Figure 46 为「The basic principle of the Power Mode change is depicted in Figure 46」）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Local PA: Idle | Local PA: Check Capability | PA_LM_SET.req(PA_PWRMode, x) 到达，对入向（peer→local）Link 能力做检查 | §5.7.12.2.1 |
| 2 | Local PA: Check Capability | Local PA: PA_DL_PAUSE | 请求可接受，回 PA_LM_SET.cnf_L(SUCCESS)，随后向 DL 申请暂停 | §5.7.12.2.1 |
| 3 | Local PA: PA_DL_PAUSE | Local PA: Burst TX | DL 允许后开始 Burst，并发送 PACP_PWR_req | §5.7.12.2.1 |
| 4 | Local PA: Burst TX | Local PA: WaitCnf | 发出 PACP_PWR_req，启动 PACP_REQUEST_TIMER | §5.7.12.2.1 |
| 5 | Local PA: WaitCnf | Local PA: Check cnf | 收到有效 PACP_PWR_cnf（未超时） | §5.7.12.2.1 |
| 6 | Local PA: Check cnf | Local PA: Configure MODULEs | 经 PA_LM_PWR_MODE.ind / PA_LM_PWR_MODE.rsp_L 与本地 DME 交换 PAPowerModeUserData 后，配置本地 PHY | §5.7.12.2.1、§5.7.12.5 |
| 7 | Local PA: Configure MODULEs | Local PA: End TX Burst | 本地 M-TX/M-RX 配置完成 | §5.7.12.2.1 |
| 8 | Local PA: End TX Burst | Local PA: WaitEoB | 关闭出向 Burst，PACP_REQUEST_TIMER 置 PA_PACPReqEoBTimeout，等对端关闭 Burst | §5.7.12.2.1、§5.7.12.6（step 5） |
| 9 | Local PA: WaitEoB | Local PA: Idle | 对端结束 Burst 后发 PA_DL_RESUME.ind 给 DL，并发 PA_LM_PWR_MODE_CHANGED.ind(PWR_LOCAL) 给 DME | §5.7.12.2.1 |
| 10 | Remote PA: Idle | Remote PA: Check Capability | 收到有效 PACP_PWR_req，对入向（local→peer）Link 能力做检查 | §5.7.12.2.1 |
| 11 | Remote PA: Check Capability | Remote PA: PA_DL_PAUSE | 检查通过，保存 PACP_PWR_req 字段后向 DL 申请暂停 | §5.7.12.2.1 |
| 12 | Remote PA: PA_DL_PAUSE | Remote PA: Burst TX | DL 允许后开始 Burst | §5.7.12.2.1 |
| 13 | Remote PA: Burst TX | Remote PA: Configure MODULEs | 与对端 DME 交换 PAPowerModeUserData，按请求配置 PHY | §5.7.12.2.1、§5.7.12.5 |
| 14 | Remote PA: Configure MODULEs | Remote PA: WaitEoB | 发出 PACP_PWR_cnf，等对端结束 Burst | §5.7.12.2.1 |
| 15 | Remote PA: WaitEoB | Remote PA: End TX Burst | 检测到入向 Burst 结束，关闭出向 Burst | §5.7.12.2.1 |
| 16 | Remote PA: End TX Burst | Remote PA: Idle | 发 PA_DL_RESUME.ind 给对端 DL，并发 PA_LM_PWR_MODE_CHANGED.ind(PWR_REMOTE) 给对端 DME | §5.7.12.2.1 |

备注:
- 图内 Local PA 与 Remote PA 生命线上的状态框（Idle / Check Capability / PA_DL_PAUSE / WaitCnf / Check cnf / Configure MODULEs / WaitEoB）与上表逐条对应，箭头方向已视读确认；Burst TX 与 End TX Burst 是图内对 Burst 起止的标注，不是独立的 PA 状态框。
- 图内 PA_DL_PAUSE 框表示「已向 DL 发出 PA_DL_PAUSE.ind」这一阶段；图内未画 PA_DL_PAUSE.rsp_L，上表按 §5.7.12.2.1 描述。
- 本图假定双方均为 UniPro v1.8（无 dummy Burst），对应 §5.7.12.2.1 而非 §5.7.12.2.2。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Local DME |
| 2 | Local PA |
| 3 | Remote PA |
| 4 | Remote DME |
| 5 | Idle |
| 6 | PA_LM_SET.req (PA_PWRMode, x) |
| 7 | Check Capability |
| 8 | PA_LM_SET.cnf_L (SUCCESS) |
| 9 | PA_DL_PAUSE |
| 10 | Burst TX |
| 11 | PACP_REQUEST_TIMER |
| 12 | PACP_PWR_req |
| 13 | WaitCnf |
| 14 | Check Capability |
| 15 | PA_LM_PWR_MODE.ind |
| 16 | PA_LM_PWR_MODE.rsp_L |
| 17 | PA_DL_PAUSE |
| 18 | Burst TX |
| 19 | Configure MODULEs |
| 20 | PACP_PWR_cnf |
| 21 | WaitEoB |
| 22 | PACP_REQUEST_TIMER |
| 23 | Check cnf |
| 24 | PA_LM_PWR_MODE.ind |
| 25 | PA_LM_PWR_MODE.rsp_L |
| 26 | Configure MODULEs |
| 27 | End TX Burst |
| 28 | PACP_REQUEST_TIMER |
| 29 | WaitEoB |
| 30 | End TX Burst |
| 31 | PACP_REQUEST_TIMER |
| 32 | PA_DL_RESUME.ind |
| 33 | PA_LM_PWR_MODE_CHANGED.ind |
| 34 | (PWR_LOCAL) |
| 35 | (PWR_REMOTE) |
| 36 | Idle |



## Figure 47 — Power Mode Change Using PACP_PWR_req and PACP_PWR_cnf with ADAPT

- 图号: Figure 47
- 类型: 状态机
- 所属章节: 5.7.12
- 图片: images/fig-47.png
- PDF 页: 129
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `Idle`, `Check Capability`, `PA_DL_PAUSE`, `Burst TX`, `WaitCnf`, `Check cnf`, `Configure MODULEs`, `End TX Burst`, `WaitEoB`, `Req Adapt TX`, `TX Adapt`, `Wait for Adapt Complete Ind from M-TX & M-RX`

转换关系（已依正文校正，2026-09-24）: 见下表。本图无独立状态转换表，以 §5.7.12.4 的 ADAPT 流程描述为准；Figure 47 = Figure 46 + ADAPT（图内第 1 行文字自述，红色部分为新增）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Local PA: Idle | Local PA: WaitEoB | 与 Figure 46 相同：Idle → Check Capability → PA_DL_PAUSE → Burst TX → WaitCnf → Check cnf → Configure MODULEs → End TX Burst → WaitEoB（本图未改动这一段） | §5.7.12.2.1 |
| 2 | Remote PA: Idle | Remote PA: WaitEoB | 与 Figure 46 相同：Idle → Check Capability → PA_DL_PAUSE → Burst TX → Configure MODULEs → WaitEoB | §5.7.12.2.1 |
| 3 | Local PA: WaitEoB | Local PA: Req Adapt TX | PACP_PWR_req/cnf 握手完成且 Status = PWR_OK，等 PA_SaveConfigTime 到期后，出向 Lane 需要 ADAPT 时由 PA 发起 M-LANE-AdaptStart.request | §5.7.12.4 |
| 4 | Local PA: Req Adapt TX | Local PA: TX Adapt | M-TX 以 M-LANE-AdaptStart.confirm 确认 ADAPT 序列开始 | §5.7.12.4.1 |
| 5 | Local PA: TX Adapt | Local PA: Wait for Adapt Complete Ind from M-TX & M-RX | 出向与入向都需要 ADAPT，等 M-TX 与 M-RX 双方的 M-LANE-AdaptComplete.indication | §5.7.12.4、§5.7.12.4.1 |
| 6 | Local PA: Wait for Adapt Complete Ind from M-TX & M-RX | Local PA: Idle（经 PA_DL_RESUME.ind） | 收到 M-LANE-AdaptComplete.indication 后发 PA_DL_RESUME.ind 与 PA_LM_PWR_MODE_CHANGED.ind(PWR_LOCAL) | §5.7.12.4.1 |
| 7 | Remote PA: WaitEoB | Remote PA: Req Adapt TX | 同上，对端出向 Lane 需要 ADAPT | §5.7.12.4 |
| 8 | Remote PA: Req Adapt TX | Remote PA: TX Adapt | M-LANE-AdaptStart.request / confirm | §5.7.12.4.1 |
| 9 | Remote PA: TX Adapt | Remote PA: Wait for Adapt Complete Ind from M-TX & M-RX | 等对端 M-TX 与 M-RX 的 M-LANE-AdaptComplete.indication | §5.7.12.4、§5.7.12.4.1 |
| 10 | Remote PA: Wait for Adapt Complete Ind from M-TX & M-RX | Remote PA: Idle（经 PA_DL_RESUME.ind） | 收到 M-LANE-AdaptComplete.indication 后发 PA_DL_RESUME.ind 与 PA_LM_PWR_MODE_CHANGED.ind(PWR_REMOTE) | §5.7.12.4.1 |
| 11 | ADAPT 阶段 | （超时） | PACP_REQUEST_TIMER 在 PA_SaveConfigTime 起点启动并装载 10 ms；M-RX 未回 M-LANE-AdaptComplete.indication 则到期，PA 层上报 PA_LM_PWR_MODE_CHANGED.ind(PWR_FATAL_ERROR) | §5.7.12.4、§5.7.12.4.1 |

备注:
- 图内 ADAPT 部分（Req Adapt TX / TX Adapt / Wait for Adapt Complete Ind / PA_DL_RESUME.ind）以红色高亮绘出，两端对称且互相交叉（本端 TX Adapt 指向对端 Wait for Adapt Complete Ind 框），对应 §5.7.12.4「both the forward and reverse links experience ADAPT」。箭头方向已视读确认。
- Adapt 字段取值 2'b00 = REFRESH、2'b01 = INITIAL、2'b11 = 不做 ADAPT，仅当 PACP_PWR_req 在任一子链路请求 HS-G4 时该字段才有效（§5.7.12.4）。
- 图内未画 PA_TxHSAdaptType / PA_AdaptAfterLRSTInPA_INIT 的配置路径，该部分见 §5.7.12.4 正文。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Links experience the ADAPT process. Figure 47 is an extension of Figure 46 adding ADAPT. |
| 2 | Local DME |
| 3 | Local PA |
| 4 | Remote PA |
| 5 | Remote DME |
| 6 | Idle |
| 7 | PA_LM_SET.req (PA_PWRMode, x) |
| 8 | Check Capability |
| 9 | PA_LM_SET.cnf_L (SUCCESS) |
| 10 | PA_DL_PAUSE |
| 11 | Burst TX |
| 12 | PACP_REQUEST_TIMER |
| 13 | PACP_PWR_req |
| 14 | Check Capability |
| 15 | WaitCnf |
| 16 | PA_LM_PWR_MODE.ind |
| 17 | PA_LM_PWR_MODE.rsp_L |
| 18 | PA_DL_PAUSE |
| 19 | Burst TX |
| 20 | Configure MODULEs |
| 21 | PACP_PWR_cnf |
| 22 | WaitEoB |
| 23 | PACP_REQUEST_TIMER |
| 24 | Check cnf |
| 25 | PA_LM_PWR_MODE.ind |
| 26 | PA_LM_PWR_MODE.rsp_L |
| 27 | Configure MODULEs |
| 28 | End TX Burst |
| 29 | PACP_REQUEST_TIMER |
| 30 | WaitEoB |
| 31 | End TX Burst |
| 32 | PACP_REQUEST_TIMER |
| 33 | PACP_REQUEST_TIMER |
| 34 | PACP_REQUEST_TIMER |
| 35 | Req Adapt TX |
| 36 | TX Adapt |
| 37 | Wait for Adapt Complete Ind |
| 38 | from M-TX & M-RX |
| 39 | PACP_REQUEST_TIMER |
| 40 | PA_DL_RESUME.ind |
| 41 | PA_LM_PWR_MODE_CHANGED.ind |
| 42 | (PWR_REMOTE) |
| 43 | (PWR_LOCAL) |
| 44 | Idle |



## Figure 48 — Power Mode Change Using PACP_PWR_req and PACP_PWR_cnf with ADAPT

- 图号: Figure 48
- 类型: 状态机
- 所属章节: 5.7.12
- 图片: images/fig-48.png
- PDF 页: 130
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `Idle`, `Check Capability`, `PA_DL_PAUSE`, `Burst TX`, `WaitCnf`, `Check cnf`, `Configure MODULEs`, `End TX Burst`, `WaitEoB`, `Req Adapt TX`, `TX Adapt`, `Wait for Adapt Complete Ind from M-TX`, `Wait for Adapt Complete Ind from M-RX`

转换关系（已依正文校正，2026-09-24）: 见下表。本图无独立状态转换表，以 §5.7.12.4 为准；§5.7.12.4 明确「Figure 48 describes the Power Mode Change process in which only the forward link is experiencing ADAPT」（图题亦标注 "State Only for Forward Link"）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Local PA: Idle | Local PA: WaitEoB | 与 Figure 46 相同的主流程（Idle → Check Capability → PA_DL_PAUSE → Burst TX → WaitCnf → Check cnf → Configure MODULEs → End TX Burst → WaitEoB） | §5.7.12.2.1 |
| 2 | Remote PA: Idle | Remote PA: WaitEoB | 与 Figure 46 相同的对端流程（Idle → Check Capability → PA_DL_PAUSE → Burst TX → Configure MODULEs → WaitEoB） | §5.7.12.2.1 |
| 3 | Local PA: WaitEoB | Local PA: Req Adapt TX | 仅出向（forward）Lane 需要 ADAPT，PA 发起 M-LANE-AdaptStart.request | §5.7.12.4 |
| 4 | Local PA: Req Adapt TX | Local PA: TX Adapt | M-LANE-AdaptStart.request / confirm | §5.7.12.4.1 |
| 5 | Local PA: TX Adapt | Local PA: Wait for Adapt Complete Ind from M-TX | 仅等本端 M-TX 的 M-LANE-AdaptComplete.indication（本端 M-RX 不做 ADAPT） | §5.7.12.4、§5.7.12.4.1 |
| 6 | Local PA: Wait for Adapt Complete Ind from M-TX | Local PA: Idle（经 PA_DL_RESUME.ind） | 收到 M-TX 的 M-LANE-AdaptComplete.indication 后发 PA_DL_RESUME.ind 与 PA_LM_PWR_MODE_CHANGED.ind(PWR_LOCAL) | §5.7.12.4.1 |
| 7 | Remote PA: TX Adapt | Remote PA: Wait for Adapt Complete Ind from M-RX | 对端（入向方向）只等 M-RX 的 M-LANE-AdaptComplete.indication | §5.7.12.4、§5.7.12.4.1 |
| 8 | Remote PA: Wait for Adapt Complete Ind from M-RX | Remote PA: Idle（经 PA_DL_RESUME.ind） | 收到 M-RX 的 M-LANE-AdaptComplete.indication 后发 PA_DL_RESUME.ind 与 PA_LM_PWR_MODE_CHANGED.ind(PWR_REMOTE) | §5.7.12.4.1 |
| 9 | ADAPT 阶段 | （超时） | 入向 ADAPT 侧由 PA 在 PA_SaveConfigTime 起点启动 PACP_REQUEST_TIMER（10 ms）；到期则 PA_LM_PWR_MODE_CHANGED.ind(PWR_FATAL_ERROR) | §5.7.12.4、§5.7.12.4.1 |

备注:
- 图内远端（Remote PA）一侧没有 `Req Adapt TX` / `TX Adapt` 之外的出向 ADAPT 请求，只在 M-RX 侧等 `Wait for Adapt Complete Ind from M-RX`；这与 §5.7.12.4「If the ADAPT is only applicable to inbound communication, then the RxLane field of PACP_PWR_req may have ...」的对称写法一致。箭头方向已视读确认。
- §5.7.12.4 规定「If ADAPT is only requested on outbound data Lanes, the PA layer waits for an M-LANE-AdaptComplete.indication from the M-TX. If ADAPT is only requested on inbound data Lanes, the PA layer waits for an M-LANE-AdaptComplete.indication from the M-RX.」——上表 #5 与 #7 即该规则的图示。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | It also shows the Power Mode Change process when PACP_PWR_req has asymmetric settings. |
| 2 | Local DME |
| 3 | Local PA |
| 4 | Remote PA |
| 5 | Remote DME |
| 6 | Idle |
| 7 | PA_LM_SET.req (PA_PWRMode, x) |
| 8 | Check Capability |
| 9 | PA_LM_SET.cnf_L (SUCCESS) |
| 10 | PA_DL_PAUSE |
| 11 | Burst TX |
| 12 | PACP_REQUEST_TIMER |
| 13 | PACP_PWR_req |
| 14 | Check Capability |
| 15 | WaitCnf |
| 16 | PA_LM_PWR_MODE.ind |
| 17 | PA_LM_PWR_MODE.rsp_L |
| 18 | PA_DL_PAUSE |
| 19 | Burst TX |
| 20 | Configure MODULEs |
| 21 | PACP_PWR_cnf |
| 22 | WaitEoB |
| 23 | PACP_REQUEST_TIMER |
| 24 | Check cnf |
| 25 | PA_LM_PWR_MODE.ind |
| 26 | PA_LM_PWR_MODE.rsp_L |
| 27 | Configure MODULEs |
| 28 | End TX Burst |
| 29 | PACP_REQUEST_TIMER |
| 30 | WaitEoB |
| 31 | End TX Burst |
| 32 | PACP_REQUEST_TIMER |
| 33 | PACP_REQUEST_TIMER |
| 34 | Req Adapt TX |
| 35 | TX Adapt |
| 36 | Wait for Adapt Complete Ind |
| 37 | Wait for Adapt Complete Ind |
| 38 | from M-TX |
| 39 | from M-RX |
| 40 | PACP_REQUEST_TIMER |
| 41 | PA_DL_RESUME.ind |
| 42 | PA_LM_PWR_MODE_CHANGED.ind |
| 43 | (PWR_REMOTE) |
| 44 | (PWR_LOCAL) |
| 45 | Idle |



## Figure 49 — Serial Line View of Power Mode Change Using PACP_PWR_req and

- 图号: Figure 49
- 类型: 框图
- 所属章节: 5.7.12
- 图片: images/fig-49.png
- PDF 页: 131
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Here on PA_DL_RESUME.ind followed |
| 2 | by PA_LM_PWR_MODE_CHANGED.ind |
| 3 | to be issued |
| 4 | DIF-N for |
| 5 | DIF-N |
| 6 | ADAPT Sequence for |
| 7 | PACP_PWR_req |
| 8 | PA_SaveConfigTime |
| 9 | PA_StallNoConfigTime |
| 10 | TX_HS_ADAPT_LENGTH |
| 11 | DIF-N for |
| 12 | ADAPT Sequence for Peer |
| 13 | DIF-N |
| 14 | PACP_PWR_cnf |
| 15 | PA_SaveConfigTime |
| 16 | TX_HS_ADAPT_LENGTH |
| 17 | PA_StallNoConfigTime |
| 18 | Adapt can end at different time |
| 19 | Adapt starts after |
| 20 | Configure M-TX & M-RX |
| 21 | based on TX_HS_ADAPT_LENGTH |
| 22 | PA_SaveConfigTime |
| 23 | for HS-G4 |
| 24 | used by local and remote |
| 25 | expiry |



## Figure 50 — Unsuccessful PowerMode Change with PWR_FATAL_ERROR

- 图号: Figure 50
- 类型: 状态机
- 所属章节: 5.7.12
- 图片: images/fig-50.png
- PDF 页: 136
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `Idle`, `PA_DL_PAUSE`, `Burst TX`, `WaitCnf`, `Check Capability`, `Configure MODULEs`, `WaitEoB`, `End TX Burst`（Local PA 与 Remote PA 两条生命线上的框；另以 PA_DL_RESUME.ind 标注恢复事件，以 M-CTRL-LINE-RESET 标注 LINE-RESET）

转换关系（已依正文校正，2026-09-24）: 见下表。本图无独立状态转换表，以 §5.7.12.6「Error Recovery」的 5 步描述为准（该节明确「Figure 50 shows the relevant part for one example of an unsuccessful case of a PowerMode change attempt, and it is used here as the basis for the description」）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Local PA: Idle | Local PA: PA_DL_PAUSE | PA_LM_SET.req(PA_PWRMode, x) 被接受后向 DL 申请暂停 | §5.7.12.2.1 |
| 2 | Local PA: PA_DL_PAUSE | Local PA: Burst TX | DL 允许后开始 Burst，并发送 PACP_PWR_req；PACP_REQUEST_TIMER 置 PA_PACPReqTimeout | §5.7.12.6（step 1） |
| 3 | Local PA: Burst TX | Local PA: WaitCnf | 已发出 PACP_PWR_req，等待 PACP_PWR_cnf | §5.7.12.6（step 1） |
| 4 | Local PA: WaitCnf | Local PA: WaitCnf（重发） | PACP_REQUEST_TIMER 到期仍未收到有效 PACP_PWR_cnf：发 deskew pattern 后重发 PACP_PWR_req，timer 重新置 PA_PACPReqTimeout | §5.7.12.6（step 2） |
| 5 | Local PA: WaitCnf | Local PA: WaitCnf（LINE-RESET 后重发） | 再次超时：先发 LINE-RESET，再带 LINE-RESET request flag 重发 PACP_PWR_req，timer 置 PA_PACPReqTimeout + TLINE-RESET | §5.7.12.6（step 3） |
| 6 | Local PA: WaitCnf | Local PA: End TX Burst | 超时或 PACP_PWR_cnf 的 Status != PWR_OK：放弃请求并关闭 Burst | §5.7.12.6（step 4） |
| 7 | Local PA: End TX Burst | Local PA: WaitEoB | 关闭出向 Burst 后进入等待对端结束 Burst | §5.7.12.6（step 4） |
| 8 | Local PA: WaitEoB | Local PA: Idle（经 PA_DL_RESUME.ind） | 关闭 Burst 后上报 PA_LM_PWR_MODE_CHANGED.ind(PWR_FATAL_ERROR) 给本地 DME | §5.7.12.6（step 4） |
| 9 | Local PA: WaitEoB | Local PA: Idle（经 PA_DL_RESUME.ind） | 若收到 PWR_OK 的 PACP_PWR_cnf：关闭 Burst，PACP_REQUEST_TIMER 置 PA_PACPReqEoBTimeout；对端未在该期间关闭 Burst 则同样上报 PWR_FATAL_ERROR | §5.7.12.6（step 5） |
| 10 | Remote PA: Idle | Remote PA: WaitEoB（Check Capability → PA_DL_PAUSE → Burst TX → Configure MODULEs → WaitEoB） | 对端按收到的 PACP_PWR_req 走 Figure 46 的对端流程 | §5.7.12.2.1 |
| 11 | Remote PA: WaitEoB | Remote PA: End TX Burst | 检测到入向 Burst 结束，关闭出向 Burst | §5.7.12.2.1 |
| 12 | Remote PA: 各阶段 | Remote PA: 重新 Check Capability / Configure MODULEs / WaitEoB | 每次收到重发的 PACP_PWR_req（含 deskew、LINE-RESET 后的重发）都重新走检查与配置流程 | §5.7.12.6（step 2、step 3） |

备注:
- 图内 Local 侧只在超时路径上重复出现 `WaitCnf` 框（对应 §5.7.12.6 step 2、step 3 的两次重发）；`Deskew, PACP_PWR_req` 与 `M-CTRL-LINE-RESET` 是图内对重发内容的标注。箭头方向已视读确认。
- 图内最终以 PA_LM_PWR_MODE_CHANGED.ind(PWR_FATAL_ERROR) 通知本地 DME、以 (PWR_REMOTE) 通知对端 DME，与 §5.7.12.6 step 4「pass PA_LM_PWR_MODE_CHANGED.ind(PWR_FATAL_ERROR) to the DME」一致。
- §5.7.12.6 明确「Transfers after LINE-RESET use the PWM-G1 1-Lane configuration until the PA layer can reestablish the current Power Mode」；图内 M-CTRL-LINE-RESET 之后的框即该阶段。
- 图内未画 PA_LM_PWR_MODE.ind / rsp_L 的 UserData 交换细节（见 §5.7.12.5）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Local DME |
| 2 | Local PA |
| 3 | Remote PA |
| 4 | Remote DME |
| 5 | PA_DL_PAUSE |
| 6 | Burst TX |
| 7 | PACP_REQUEST_TIMER |
| 8 | PACP_PWR_req |
| 9 | Check Capability |
| 10 | WaitCnf |
| 11 | PA_LM_PWR_MODE.ind |
| 12 | PA_LM_PWR_MODE.rsp_L |
| 13 | PA_DL_PAUSE |
| 14 | Burst TX |
| 15 | Configure MODULEs |
| 16 | PACP_PWR_cnf |
| 17 | WaitEoB |
| 18 | PACP_REQUEST_TIMER |
| 19 | PACP_REQUEST_TIMER |
| 20 | Deskew, PACP_PWR_req |
| 21 | Check Capability |
| 22 | PA_LM_PWR_MODE.ind |
| 23 | WaitCnf |
| 24 | PA_LM_PWR_MODE.rsp_L |
| 25 | Configure MODULEs |
| 26 | Deskew,PACP_PWR_cnf |
| 27 | PACP_REQUEST_TIMER |
| 28 | WaitEoB |
| 29 | PA_LM_PWR_MODE.ind |
| 30 | PA_LM_PWR_MODE.rsp_L |
| 31 | End TX Burst |
| 32 | PACP_REQUEST_TIMER |
| 33 | WaitEoB |
| 34 | End TX Burst |
| 35 | PACP_REQUEST_TIMER |
| 36 | PA_DL_RESUME.ind |
| 37 | M-CTRL-LINE-RESET |
| 38 | PACP_REQUEST_TIMER |
| 39 | PA_LM_PWR_MODE_CHANGED.ind |
| 40 | PACP_PWR_req |
| 41 | (PWR_REMOTE) |
| 42 | M-CTRL-LINE-RESET |
| 43 | Check Capability |
| 44 | PA_LM_PWR_MODE.ind |
| 45 | WaitCnf |
| 46 | PA_LM_PWR_MODE.rsp_L |
| 47 | PA_DL_PAUSE |
| 48 | Burst TX |
| 49 | Configure MODULEs |
| 50 | PACP_PWR_cnf |
| 51 | WaitEoB |
| 52 | PACP_REQUEST_TIMER |
| 53 | PA_DL_RESUME.ind |
| 54 | PA_LM_PWR_MODE_CHANGED.ind |
| 55 | (PWR_FATAL_ERROR) |
| 56 | Idle |



## Figure 51 — Entering Hibernate (After Link Startup)

- 图号: Figure 51
- 类型: 状态机
- 所属章节: 5.7.13
- 图片: images/fig-51.png
- PDF 页: 138
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `Idle`, `PA_DL_PAUSE`, `Burst TX`, `WaitCnf`, `Configure MODULEs`, `End TX Burst`, `WaitEoB`, `LinkHibernate`（Local PA 与 Remote PA 两条生命线上的框；另以 PA_DL_RESUME.ind 标注恢复事件）

转换关系（已依正文校正，2026-09-24）: 见下表。本图无独立状态转换表，以 §5.7.13.1 为准（该节明确「The procedure is depicted in Figure 51」，并说明「Internally, the PA Layer shall use the same Link Configuration procedure as specified in Section 5.7.12 ... with the following modifications」）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Local PA: Idle | Local PA: PA_DL_PAUSE | 收到 DME 的 PA_LM_HIBERNATE_ENTER.req；PA 层不忙时回 PA_LM_HIBERNATE_ENTER.cnf_L(SUCCESS)，随后向 DL 申请暂停 | §5.7.13.1 |
| 2 | Local PA: PA_DL_PAUSE | Local PA: Burst TX | DL 允许后开始 Burst，发出 PACP_PWR_req | §5.7.13.1、§5.7.12.2.1 |
| 3 | Local PA: Burst TX | Local PA: WaitCnf | 发出 PACP_PWR_req，启动 PACP_REQUEST_TIMER | §5.7.12.2.1 |
| 4 | Local PA: WaitCnf | Local PA: Configure MODULEs | 收到 PACP_PWR_cnf 后配置本地 PHY；本次操作不使用 UserData（PACP_PWR_req/cnf 的 UserDataValid = 0，PA 层跳过向 DME 交付数据） | §5.7.13.1、§5.7.12.5 |
| 5 | Local PA: Configure MODULEs | Local PA: End TX Burst | 配置完成（对所有活动 M-TX 置 TX_HIBERN8_Control = ENTER，对所有活动 M-RX 置 RX_Enter_HIBERN8 = YES，其它属性不设） | §5.7.13.1 |
| 6 | Local PA: End TX Burst | Local PA: WaitEoB | 关闭出向 Burst，等待对端关闭 Burst | §5.7.12.2.1 |
| 7 | Local PA: WaitEoB | Local PA: LinkHibernate | 对端结束 Burst 后发 PA_DL_RESUME.ind 给 DL，并上报 PA_LM_HIBERNATE_ENTER.ind(PWR_LOCAL) 给本地 DME | §5.7.13.1 |
| 8 | Remote PA: Idle | Remote PA: WaitEoB（PA_DL_PAUSE → Burst TX → Configure MODULEs → WaitEoB） | 收到有效 PACP_PWR_req 后按 Link Configuration 的对端流程处理（不做能力检查） | §5.7.13.1、§5.7.12.2.1 |
| 9 | Remote PA: WaitEoB | Remote PA: End TX Burst | 检测到入向 Burst 结束，关闭出向 Burst | §5.7.12.2.1 |
| 10 | Remote PA: End TX Burst | Remote PA: LinkHibernate | 发 PA_DL_RESUME.ind 给对端 DL，并上报 PA_LM_HIBERNATE_ENTER.ind(PWR_REMOTE) 给对端 DME | §5.7.13.1 |

备注:
- 图内 Local PA 与 Remote PA 两侧都没有 `Check Capability` 框，与 §5.7.13.1「Entering hibernate never fails due to invalid configuration or capability checking」一致。箭头方向已视读确认。
- 进入成功后双向 Link 处于 HIBERNATE_STATE、M-PHY MODULE 处于 HIBERN8；除 Logical Lane 0 外，M-RX 的 squelch detection 可关闭以省电（§5.7.13.1）。
- 若 Link Startup Sequence 尚未开始，PA_LM_HIBERNATE_ENTER.req 不被执行，PA 层返回 PA_LM_HIBERNATE_ENTER.cnf_L(FAILURE)（§5.7.13.1）；本图描述的是 Link Startup 之后的正常流程（图题即「After Link Startup」）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Local DME |
| 2 | Local PA |
| 3 | Remote PA |
| 4 | Remote DME |
| 5 | Idle |
| 6 | Idle |
| 7 | PA_LM_HIBERNATE_ENTER.req |
| 8 | PA_LM_HIBERNATE_ENTER.cnf_L |
| 9 | PA_DL_PAUSE |
| 10 | Burst TX |
| 11 | PACP_REQUEST_TIMER |
| 12 | PACP_PWR_req |
| 13 | WaitCnf |
| 14 | PA_DL_PAUSE |
| 15 | Burst TX |
| 16 | Configure MODULEs |
| 17 | PACP_PWR_cnf |
| 18 | PACP_REQUEST_TIMER |
| 19 | WaitEoB |
| 20 | Configure MODULEs |
| 21 | End TX Burst |
| 22 | PACP_REQUEST_TIMER |
| 23 | WaitEob |
| 24 | End TX Burst |
| 25 | PACP_REQUEST_TIMER |
| 26 | PA_DL_RESUME.ind |
| 27 | PA_LM_HIBERNATE_ENTER.ind |
| 28 | (PWR_LOCAL) |
| 29 | (PWR_REMOTE) |
| 30 | LinkHibernate |



## Figure 52 — Exiting Hibernate (After Link Startup)

- 图号: Figure 52
- 类型: 状态机
- 所属章节: 5.7.13
- 图片: images/fig-52.png
- PDF 页: 141
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `LinkHibernate`, `HIBERN8`, `SLEEP/STALL`, `Configure M-TX`, `WaitTActive`, `WaitRsp`, `WaitTActivate`, `WaitRxWake`, `Idle`（Local PA / Local M-RX / Remote M-RX / Remote PA 四条生命线上的框）

转换关系（已依正文校正，2026-09-24）: 见下表。本图无独立状态转换表，以 §5.7.13.3「Exiting Hibernate」的过程描述为准（该节末句明确「Exiting hibernate is depicted in Figure 52」）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Local PA: LinkHibernate | Local PA: Configure M-TX | 收到 DME 的 PA_LM_HIBERNATE_EXIT.req，回 PA_LM_HIBERNATE_EXIT.cnf_L；把所有活动 M-TX 的 TX_HIBERN8_Control 置 EXIT，M-TX 开始向 Lane 驱动 DIF-N | §5.7.13.3 |
| 2 | Local PA: Configure M-TX | Local PA: WaitTActive | 等待 PA_TActivate | §5.7.13.3 |
| 3 | Local PA: WaitTActive | Local PA: WaitRxWake | PA_TActivate 到期后启动 WAIT_HIBERN8EXIT_TIMER（置 PA_PeerWakeTimeout） | §5.7.13.3 |
| 4 | Remote M-RX: HIBERN8 | Remote M-RX: SLEEP/STALL | 对端 M-RX 检测到 DIF-N 后唤醒，并向对端 PA 发 M-LANE-HIBERN8Exit.indication | §5.7.13.3 |
| 5 | Remote PA: LinkHibernate | Remote PA: WaitRsp | 收到 M-LANE-HIBERN8Exit.indication，向对端 DME 发 PA_LM_PRE_HIBERNATE_EXIT.ind，等待 PA_LM_PRE_HIBERNATE_EXIT.rsp_L | §5.7.13.3 |
| 6 | Remote PA: WaitRsp | Remote PA: Configure M-TX | 收到 PA_LM_PRE_HIBERNATE_EXIT.rsp_L 后唤醒对端 M-TX（TX_HIBERN8_Control = EXIT，驱动 DIF-N） | §5.7.13.3 |
| 7 | Remote PA: Configure M-TX | Remote PA: WaitTActivate | 对端 PA TX 启动置为 PA_TActivate 的定时器 | §5.7.13.3 |
| 8 | Remote PA: WaitTActivate | Remote PA: Idle | 定时器到期（hibernate 结束），向对端 DME 发 PA_LM_HIBERNATE_EXIT.ind(PWR_REMOTE) | §5.7.13.3 |
| 9 | Local M-RX: HIBERN8 | Local M-RX: SLEEP/STALL | 本地 M-RX 检测到 DIF-N 后唤醒，并向本地 PA 发 M-LANE-HIBERN8Exit.indication | §5.7.13.3 |
| 10 | Local PA: WaitRxWake | Local PA: Idle | 收到 M-LANE-HIBERN8Exit.indication 后停止 WAIT_HIBERN8EXIT_TIMER，向本地 DME 发 PA_LM_HIBERNATE_EXIT.ind(PWR_LOCAL) | §5.7.13.3 |
| 11 | Local PA: WaitRxWake | （超时） | 若 WAIT_HIBERN8EXIT_TIMER 到期，hibernate 退出失败，向本地 DME 发 PA_LM_HIBERNATE_EXIT.ind(PWR_FATAL_ERROR)，此时 Link 处于未知、可能不可用状态 | §5.7.13.3 |

备注:
- 图内 `SLEEP/STALL` 是 M-RX 在检测 DIF-N 期间的 LINE 状态标注（M-PHY 侧），不是 PA 状态框；PA 侧的框为 LinkHibernate / Configure M-TX / WaitTActive / WaitRsp / WaitTActivate / WaitRxWake / Idle。箭头方向已视读确认。
- 退出后 Link 使用休眠前生效的配置（PA_LM_HIBERNATE_EXIT.ind 指示 Link 已恢复），保留的状态信息见 §5.7.13.2。
- §5.7.13.3 规定若 Link Startup Sequence 尚未开始，PA_LM_HIBERNATE_EXIT.req 会跳过唤醒流程（不驱动 DIF-N、也不等入向 DIF-N）；本图描述的是 Link Startup 之后的正常退出流程（图题即「After Link Startup」）。
- 图内未画 PA_LM_PRE_HIBERNATE_EXIT.ind/rsp_L 期间 DL/N/T 层的准备细节（见 §9.5.2）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Local DME |
| 2 | Local PA |
| 3 | Local M-RX |
| 4 | Remote M-RX |
| 5 | Remote PA |
| 6 | Remote DME |
| 7 | LinkHibernate |
| 8 | HIBERN8 |
| 9 | LinkHibernate |
| 10 | PA_LM_HIBERNATE_EXIT.req |
| 11 | PA_LM_HIBERNATE_EXIT.cnf_L |
| 12 | Configure M-TX |
| 13 | (DIF-N) |
| 14 | M-LANE-HIBERN8Exit.ind |
| 15 | PA_TActivate |
| 16 | PA_LM_PRE_HIBERNATE_EXIT.ind |
| 17 | WaitTActive |
| 18 | SLEEP/STALL |
| 19 | WaitRsp |
| 20 | PA_LM_PRE_HIBERNATE_EXIT.rsp_L |
| 21 | PA_PeerWakeTimeout |
| 22 | WaitRxWake |
| 23 | Configure M-TX |
| 24 | (DIF-N) |
| 25 | PA_TActivate |
| 26 | M-LANE-HIBERN8Exit.ind |
| 27 | WaitTActivate |
| 28 | SLEEP/STALL |
| 29 | Idle |
| 30 | Idle |
| 31 | PA_LM_HIBERNATE_EXIT.ind |
| 32 | PA_LM_HIBERNATE_EXIT.ind |
| 33 | (PWR_LOCAL) |
| 34 | (PWR_REMOTE) |



## Figure 53 — Data Link Layer SAP Model

- 图号: Figure 53
- 类型: 结构图
- 所属章节: 6
- 图片: images/fig-53.png
- PDF 页: 159
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | provided to the Device Management Entity (DME) for configuration and control purposes. |
| 2 | Network Layer (L3) |
| 3 | Device |
| 4 | Management |
| 5 | DL_TC0 |
| 6 | DL_TC1 |
| 7 | Entity |
| 8 | SAP |
| 9 | Management Plane |
| 10 | Data Plane |
| 11 | (DME) |
| 12 | DL_LM |
| 13 | SAP |
| 14 | DL_LM Entity |
| 15 | TC0 Entity |
| 16 | TC1 Entity |
| 17 | DL_ |
| 18 | MIB |
| 19 | Data Link Layer (L2) |



## Figure 54 — Control and Data Frames Taxonomy

- 图号: Figure 54
- 类型: 框图
- 所属章节: 6.5
- 图片: images/fig-54.png
- PDF 页: 176
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | represent a family of Frames. |
| 2 | Data Link Layer |
| 3 | Frames |
| 4 | Data Frames |
| 5 | Control Frames |
| 6 | (TCx) |
| 7 | Acknowledgement |
| 8 | Negative |
| 9 | Traffic Class 0 |
| 10 | Traffic Class 1 |
| 11 | and Flow Control |
| 12 | Acknowledgement |
| 13 | Data Frames (TC0) |
| 14 | Data Frames (TC1) |
| 15 | Control (NAC) Frames |
| 16 | (AFCx) Frames |
| 17 | Traffic Class 0 |
| 18 | Traffic Class 1 |
| 19 | AFC (AFC0) Frames |
| 20 | AFC (AFC1) Frames |



## Figure 55 — Data Link Layer Data Symbol

- 图号: Figure 55
- 类型: 框图
- 所属章节: 6.5.1
- 图片: images/fig-55.png
- PDF 页: 177
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Adapter Layer as a data symbol. The identification bit (bit16) is not passed via the Service Primitive. |
| 2 | Data |



## Figure 56 — Control Symbol Definition

- 图号: Figure 56
- 类型: 框图
- 所属章节: 6.5.2
- 图片: images/fig-56.png
- PDF 页: 177
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | for different control symbols. |
| 2 | ESC_DL |
| 3 | Parameter |
| 4 | Ctrl Symbol Type |



## Figure 57 — Data Frame with Even Number of DL_SDU Bytes

- 图号: Figure 57
- 类型: 状态机
- 所属章节: 6.5.3
- 图片: images/fig-57.png
- PDF 页: 180
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | ESC_DL |
| 2 | SOF |
| 3 | TC |
| 4 | Reserved |
| 5 | DL_SDU – Byte 0 |
| 6 | DL_SDU – Byte 1 |
| 7 | . |
| 8 | . |
| 9 | . |
| 10 | DL_SDU – Byte n-2 (n <= DL_MTU) |
| 11 | DL_SDU – Byte n-1 (n <= DL_MTU) |
| 12 | ESC_DL |
| 13 | EOF_EVEN |
| 14 | Frame Seq. Number |
| 15 | CCITT CRC-16 |



## Figure 58 — Data Frame with Odd Number of DL_SDU Bytes

- 图号: Figure 58
- 类型: 状态机
- 所属章节: 6.5.3
- 图片: images/fig-58.png
- PDF 页: 180
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | to the upper layer. |
| 2 | ESC_DL |
| 3 | SOF |
| 4 | TC |
| 5 | Reserved |
| 6 | DL_SDU – Byte 0 |
| 7 | DL_SDU – Byte 1 |
| 8 | . |
| 9 | . |
| 10 | . |
| 11 | DL_SDU – Byte n-1 (n <= DL_MTU) |
| 12 | Padding Byte = 0x00 |
| 13 | ESC_DL |
| 14 | EOF_ODD |
| 15 | Frame Seq. Number |
| 16 | CCITT CRC-16 |



## Figure 59 — Data Frame with Preemption

- 图号: Figure 59
- 类型: 状态机
- 所属章节: 6.5.3
- 图片: images/fig-59.png
- PDF 页: 181
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | by a NAC Control Frame. The continuation of the preempted Frame is marked by the COF control symbol. |
| 2 | ESC_DL |
| 3 | SOF |
| 4 | TC |
| 5 | Reserved |
| 6 | DL_SDU – Byte 0 |
| 7 | DL_SDU – Byte 1 |
| 8 | . |
| 9 | . |
| 10 | . |
| 11 | DL_SDU – Byte x-2 |
| 12 | DL_SDU – Byte x-1 |
| 13 | ESC_DL |
| 14 | NAC |
| 15 | Reserved |
| 16 | RReq |
| 17 | CCITT CRC-16 |
| 18 | ESC_DL |
| 19 | COF |
| 20 | TC |
| 21 | Reserved |
| 22 | DL_SDU – Byte (x) |
| 23 | DL_SDU – Byte (x+1) |
| 24 | . |
| 25 | . |
| 26 | . |
| 27 | DL_SDU – Byte n-2 (n <= DL_MTU) |
| 28 | DL_SDU – Byte n-1 (n <= DL_MTU) |
| 29 | ESC_DL |
| 30 | EOF_EVEN |
| 31 | Frame Seq. Number |
| 32 | CCITT CRC-16 |



## Figure 60 — AFC Frame

- 图号: Figure 60
- 类型: 框图
- 所属章节: 6.5.4
- 图片: images/fig-60.png
- PDF 页: 182
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 60. |
| 2 | ESC_DL |
| 3 | AFC |
| 4 | TC |
| 5 | CReq |
| 6 | Reserved |
| 7 | Frame Seq. Number |
| 8 | Reserved |
| 9 | Credit Value |
| 10 | CCITT CRC-16 |



## Figure 61 — NAC Frame

- 图号: Figure 61
- 类型: 框图
- 所属章节: 6.5.4
- 图片: images/fig-61.png
- PDF 页: 183
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | bit to request the peer to reinitialize its TX PHY. |
| 2 | ESC_DL |
| 3 | NAC |
| 4 | Reserved |
| 5 | RReq |
| 6 | CCITT CRC-16 |



## Figure 62 — Composition of PDU with Even Length DL_SDU

- 图号: Figure 62
- 类型: 状态机
- 所属章节: 6.6.1-6.6.4
- 图片: images/fig-62.png
- PDF 页: 183
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | even DL_SDU length. |
| 2 | Upper Layer PDU – Traffic Class X |
| 3 | SOF |
| 4 | DL-SDU – Traffic Class X |
| 5 | EOF |
| 6 | CRC |
| 7 | Data Link Layer Frame |



## Figure 63 — Composition with Preemption (Traffic Class Y > X)

- 图号: Figure 63
- 类型: 框图
- 所属章节: 6.6.1-6.6.4
- 图片: images/fig-63.png
- PDF 页: 184
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | the quick transmission by the high-priority Frame. Both Frames have even DL_SDU lengths. |
| 2 | Upper Layer PDU – Traffic Class Y |
| 3 | Upper Layer PDU – Traffic Class X |
| 4 | Upper Layer PDU – TC X (Part 1) |
| 5 | Upper Layer PDU – Traffic Class Y |
| 6 | Upper Layer PDU – TC X (Part 2) |
| 7 | SOF |
| 8 | DL_SDU – Traffic Class X (Part 1) |
| 9 | SOF |
| 10 | DL_SDU – Traffic Class Y |
| 11 | EOF CRC COF DL_SDU – Traffic Class X (Part 2) EOF CRC |
| 12 | DL Layer Frame – Traffic Class X (Part 1) |
| 13 | DL Layer Frame – Traffic Class Y |
| 14 | DL Layer Frame – Traffic Class X (Part 2) |



## Figure 64 — Decomposition with Even Length DL_SDU

- 图号: Figure 64
- 类型: 状态机
- 所属章节: 6.6.1-6.6.4
- 图片: images/fig-64.png
- PDF 页: 185
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Data Link Layer Frame – Traffic Class X |
| 2 | SOF |
| 3 | DL_SDU – Traffic Class X |
| 4 | EOF |
| 5 | CRC |
| 6 | Upper Layer PDU – Traffic Class X |



## Figure 65 — Decomposition with Preemption

- 图号: Figure 65
- 类型: 框图
- 所属章节: 6.6.1-6.6.4
- 图片: images/fig-65.png
- PDF 页: 185
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | mentioned rules for correctness are fulfilled. Figure 65 shows the decomposition with preemption. |
| 2 | DL Layer Frame – Traffic Class X (Part 1) |
| 3 | DL Layer Frame – Traffic Class Y |
| 4 | DL Layer Frame – Traffic Class X (Part 2) |
| 5 | SOF DL_SDU – Traffic Class X (Part 1) |
| 6 | SOF |
| 7 | DL_SDU – Traffic Class Y |
| 8 | EOF CRC |
| 9 | COF |
| 10 | DL_SDU – Traffic Class X (Part 2) |
| 11 | EOF CRC |
| 12 | Upper Layer PDU – Traffic Class X |
| 13 | Upper Layer PDU – Traffic Class Y |



## Figure 66 — Generation of PA_DL_PAUSE.rsp_L Example

- 图号: Figure 66
- 类型: 结构图
- 所属章节: 6.6.5-6.6.6
- 图片: images/fig-66.png
- PDF 页: 187
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | AFC or NAC Frames, the Data Link Layer shall immediately generate a PA_DL_PAUSE.rsp_L. |
| 2 | TC0 |
| 3 | TC1 |
| 4 | Promoted AFC |
| 5 | SOF |
| 6 | TC0 |
| 7 | A TC1 Frame preempts the |
| 8 | #0 |
| 9 | ongoing TC0 Frame |
| 10 | SOF |
| 11 | PA_DL_PAUSE.ind is |
| 12 | TC1 |
| 13 | received: no new Frame is |
| 14 | #0 |
| 15 | sent. Timers are stopped. |
| 16 | AFC |
| 17 | TC1 |
| 18 | CRC |
| 19 | AFC |
| 20 | Promoted AFC Frames are |
| 21 | TC0 |
| 22 | sent and TC1 Frame is |
| 23 | CRC |
| 24 | resumed |
| 25 | COF |
| 26 | TC1 |
| 27 | PA_DL_PAUSE.rsp_L |
| 28 | #0 |
| 29 | The TC1 Frame is sent and |
| 30 | EOF |
| 31 | the TC0 Frame resumes |
| 32 | CRC |
| 33 | COF |
| 34 | TC0 |
| 35 | PA_DL_PAUSE.rsp_L |
| 36 | PA_DL_PAUSE.rsp_L is |
| 37 | #0 |
| 38 | generated at the latest at this |
| 39 | EOF |
| 40 | point |
| 41 | CRC |



## Figure 67 — Message Sequence Chart for Flow Control Register Changes After Boot Up

- 图号: Figure 67
- 类型: 时序图
- 所属章节: 6.6.7
- 图片: images/fig-67.png
- PDF 页: 193
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Local TX |
| 2 | Remote RX |
| 3 | Remote TX |
| 4 | Local RX |
| 5 | R=0 |
| 6 | U=0 |
| 7 | PU=0 |
| 8 | A=16 |
| 9 | PA=0 |
| 10 | S=0 |
| 11 | R=0 |
| 12 | U=0 |
| 13 | PU=0 |
| 14 | A=16 |
| 15 | PA=0 |
| 16 | S=0 |
| 17 | AFC |
| 18 | TC0 |
| 19 | AFC |
| 20 | 0#31 |
| 21 | TC0 |
| 22 | CV16 |
| 23 | 0#31 |
| 24 | A=16 |
| 25 | PA=0 |
| 26 | S=16 |
| 27 | CRC |
| 28 | CV16 |
| 29 | CRC |
| 30 | R=16 |
| 31 | U=0 |
| 32 | PU=0 |
| 33 | SOF |
| 34 | TC0 |
| 35 | SOF |
| 36 | #0 |
| 37 | TC0 |
| 38 | R=16 |
| 39 | U=8 |
| 40 | PU=0 |
| 41 | #0 |
| 42 | EOF |
| 43 | Local upper layer reads 256 |
| 44 | CRC |
| 45 | EOF |
| 46 | bytes (8 credits) from buffer |
| 47 | CRC |
| 48 | SOF |
| 49 | A=24 |
| 50 | PA=0 |
| 51 | S=16 |
| 52 | TC0 |
| 53 | SOF |
| 54 | #1 |
| 55 | TC0 |
| 56 | R=16 |
| 57 | U=14 PU=26 |
| 58 | #1 |
| 59 | EOF |
| 60 | Local upper layer reads 212 bytes |
| 61 | CRC |
| 62 | EOF |
| 63 | (6 credits + 20 bytes) from buffer |
| 64 | CRC |
| 65 | SOF |
| 66 | A=30 PA=20 S=16 |
| 67 | TC0 |
| 68 | SOF |
| 69 | #2 |
| 70 | TC0 |
| 71 | R=16 |
| 72 | U=15 PU=26 |
| 73 | #2 |
| 74 | EOF |
| 75 | Local upper layer reads 38 bytes |
| 76 | CRC |
| 77 | EOF |
| 78 | (1 credit + 6 bytes) from buffer |
| 79 | CRC |
| 80 | A=31 PA=26 S=16 |
| 81 | AFC |
| 82 | TC0 |
| 83 | AFC |
| 84 | 0#2 |
| 85 | TC0 |
| 86 | CV31 |
| 87 | 0#2 |
| 88 | A=31 PA=26 S=31 |
| 89 | CRC |
| 90 | CV31 |
| 91 | CRC |
| 92 | R=31 |
| 93 | U=15 PU=26 |
| 94 | SOF |
| 95 | TC0 |
| 96 | SOF |
| 97 | #3 |
| 98 | TC0 |
| 99 | R=31 |
| 100 | U=16 |
| 101 | PU=0 |
| 102 | #3 |
| 103 | EOF |
| 104 | Local upper layer reads 6 bytes |
| 105 | CRC |
| 106 | EOF |
| 107 | from buffer |
| 108 | CRC |
| 109 | A=32 |
| 110 | PA=0 |
| 111 | S=31 |



## Figure 68 — Variation of Credits During Data Transmission Example

- 图号: Figure 68
- 类型: 结构图
- 所属章节: 6.6.7
- 图片: images/fig-68.png
- PDF 页: 194
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Flow Control Operation at TX |
| 2 | Credits |
| 3 | received in |
| 4 | AFC Frame |
| 5 | AFC frame |
| 6 | Credits consumption during |
| 7 | data transmission |
| 8 | Credits |
| 9 | received in |
| 10 | AFC Frame |
| 11 | AFC frame |
| 12 | Credits consumption during |
| 13 | Variation of |
| 14 | Credits consumption |
| 15 | data transmission |
| 16 | during data |
| 17 | credits |
| 18 | transmission |
| 19 | Reset state; |
| 20 | no credits |
| 21 | available |
| 22 | T0 |
| 23 | T1 |
| 24 | T2 |
| 25 | T3 |
| 26 | T4 |
| 27 | T5 |
| 28 | T6 |
| 29 | T7 |
| 30 | T8 |
| 31 | T9 |
| 32 | T10 T11 T12 T13 T14 T15 T16 |



## Figure 69 — Definition of Frame Acknowledgment Timer and Replay Timer for TC0

- 图号: Figure 69
- 类型: 状态机
- 所属章节: 6.6.8
- 图片: images/fig-69.png
- PDF 页: 197
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Local TX |
| 2 | Remote RX |
| 3 | Remote TX |
| 4 | Local RX |
| 5 | SOF |
| 6 | TC0 |
| 7 | SOF |
| 8 | #0 |
| 9 | TC0 |
| 10 | EOF |
| 11 | #0 |
| 12 | CRC |
| 13 | EOF |
| 14 | CRC |
| 15 | AFC |
| 16 | TC0 |
| 17 | AFC |
| 18 | #0 |
| 19 | TC0 |
| 20 | CRC |
| 21 | #0 |
| 22 | CRC |
| 23 | TC0_REPLAY_TIMER |
| 24 | AFC0_REQUEST_TIMER |
| 25 | Timer Reset |
| 26 | Legend |
| 27 | Timer Stopped |
| 28 | Timer Running |
| 29 | Timer Expired |
| 30 | and Running |



## Figure 70 — CRC Coverage

- 图号: Figure 70
- 类型: 状态机
- 所属章节: 6.6.9-6.6.11
- 图片: images/fig-70.png
- PDF 页: 200
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | CRC Coverage |
| 2 | SOF |
| 3 | DL_SDU – Traffic Class X |
| 4 | EOF |
| 5 | CRC |



## Figure 71 — Bit Allocation for CRC-16 Checksum in DL Layer Data Symbol

- 图号: Figure 71
- 类型: 框图
- 所属章节: 6.6.9-6.6.11
- 图片: images/fig-71.png
- PDF 页: 200
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | value corresponding to bit 15 through bit 0 of the symbol, as shown in Figure 71. |
| 2 | X15 |
| 3 | X8 |
| 4 | X7 |
| 5 | X0 |
| 6 | . . . |



## Figure 72 — Initial Credit Exchange Example

- 图号: Figure 72
- 类型: 时序图
- 所属章节: 6.7
- 图片: images/fig-72.png
- PDF 页: 202
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Local TX |
| 2 | Remote RX |
| 3 | Remote TX |
| 4 | Local RX |
| 5 | AFC |
| 6 | TC0 |
| 7 | TC1 |
| 8 | CReq |
| 9 | Sending an AFC1 with the |
| 10 | TC1 |
| 11 | CReq bit set to ‘1’ starts the |
| 12 | #31 |
| 13 | FC1_PROTECTION_TIMER |
| 14 | CRC |
| 15 | AFC |
| 16 | CReq |
| 17 | Sending an AFC0 with the |
| 18 | TC0 |
| 19 | Remote end |
| 20 | CReq bit set to ‘1’ starts the |
| 21 | #31 |
| 22 | not ready to |
| 23 | FC0_PROTECTION_TIMER |
| 24 | CRC |
| 25 | receive data |
| 26 | PA_INIT.req |
| 27 | PA_INIT.cnf_L |
| 28 | NAC |
| 29 | CRC |
| 30 | AFC |
| 31 | CReq |
| 32 | Sending an AFC1 with the |
| 33 | TC1 |
| 34 | CReq bit set to ‘1’ starts the |
| 35 | #31 |
| 36 | FC1_PROTECTION_TIMER |
| 37 | CRC |
| 38 | AFC |
| 39 | CReq |
| 40 | Sending an AFC0 with the |
| 41 | TC0 |
| 42 | TC1 |
| 43 | AFC |
| 44 | Remote end |
| 45 | CReq bit set to ‘1’ starts the |
| 46 | #31 |
| 47 | CReq |
| 48 | not ready to |
| 49 | FC0_PROTECTION_TIMER |
| 50 | TC1 |
| 51 | CRC |
| 52 | receive data |
| 53 | #31 |
| 54 | AFC |
| 55 | CRC |
| 56 | CReq |
| 57 | TC0 |
| 58 | AFC |
| 59 | #31 |
| 60 | CReq |
| 61 | TC0 |
| 62 | Receiving credits ≥ |
| 63 | CRC |
| 64 | #31 |
| 65 | DL_TC1TXFCThreshold |
| 66 | CRC |
| 67 | stops the timer. |
| 68 | Sending an AFC0 with the |
| 69 | AFC |
| 70 | Receiving credits ≥ |
| 71 | CReq bit set to ‘1’ starts the |
| 72 | Receiving credits ≥ |
| 73 | TC1 |
| 74 | DL_TC0TXFCThreshold |
| 75 | After receiving an AFC1 |
| 76 | AFC |
| 77 | FC0_PROTECTION_TIMER |
| 78 | DL_TC1TXFCThreshold |
| 79 | #31 |
| 80 | stops the timer. |
| 81 | with the CReq bit set to ‘1’, |
| 82 | TC1 |
| 83 | stops the timer. |
| 84 | L2 initialization complete. |
| 85 | CRC |
| 86 | a normal AFC1 is sent |
| 87 | #31 |
| 88 | AFC |
| 89 | CRC |
| 90 | TC0 |
| 91 | After receiving an AFC0 |
| 92 | AFC |
| 93 | #31 |
| 94 | with the CReq bit set to ‘1’, |
| 95 | TC0 |
| 96 | CRC |
| 97 | a normal AFC0 is sent |
| 98 | #31 |
| 99 | SOF |
| 100 | CRC |
| 101 | TC0 |
| 102 | SOF |
| 103 | #0 |
| 104 | TC0 |
| 105 | Receiving credits ≥ |
| 106 | EOF |
| 107 | #0 |
| 108 | DL_TC0TXFCThreshold |
| 109 | CRC |
| 110 | stops the timer. |
| 111 | EOF |
| 112 | CRC |
| 113 | L2 initialization complete. |
| 114 | Local |
| 115 | Remote |
| 116 | FC0_PROTECTION_TIMER |
| 117 | FC1_PROTECTION_TIMER |
| 118 | Timer Reset |
| 119 | Legend |
| 120 | Timer Stopped |
| 121 | Timer Running |
| 122 | Timer Expired |
| 123 | and Running |



## Figure 73 — Network Layer SAP Model

- 图号: Figure 73
- 类型: 结构图
- 所属章节: 7
- 图片: images/fig-73.png
- PDF 页: 209
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | they become available. |
| 2 | Transport Layer (L4) |
| 3 | Device |
| 4 | Management |
| 5 | N_TC0 |
| 6 | N_TC1 |
| 7 | SAP |
| 8 | Entity |
| 9 | Management Plane |
| 10 | Data Plane |
| 11 | (DME) |
| 12 | SAP |
| 13 | N_TRAP1 |
| 14 | N_LM |
| 15 | SAP |
| 16 | N_LM Entity |
| 17 | TC0 Entity |
| 18 | TC1 Entity |
| 19 | N_MIB |
| 20 | SAP |
| 21 | N_TRAP0 |
| 22 | Network Layer (L3) |



## Figure 74 — N_SAPs, Network Address and DeviceID

- 图号: Figure 74
- 类型: 状态机
- 所属章节: 7.1-7.6
- 图片: images/fig-74.png
- PDF 页: 210
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | compatibility with future extensions which provide full Network routing capability. |
| 2 | Transport Layer (L4) |
| 3 | N_TCx SAP group identified |
| 4 | N_TC0 |
| 5 | N_TC1 |
| 6 | by a single DeviceID |
| 7 | SAP |
| 8 | TC0 Entity |
| 9 | TC1 Entity |
| 10 | Network Layer (L3) |



## Figure 75 — Network Layer Data Transfer Using Different Traffic Classes

- 图号: Figure 75
- 类型: 状态机
- 所属章节: 7.1-7.6
- 图片: images/fig-75.png
- PDF 页: 211
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | respectively. See Table 47 and Table 65 for the Attribute and constant values |
| 2 | Device 1 |
| 3 | Device 2 |
| 4 | User A |
| 5 | User B |
| 6 | User X |
| 7 | User Y |
| 8 | Service User |
| 9 | N_TC0 |
| 10 | N_TC1 |
| 11 | N_TC0 |
| 12 | N_TC1 |
| 13 | Network Service |
| 14 | SAP a |
| 15 | SAP b |
| 16 | SAP x |
| 17 | SAP y |
| 18 | Network Layer (L3) |
| 19 | TC0 Entity |
| 20 | TC1 Entity |
| 21 | TC0 Entity |
| 22 | TC1 Entity |
| 23 | Service Provider |
| 24 | Data Transfer between User A and User X via N_TC0 SAPs |
| 25 | Data Transfer between User B and User Y via N_TC1 SAPs |



## Figure 76 — Relationship of Network Service Characteristics and Underlying Services

- 图号: Figure 76
- 类型: 状态机
- 所属章节: 7.1-7.6
- 图片: images/fig-76.png
- PDF 页: 212
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 76 to enhance the basic Network Service. Refer to Section 6 for detailed property descriptions. |
| 2 | N_TC0 |
| 3 | N_TC1 |
| 4 | SAP |
| 5 | Network Layer (L3) |
| 6 | TC0 Entity |
| 7 | TC1 Entity |
| 8 | DL_TC0 |
| 9 | DL_TC1 |
| 10 | SAP |
| 11 | Data Link Layer (L2) |



## Figure 77 — Network Layer Data N_PDU with Short Header (DT SH N_PDU)

- 图号: Figure 77
- 类型: 框图
- 所属章节: 7.8.1
- 图片: images/fig-77.png
- PDF 页: 226
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | The DT SH N_PDU is used to transfer Network Service User-data (N_SDU) to a peer Network Layer. |
| 2 | DestDeviceID_Enc |
| 3 | L3s=1 |
| 4 | Payload – Byte 0 |
| 5 | . |
| 6 | . |
| 7 | . |
| 8 | Payload – Byte n-1 (n <= N_MTU) |



## Figure 78 — Network Layer Composition Process

- 图号: Figure 78
- 类型: 状态机
- 所属章节: 7.9.1-7.9.4
- 图片: images/fig-78.png
- PDF 页: 228
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Protocol Control Information (PCI) |
| 2 | Passed via Service Primitives from Service User (L4) |
| 3 | • |
| 4 | Obtained from L3 local information |
| 5 | • |
| 6 | Served L3 header construction |
| 7 | • |
| 8 | Transport Layer (L4) |
| 9 | T_PDU |
| 10 | Data Unit = Segment |
| 11 | N_TCx SAP |
| 12 | PCI |
| 13 | N_SDU |
| 14 | Network Layer (L3) |
| 15 | Composition Process |
| 16 | N_PDU |
| 17 | Data Unit = Packet |



## Figure 79 — Network Layer Decomposition Process

- 图号: Figure 79
- 类型: 状态机
- 所属章节: 7.9.1-7.9.4
- 图片: images/fig-79.png
- PDF 页: 229
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Protocol Control Information (PCI) |
| 2 | Derived from decoded L3 header |
| 3 | • |
| 4 | Passed via Service Primitives to Service User (L4) |
| 5 | • |
| 6 | Potentially checked against L3 local information |
| 7 | • |
| 8 | Transport Layer (L4) |
| 9 | T_PDU |
| 10 | Data Unit = Segment |
| 11 | N_TCx SAP |
| 12 | PCI |
| 13 | N_SDU |
| 14 | Network Layer (L3) |
| 15 | Decomposition Process |
| 16 | N_PDU |
| 17 | Data Unit = Packet |



## Figure 80 — Transport Layer SAP Model

- 图号: Figure 80
- 类型: 结构图
- 所属章节: 8
- 图片: images/fig-80.png
- PDF 页: 233
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | purposes. |
| 2 | Application Layer (LA) |
| 3 | T_CO |
| 4 | SAP a |
| 5 | SAP b |
| 6 | Management Plane |
| 7 | Data Plane |
| 8 | Device |
| 9 | T_LM |
| 10 | Management |
| 11 | SAP |
| 12 | T_LM Entity |
| 13 | T_Core Entity |
| 14 | Entity |
| 15 | T_MIB |
| 16 | (DME) |
| 17 | Transport Layer (L4) |



## Figure 81 — T_SAPs, Transport Address and CPortID

- 图号: Figure 81
- 类型: 状态机
- 所属章节: 8.1-8.8
- 图片: images/fig-81.png
- PDF 页: 234
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | This section defines the abstract syntax and semantics of the Transport address. |
| 2 | Application Layer (LA) |
| 3 | App |
| 4 | Application |
| 5 | App |
| 6 | T_CO |
| 7 | SAP[0] |
| 8 | SAP[1] |
| 9 | SAP[3] |
| 10 | SAP[9] |
| 11 | SAP[5] |
| 12 | SAP[10] |
| 13 | SAP[11] |
| 14 | SAP[13] |
| 15 | SAP[25] |
| 16 | SAP[31] |
| 17 | T_Core Entity |
| 18 | Transport Layer (L4) |
| 19 | N_TC0 |
| 20 | N_TC1 |
| 21 | SAP |
| 22 | TC0 Entity |
| 23 | TC1 Entity |
| 24 | Network Layer (L3) |



## Figure 82 — Concept of a Transport-Level Connection

- 图号: Figure 82
- 类型: 波形图
- 所属章节: 8.1-8.8
- 图片: images/fig-82.png
- PDF 页: 235
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | as Segments. |
| 2 | Device 1 |
| 3 | Device 2 |
| 4 | User A |
| 5 | User B |
| 6 | User X |
| 7 | User Y |
| 8 | Service User |
| 9 | T_CO |
| 10 | Transport Service |
| 11 | SAP a |
| 12 | SAP b |
| 13 | SAP x |
| 14 | SAP y |
| 15 | Transport Layer (L4) |
| 16 | CPort |
| 17 | Service Provider |
| 18 | Connection between User A and User X |
| 19 | Connection between User B and User Y |



## Figure 83 — Data T_PDU with Short Header (DT SH T_PDU)

- 图号: Figure 83
- 类型: 框图
- 所属章节: 8.10.1
- 图片: images/fig-83.png
- PDF 页: 253
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | DT SH T_PDUs are sent using the N_DATA_SHDR.req primitive. |
| 2 | DestCPortID_Enc |
| 3 | FCT EOM |
| 4 | L4s=1 |
| 5 | Payload – Byte 0 |
| 6 | . |
| 7 | . |
| 8 | . |
| 9 | Payload – Byte n-1 ( n <= T_MTU) |



## Figure 84 — Transport Layer Segmentation Process

- 图号: Figure 84
- 类型: 框图
- 所属章节: 8.10.3-8.10.9
- 图片: images/fig-84.png
- PDF 页: 257
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | The two scenarios for segmentation on the TX side are shown in Figure 84. |
| 2 | Application Layer (LA) |
| 3 | A_PDU |
| 4 | Data Unit = Message |
| 5 | T_CO SAP[x] |
| 6 | T_SDU |
| 7 | Data Unit = Message |
| 8 | Transport Layer (L4) |
| 9 | Segmentation Process |
| 10 | Internal Data Unit = |
| 11 | T_SDU[1/3] |
| 12 | T_SDU[2/3] |
| 13 | T_SDU[3/3] O |
| 14 | T_SDU[1/1] O |
| 15 | Message Fragment |
| 16 | (a) |
| 17 | (b) |



## Figure 85 — Transport Layer Reassembly Process

- 图号: Figure 85
- 类型: 框图
- 所属章节: 8.10.3-8.10.9
- 图片: images/fig-85.png
- PDF 页: 258
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | exact counterpart of the segmentation process and is depicted in Figure 85a. |
| 2 | Application Layer (LA) |
| 3 | A_PDU |
| 4 | Data Unit = Message |
| 5 | T_CO SAP[x] |
| 6 | T_SDU |
| 7 | Data Unit = Message |
| 8 | Transport Layer (L4) |
| 9 | Reassembly Process |
| 10 | Internal Data Unit = |
| 11 | T_SDU[1/3] |
| 12 | T_SDU[2/3] |
| 13 | T_SDU[3/3] O |
| 14 | T_SDU[1/1] O |
| 15 | Message Segment |
| 16 | (a) |
| 17 | (b) |



## Figure 86 — Transport Layer Composition Process

- 图号: Figure 86
- 类型: 框图
- 所属章节: 8.10.3-8.10.9
- 图片: images/fig-86.png
- PDF 页: 259
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Protocol Control Information (PCI) |
| 2 | Passed via Service Primitives from Service User (LA) |
| 3 | • |
| 4 | Obtained from L4 local information |
| 5 | • |
| 6 | Serves L4 header construction |
| 7 | • |
| 8 | Internal Data Unit = |
| 9 | PCI |
| 10 | T_SDU[x/y][O] |
| 11 | Message Fragment |
| 12 | Composition Process |
| 13 | T_PDU |
| 14 | Data Unit = Segment |



## Figure 87 — Transport Layer Decomposition Process

- 图号: Figure 87
- 类型: 框图
- 所属章节: 8.10.3-8.10.9
- 图片: images/fig-87.png
- PDF 页: 259
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Protocol Control Information (PCI) |
| 2 | Derived from decoded L4 header information |
| 3 | • |
| 4 | Passed via Service Primitives to Service User (LA) |
| 5 | • |
| 6 | Potentially checked against L4 local information |
| 7 | • |
| 8 | Internal Data Unit = |
| 9 | PCI |
| 10 | T_SDU[x/y][O] |
| 11 | Message Fragment |
| 12 | Decomposition Process |
| 13 | T_PDU |
| 14 | Data Unit = Segment |



## Figure 88 — Data Transmission using E2E FC

- 图号: Figure 88
- 类型: 框图
- 所属章节: 8.10.10
- 图片: images/fig-88.png
- PDF 页: 263
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | parameters are omitted in the figure to enhance readability. |
| 2 | Transport |
| 3 | Service |
| 4 | Provider A |
| 5 | Provider B |
| 6 | CONNECTED, T_E2EFCEnabled=TRUE,T_[Rx/Tx]TokenValue=256 |
| 7 | T_CO_FLOWCONTROL.req(Credits=600) |
| 8 | T_CO_FLOWCONTROL.cnf_L(600, SUCCESS) |
| 9 | T_PeerBufferSpace=0 |
| 10 | T_CreditsToSend=600 |
| 11 | DT SH T_PDU (EOM=0,FCT=1) |
| 12 | T_CreditsToSend=344 |
| 13 | T_PeerBufferSpace=256 |
| 14 | DT SH T_PDU (EOM=0,FCT=1) |
| 15 | T_CreditsToSend=88 |
| 16 | T_PeerBufferSpace=512 |
| 17 | T_CO_DATA.req(Message[400]) |
| 18 | DT SH T_PDU (EOM=0,FCT=0,Message[0 to 271]) |
| 19 | T_PeerBufferSpace=240 |
| 20 | DT SH T_PDU (EOM=1,FCT=0,Message[272 to 399]) |
| 21 | T_PeerBufferSpace=112 |
| 22 | T_CO_DATA.ind(Message[400], FRAGMENT_CORRECT) |



## Figure 89 — Interrupted Data Transmission Using E2E FC

- 图号: Figure 89
- 类型: 框图
- 所属章节: 8.10.10
- 图片: images/fig-89.png
- PDF 页: 264
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | given from the receiving side. Note the CPortID parameters are omitted in the figure to enhance readability. |
| 2 | Transport |
| 3 | Service |
| 4 | Provider A |
| 5 | Provider B |
| 6 | CONNECTED, T_E2EFCEnabled=TRUE, T_[Rx/Tx]TokenValue=256 |
| 7 | T_CO_FLOWCONTROL.req(Credits=600) |
| 8 | T_CO_FLOWCONTROL.cnf_L(600, SUCCESS) |
| 9 | T_PeerBufferSpace=0 |
| 10 | T_CreditsToSend=600 |
| 11 | DT SH T_PDU (EOM=0,FCT=1) |
| 12 | T_CreditsToSend=344 |
| 13 | T_PeerBufferSpace=256 |
| 14 | DT SH T_PDU (EOM=0,FCT=1) |
| 15 | T_CreditsToSend=88 |
| 16 | T_PeerBufferSpace=512 |
| 17 | T_CO_DATA.req(Message[520]) |
| 18 | DT SH T_PDU (EOM=0,FCT=0,Message[0 to 271]) |
| 19 | T_CO_DATA.cnf_L(SUCCESS) |
| 20 | T_CO_FLOWCONTROL.req(Credits=200) |
| 21 | Not enough |
| 22 | T_CO_FLOWCONTROL.cnf_L(200, SUCCESS) |
| 23 | T_PeerBufferSpace=240 |
| 24 | T_PeerBufferSpace |
| 25 | to transmit next |
| 26 | scheduled segment. |
| 27 | T_CreditsToSend=288 |
| 28 | Wait for new credits. |
| 29 | DT SH T_PDU (EOM=0,FCT=1) |
| 30 | T_CreditsToSend=32 |
| 31 | T_PeerBufferSpace=496 |
| 32 | DT SH T_PDU (EOM=1,FCT=0,Message[272 to 519]) |
| 33 | T_PeerBufferSpace=248 |
| 34 | T_CO_DATA.ind(Message[520], FRAGMENT_CORRECT) |



## Figure 90 — Discard of Segment Payload Due to Lack of Credits

- 图号: Figure 90
- 类型: 框图
- 所属章节: 8.10.10
- 图片: images/fig-90.png
- PDF 页: 265
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | parameters are omitted in the figure to enhance readability. |
| 2 | Transport |
| 3 | Service |
| 4 | Provider A |
| 5 | Provider B |
| 6 | CONNECTED, T_E2EFCEnabled=FALSE |
| 7 | T_LocalBufferSpace=0 |
| 8 | T_CO_DATA.req(Message[400]) |
| 9 | DT SH T_PDU (EOM=0,FCT=0,Message[0 to 271]) |
| 10 | Due to a lack of |
| 11 | LFC Credits the |
| 12 | T_CO_DATA.cnf_L(SUCCESS) |
| 13 | incoming Message |
| 14 | DT SH T_PDU (EOM=1,FCT=0,Message[272 to 399]) |
| 15 | Segments are |
| 16 | dropped |
| 17 | The loss of |
| 18 | Messages can not |
| 19 | be determined on |



## Figure 91 — Successful Data Transmission With Controlled Segment Dropping

- 图号: Figure 91
- 类型: 框图
- 所属章节: 8.10.10
- 图片: images/fig-91.png
- PDF 页: 266
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | of incoming Segment payload. CPortID parameters are omitted in the figure to enhance readability. |
| 2 | Transport |
| 3 | Service |
| 4 | Provider A |
| 5 | Provider B |
| 6 | CONNECTED, T_E2EFCEnabled=FALSE |
| 7 | T_LocalBufferSpace=0 |
| 8 | T_CO_FLOWCONTROL.req(Credits=600) |
| 9 | T_LocalBufferSpace=600 |
| 10 | T_CO_FLOWCONTROL.cnf_L(600, SUCCESS) |
| 11 | T_CO_DATA.req(Message[400]) |
| 12 | DT SH T_PDU (EOM=0,FCT=0,Message[0 to 271]) |
| 13 | T_CO_DATA.cnf_L(SUCCESS) |
| 14 | T_LocalBufferSpace=328 |
| 15 | T_CO_DATA.ind(Message[0 to 271], FRAGMENT_CORRECT) |
| 16 | DT SH T_PDU (EOM=1,FCT=0,Message[272 to 399]) |
| 17 | T_LocalBufferSpace=200 |
| 18 | T_CO_DATA.ind(Message[272 to 399], FRAGMENT_CORRECT) |



## Figure 92 — Unsuccessful Data Transmission Due to Interim Lack of Credits

- 图号: Figure 92
- 类型: 框图
- 所属章节: 8.10.10
- 图片: images/fig-92.png
- PDF 页: 267
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Transport |
| 2 | Service |
| 3 | Provider A |
| 4 | Provider B |
| 5 | CONNECTED, T_E2EFCEnabled=FALSE |
| 6 | T_LocalBufferSpace=0 |
| 7 | T_CO_FLOWCONTROL.req(Credits=300) |
| 8 | T_LocalBufferSpace=300 |
| 9 | T_CO_FLOWCONTROL.cnf_L(300, SUCCESS) |
| 10 | T_CO_DATA.req(Message[600]) |
| 11 | DT SH T_PDU (EOM=0,FCT=0,Message[0 to 271]) |
| 12 | T_CO_DATA.cnf_L(SUCCESS) |
| 13 | T_LocalBufferSpace=28 |
| 14 | T_CO_DATA.ind(Message[0 to 271], SUCCESS) |
| 15 | Not enough T_LocalBufferSpace to |
| 16 | DT SH T_PDU (EOM=0,FCT=0,Message[272 to 543]) |
| 17 | receive Message Segment, which |
| 18 | will be dropped. Reassembling |
| 19 | process should be informed. |
| 20 | T_CO_FLOWCONTROL.req(Credits=200) |
| 21 | T_LocalBufferSpace=228 |
| 22 | T_CO_FLOWCONTROL.cnf_L(200, SUCCESS) |
| 23 | DT SH T_PDU (EOM=1,FCT=0,Message[544 to 599]) |
| 24 | T_LocalBufferSpace=172 |
| 25 | T_CO_DATA.ind(Message[544 to 599], FRAGMENT_AFTER_GAP) |
| 26 | Service user is notified with |
| 27 | FRAGMENT_AFTER_GAP |
| 28 | parameter set |



## Figure 93 — Test Feature Location Within the Transport Layer

- 图号: Figure 93
- 类型: 状态机
- 所属章节: 8.11-8.14
- 图片: images/fig-93.png
- PDF 页: 270
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Table 86 Test Feature Overview |
| 2 | 5802 |
| 3 | Component |
| 4 | Description |
| 5 | Section |
| 6 | TstSrc |
| 7 | Programmable traffic generator that creates sequences of Messages (T_SDUs) |
| 8 | 8.14.3 |
| 9 | containing well-defined byte sequences of well-defined lengths |
| 10 | TstDst |
| 11 | Analyzer of incoming Messages (T_SDUs) with the capability to report errors |
| 12 | 8.14.4 |
| 13 | Application |
| 14 | Application 1 |
| 15 | Application 2 |
| 16 | Application N |
| 17 | N+1 |
| 18 | Test Feature |
| 19 | (TF) |
| 20 | T_CO_T |
| 21 | F SAP |
| 22 | TF Dispatcher |
| 23 | T_LM |
| 24 | SAP |
| 25 | T_CO |
| 26 | T_CO_TF |
| 27 | SAP |
| 28 | Device |
| 29 | Management |
| 30 | CP Adapter |
| 31 | Entity |
| 32 | (DME) |
| 33 | T_CO |
| 34 | SAP |
| 35 | T_Core Entity |
| 36 | Transport Layer + Test Feature (L4+TF) |
| 37 | 5803 |



## Figure 94 — Inter-Message Gap Example

- 图号: Figure 94
- 类型: 时序图
- 所属章节: 8.14.3
- 图片: images/fig-94.png
- PDF 页: 273
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | with Inter-message gap enabled. |
| 2 | T_CO_DATA_Tst.req |
| 3 | T_CO_DATA_Tst.req |
| 4 | T_CO_DATA_Tst.cnf_L |
| 5 | T_CO_DATA_Tst.cnf_L |
| 6 | T_CO_DATA_Tst.req |
| 7 | T_CO_DATA_Tst.req |
| 8 | T_CO_DATA.cnf_L |
| 9 | T_CO_DATA_Tst.cnf_L |
| 10 | T_CO_DATA_Tst.cnf_L |


