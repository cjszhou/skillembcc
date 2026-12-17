# UniPro — 图表结构化描述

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


## Figure 95 — E2EFC Behavior in TstDst Example

- 图号: Figure 95
- 类型: 结构图
- 所属章节: 8.14.4
- 图片: images/fig-95.png
- PDF 页: 276
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | L4_TstDst |
| 2 | T_CO_TF_Dispatcher_Rx |
| 3 | L4_Rx_Demultiplexer |
| 4 | L4_CPort_rx |
| 5 | Off |
| 6 | TFmap( T_TstCPortID ) |
| 7 | Ready |
| 8 | T_CO_FLOWCONTROL_Tst.req |
| 9 | T_CO_FLOWCONTROL_Tst.req |
| 10 | (T_TstDstInitialFCCredits = 1000, |
| 11 | T_TstCPortID = 1) |
| 12 | T_CO_FLOWCONTROL.req |
| 13 | (T_TstDstInitialFCCredits = 1000, |
| 14 | WaitCnfL |
| 15 | T_TstCPortID = 1) |
| 16 | (T_TstDstInitialFCCredits = 1000 ) |
| 17 | Ready |
| 18 | DstTFWaitCnfL |
| 19 | T_CO_FLOWCONTROL.cnf_L |
| 20 | (T_TstDstInitialFCCredits = 1000, |
| 21 | T_CO_FLOWCONTROL_Tst.cnf_L |
| 22 | SUCCESS) |
| 23 | CONNECTED |
| 24 | T_CO_FLOWCONTROL_Tst.cnf_L |
| 25 | DstTF |
| 26 | Ready |
| 27 | OnNoFC |
| 28 | T_CO_DATA_Tst.ind |
| 29 | ( MessageSize = 992 |
| 30 | ) |
| 31 | T_CO_DATA_Tst.ind |
| 32 | WaitMsgRspL |
| 33 | ( MessageSize = 992 |
| 34 | ) |
| 35 | T_CO_DATA_Tst.ind |
| 36 | DstTFWaitRspL |
| 37 | ( MessageSize = 992 ) |
| 38 | Ready |
| 39 | T_CO_DATA_Tst.rsp_L |
| 40 | T_CO_DATA_Tst.rsp_L |
| 41 | t_FCGapTimer(T_TstDstInterFCTokenGap) |
| 42 | T_CO_DATA_Tst.rsp_L |
| 43 | Ready |
| 44 | OnFC |
| 45 | DstTF |
| 46 | CONNECTED |
| 47 | T_CO_FLOWCONTROL_Tst.req |
| 48 | (T_TstDstFCCredits = 512, T_TstCPortID = 1 |
| 49 | ) |
| 50 | T_CO_FLOWCONTROL_Tst.req |
| 51 | WaitCnfL |
| 52 | T_CO_FLOWCONTROL.req |
| 53 | (T_TstDstFCCredits = 512, |
| 54 | T_TstCPortID = 1 |
| 55 | ) |
| 56 | (T_TstDstFCCredits = 512 |
| 57 | ) |
| 58 | Ready |
| 59 | DstTFWaitCnfL |
| 60 | T_CO_FLOWCONTROL.cnf_L |
| 61 | T_CO_FLOWCONTROL_Tst.cnf_L |
| 62 | ( T_TstDstFCCredits = 512, |
| 63 | SUCCESS) |
| 64 | T_CO_FLOWCONTROL_Tst.cnf_L |
| 65 | ( T_TstDstFCCredits = 512, |
| 66 | CONNECTED |
| 67 | SUCCESS, |
| 68 | ( T_TstDstFCCredits = 512, |
| 69 | T_TstCPortID = 1 ) |
| 70 | SUCCESS, |
| 71 | DstTF |
| 72 | T_TstCPortID = 1 ) |
| 73 | Ready |
| 74 | t_FCGapTimer(T_TstDstInterFCTokenGap) |
| 75 | OnFC |
| 76 | T_CO_FLOWCONTROL_Tst.req |
| 77 | T_CO_FLOWCONTROL_Tst.req |
| 78 | (T_TstDstFCCredits = 480, |
| 79 | T_CO_FLOWCONTROL.req |
| 80 | T_TstCPortID = 1 |
| 81 | ) |
| 82 | (T_TstDstFCCredits = 480, |
| 83 | WaitCnfL |
| 84 | T_TstCPortID = 1 |
| 85 | ) |
| 86 | (T_TstDstFCCredits = 480 |
| 87 | ) |
| 88 | Ready |
| 89 | DstTFWaitCnfL |
| 90 | T_CO_FLOWCONTROL.cnf_L |
| 91 | T_CO_FLOWCONTROL_Tst.cnf_L |
| 92 | ( T_TstDstFCCredits = 480, |
| 93 | SUCCESS) |
| 94 | T_CO_FLOWCONTROL_Tst.cnf_L |
| 95 | ( T_TstDstFCCredits = 480, |
| 96 | CONNECTED |
| 97 | SUCCESS, |
| 98 | T_TstCPortID = 1 ) |
| 99 | ( T_TstDstFCCredits = 480, |
| 100 | DstTF |
| 101 | SUCCESS, |
| 102 | Ready |
| 103 | OnNoFC |
| 104 | T_TstCPortID = 1 ) |


## Figure 96 — MSC of Network Layer and Transport Layer Interaction

- 图号: Figure 96
- 类型: 框图
- 所属章节: 8.15
- 图片: images/fig-96.png
- PDF 页: 280
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | TS Provider A |
| 2 | NS Provider A |
| 3 | NS Provider B |
| 4 | TS Provider B |
| 5 | CONNECTED, T_E2EFCEnabled=TRUE, |
| 6 | IDLE |
| 7 | T_[Rx/Tx]TokenValue = 256 |
| 8 | T_CO_FLOWCONTROL.req(Credits=300) |
| 9 | T_CO_FLOWCONTROL.cnf_L(300, SUCCESS) |
| 10 | N_DATA_SHDR.req(T_PDU[FCT=1]) |
| 11 | DT SH N_PDU (N_SDU) |
| 12 | N_DATA_SHDR.ind(T_PDU[FCT=1]) |
| 13 | FCT Received |
| 14 | T_CO_DATA.req(Message) |
| 15 | N_DATA_SHDR.req(T_PDU[EOM=0]) |
| 16 | DT SH N_PDU (N_SDU) |
| 17 | N_DATA_SHDR.ind(T_PDU[EOM=0]) |
| 18 | N_DATA_SHDR.req(T_PDU[EOM=0]) |
| 19 | DT SH N_PDU (N_SDU) |
| 20 | N_DATA_SHDR.ind(T_PDU[EOM=0]) |
| 21 | N_DATA_SHDR.req(T_PDU[EOM=1]) |
| 22 | T_CO_DATA.cnf_L(SUCCESS) |
| 23 | DT SH N_PDU (N_SDU) |
| 24 | N_DATA_SHDR.ind(T_PDU[EOM=1]) |
| 25 | T_CO_DATA.ind(Message, FRAGMENT_CORRECT) |


## Figure 97 — Device Management Entity SAP Model

- 图号: Figure 97
- 类型: 结构图
- 所属章节: 9
- 图片: images/fig-97.png
- PDF 页: 285
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Figure 97 shows the SAP model used for the Device Management Entity. |
| 2 | Application Layer (LA) |
| 3 | DME SAP |
| 4 | T_LM |
| 5 | SAP |
| 6 | Transport Layer (L4) |
| 7 | Device Management Entity (DME) |
| 8 | N_LM |
| 9 | SAP |
| 10 | Network Layer (L3) |
| 11 | DL_LM |
| 12 | SAP |
| 13 | Data Link Layer (L2) |
| 14 | PA_LM |
| 15 | SAP |
| 16 | PHY Adapter Layer (L1.5) |


## Figure 98 — Attribute Address Format

- 图号: Figure 98
- 类型: 结构图
- 所属章节: 9.2.1-9.2.2
- 图片: images/fig-98.png
- PDF 页: 286
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | MIBattributeID |
| 2 | Offset (Layer) |
| 3 | I |
| 4 | LayerID |


## Figure 99 — Hibernating a Peer-to-Peer Link

- 图号: Figure 99
- 类型: 框图
- 所属章节: 9.4-9.5
- 图片: images/fig-99.png
- PDF 页: 289
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Device A |
| 2 | (Local/Host) |
| 3 | UniPort Peer-to-Peer Link |
| 4 | Control Arrow Indicating |
| 5 | Initiator of Hibernate / |
| 6 | Un-hibernate |
| 7 | Device B |
| 8 | (Remote) |


## Figure 100 — Hibernate High Level Entry Flow

- 图号: Figure 100
- 类型: 流程图
- 所属章节: 9.5.1-9.5.2
- 图片: images/fig-100.png
- PDF 页: 290
- 人工校对: 已校对（Trae 依正文 §9.5.1 流程步骤核对 2026-09-24）

### 内容

本图为带生命线的消息序列图（MSC，高层视图）。参与方（生命线，从左到右）: `App (Local)`, `DME`（local）, `UniPro (L1.5 – L4)`（local）, `UniPro (L1.5-L4)`（remote）, `DME`（remote）, `App. (Remote)`

消息序列表（已依正文校正，2026-09-24）:

| # | 发送方 ↔ 接收方 | 消息 / 动作 | 图例 | 依据 |
|---|---|---|---|---|
| 1 | App (Local) ↔ App. (Remote) | Application Layer exchanges messages to prepare for link hibernation（双向箭头，跨全部 6 条生命线；即 Phase 1） | 绿: Application level exchange | §9.5.1、§9.5.1.1 |
| 2 | Local UniPro (L1.5 – L4) ↔ Remote UniPro (L1.5-L4) | PACP_PWR to Hibernate（双向箭头，由两端 PA 层用 PACP 协议把 M-PHY Link 置入 hibernate） | 红: PA level exchange (PACP) | §9.5.1、§5.7.13.1 |
| 3 | Local DME ↔ Remote DME | Hibernate L4 | 图例「DME->L2,L3,L4 exchange」绿→黄→橙 | §9.5.1.2 |
| 4 | Local DME ↔ Remote DME | Hibernate L3 | 图例「DME->L2,L3,L4 exchange」绿→黄→橙 | §9.5.1.2 |
| 5 | Local DME ↔ Remote DME | Hibernate L2 | 图例「DME->L2,L3,L4 exchange」绿→黄→橙 | §9.5.1.2 |

阶段划分（§9.5.1）: Phase 1 = 第 1 条（应用层预置条件交换，详见 Figure 101）；Phase 2 = 第 2–5 条（先由 PACP 休眠 M-PHY Link，再由 DME 逐层休眠 L4→L3→L2，详见 Figure 102）。

备注:
- 第 3–5 条箭头的两端分别落在 Local DME 与 Remote DME 生命线上（跨过中间两条 UniPro 生命线），自上而下顺序为 L4→L3→L2（即自上层向下层），与 Figure 102 的 T(L4)→N(L3)→DL(L2) 一致；三条箭头两端均带箭头（双向交换），已逐条视读确认。
- 第 2 条（红）箭头两端落在两条 UniPro (L1.5-L4) 生命线上，即 hibernate 的实际 M-PHY 操作由两端 PA 层完成（§5.7.13.1）。
- 各生命线底部的黑色实心矩形是 MSC 的生命线终止符，不是状态框；本图不含状态框，故无状态转换内容（状态层面见 Figure 105、§9.10）。
- 类型说明: 本图为带生命线的 MSC，按语料既有分类更接近「时序图」而非「流程图」；依约束未改动 `类型` 字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | UniPro (L1.5-L4) |
| 2 | App (Local) |
| 3 | DME |
| 4 | UniPro (L1.5 – L4) |
| 5 | DME |
| 6 | App. (Remote) |
| 7 | Application Layer exchanges messages to prepare for link hibernation |
| 8 | PACP_PWR to Hibernate |
| 9 | Hibernate L4 |
| 10 | Hibernate L3 |
| 11 | Hibernate L2 |
| 12 | DME->L2,L3,L4 exchange |
| 13 | Application level exchange |
| 14 | PA level exchange (PACP) |


## Figure 101 — Hibernate Entry Flow Phase 1

- 图号: Figure 101
- 类型: 流程图
- 所属章节: 9.5.1-9.5.2
- 图片: images/fig-101.png
- PDF 页: 290
- 人工校对: 已校对（Trae 依正文 §9.5.1.1 流程步骤核对 2026-09-24）

### 内容

本图为带生命线的消息序列图（MSC），对应 Hibernate Entry 的 Phase 1（§9.5.1.1）。参与方（生命线，从左到右）: `App (Local)`, `DME`, `UniPro L4`, `UniPro L4`, `DME`, `App. (Remote)`

消息序列表（已依正文校正，2026-09-24）:

| # | 发送方 ↔ 接收方 | 消息 / 动作 | 依据 |
|---|---|---|---|
| 1 | App (Local)（绿色自消息框，落在 App (Local) 生命线上） | App. reads versioning info. for link（读取该 Link 的 UniPro versioning 信息） | §9.5.1.1（图内标注；versioning 背景见 §9.9） |
| 2 | App (Local) ↔ App. (Remote) | Application prepares link for hibernate at application level（双向箭头，跨 6 条生命线） | §9.5.1.1 |

备注:
- Phase 1 语义（§9.5.1.1）: 应用层必须先交换 hibernate entry 的预置条件消息（pre-condition Messages），以保证 UniPro 栈内没有未完成的数据；这些推荐预置条件的说明见 Annex F。
- 第 1 条为 App (Local) 生命线上的绿色自消息框，未跨到 DME 生命线；第 2 条为两端应用之间的双向应用层交换，箭头两端均带箭头（已视读确认）。
- 图内未画任何 DME 与各层之间的原语；Phase 2（自 DME_HIBERNATE_ENTER.req 起）见 Figure 102。
- 各生命线底部的黑色实心矩形是 MSC 的生命线终止符，不是状态框。
- 类型说明: 本图为带生命线的 MSC，按语料既有分类更接近「时序图」而非「流程图」；依约束未改动 `类型` 字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | conditions successfully complete, the Application is ready to hibernate the UniPro stack. |
| 2 | UniPro L4 |
| 3 | App (Local) |
| 4 | DME |
| 5 | UniPro L4 |
| 6 | DME |
| 7 | App. (Remote) |
| 8 | App. reads versioning info. for link |
| 9 | Application prepares link for hibernate at application level |
| 10 | Application level exchange |


## Figure 102 — Hibernate Entry Flow Phase 2

- 图号: Figure 102
- 类型: 流程图
- 所属章节: 9.5.1-9.5.2
- 图片: images/fig-102.png
- PDF 页: 291
- 人工校对: 已校对（Trae 依正文 §9.5.1.2 流程步骤核对 2026-09-24）

### 内容

本图为带生命线的消息序列图（MSC），对应 Hibernate Entry 的 Phase 2（§9.5.1.2）。参与方（生命线，从左到右）: `App (Local)`, `DME`（local）, `UniPro (L1.5-L4)`（local）, `UniPro (L1.5-L4)`（remote）, `DME`（remote）, `App. (Remote)`

消息序列表（已依正文校正，2026-09-24）:

| # | 发送方 → 接收方 | 消息 / 动作 | 依据 |
|---|---|---|---|
| 1 | App (Local) → Local DME | DME_HIBERNATE_ENTER.req（应用层预置条件完成后再发起 Phase 2） | §9.5.1.2、§9.8.2.16 |
| 2 | Local DME → Local UniPro (L1.5-L4) | PA_LM_HIBERNATE_ENTER.req | §9.5.1.2、§5.7.13.1 |
| 3 | Local DME（状态框） | WaitCnf（等待 PA 层确认接受请求） | §5.7.13.1 |
| 4 | Local UniPro (L1.5-L4) → Local DME | PA_LM_HIBERNATE_ENTER.cnf_L | §5.7.13.1 |
| 5 | Local DME → App (Local) | DME_HIBERNATE_ENTER.cnf_L | §9.8.2.17 |
| 6 | Local UniPro (L1.5-L4) ↔ Remote UniPro (L1.5-L4) | PACP_PWR to Hibernate（红色双向箭头，PACP 协议休眠 M-PHY Link） | §9.5.1.2、§5.7.13.1 |
| 7 | Local DME（状态框） | WaitInd（等待 PA 层休眠完成的指示） | §5.7.13.1 |
| 8 | Local UniPro (L1.5-L4) → Local DME；同一时序位置 Remote UniPro (L1.5-L4) → Remote DME | PA_LM_HIBERNATE_ENTER.ind（两侧各一条） | §5.7.13.1 |
| 9 | Local DME → Local UniPro 栈；Remote DME → Remote UniPro 栈 | T_LM_HIBERNATE_ENTER.req（绿色，先休眠 L4） | §9.5.1.2 |
| 10 | 本侧层 → 本侧 DME（双侧成对） | T_LM_HIBERNATE_ENTER.cnf_L | §9.5.1.2 |
| 11 | Local DME → Local UniPro 栈；Remote DME → Remote UniPro 栈 | N_LM_HIBERNATE_ENTER.req（黄色，再休眠 L3） | §9.5.1.2 |
| 12 | 本侧层 → 本侧 DME（双侧成对） | N_LM_HIBERNATE_ENTER.cnf_L | §9.5.1.2 |
| 13 | Local DME → Local UniPro 栈；Remote DME → Remote UniPro 栈 | DL_LM_HIBERNATE_ENTER.req（橙色，最后休眠 L2） | §9.5.1.2 |
| 14 | 本侧层 → 本侧 DME（双侧成对） | DL_LM_HIBERNATE_ENTER.cnf_L | §9.5.1.2 |
| 15 | Local DME → App (Local)；Remote DME → App. (Remote) | DME_HIBERNATE_ENTER.ind（Link 已进入 Hibernate 状态） | §9.8.2.18 |

备注:
- 层间顺序自上而下为 T(L4) → N(L3) → DL(L2)（图内颜色 绿/黄/橙 对应图例 `DME->L2,L3,L4 exchange`），与 §9.5.1.2「the DME ... hibernated by the DME by sending a <layer-identifier>_LM_HIBERNATE_ENTER.req primitive to the respective layers」以及 Figure 100 的 Hibernate L4/L3/L2 顺序一致；即休眠自上层向下层进行。
- 双侧（local/remote）的 T/N/DL 交换在同一时序位置上成对出现（图中左右各一条），表示两端 UniPro 栈由各自 DME 同步休眠。
- 箭头方向已逐条视读确认: `*_LM_HIBERNATE_ENTER.req` 自本侧 DME 指向本侧 UniPro 栈（local 侧向右、remote 侧向左），`*_LM_HIBERNATE_ENTER.cnf_L` 自本侧层指回本侧 DME；`DME_HIBERNATE_ENTER.req` 自 App (Local) 指向 Local DME，`DME_HIBERNATE_ENTER.cnf_L` 反向。
- `WaitCnf` / `WaitInd` 是 Local DME 生命线上的状态框（remote 侧无）。
- 各生命线底部的黑色实心矩形是 MSC 的生命线终止符，不是状态框。
- 类型说明: 本图为带生命线的 MSC，按语料既有分类更接近「时序图」而非「流程图」；依约束未改动 `类型` 字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | <layer-identifer>_LM_HIBERNATE_ENTER.req SAP primitive to the respective layers. |
| 2 | App (Local) |
| 3 | DME |
| 4 | UniPro (L1.5-L4) |
| 5 | DME |
| 6 | App. (Remote) |
| 7 | DME_HIBERNATE_ENTER.req |
| 8 | PA_LM_HIBERNATE_ENTER.req |
| 9 | WaitCnf |
| 10 | PA_LM_HIBERNATE_ENTER.cnf_L |
| 11 | DME_HIBERNATE_ENTER.cnf_L |
| 12 | PACP_PWR to Hibernate |
| 13 | WaitInd |
| 14 | PA_LM_HIBERNATE_ENTER.ind |
| 15 | T_LM_HIBERNATE_ENTER.req |
| 16 | T_LM_HIBERNATE_ENTER.cnf_L |
| 17 | N_LM_HIBERNATE_ENTER.req |
| 18 | N_LM_HIBERNATE_ENTER.cnf_L |
| 19 | DL_LM_HIBERNATE_ENTER.req |
| 20 | DL_LM_HIBERNATE_ENTER.cnf_L |
| 21 | DME_HIBERNATE_ENTER.ind |
| 22 | PA level exchange (PACP) |
| 23 | DME->L2,L3,L4 exchange |


## Figure 103 — Hibernate Exit Flow

- 图号: Figure 103
- 类型: 流程图
- 所属章节: 9.5.1-9.5.2
- 图片: images/fig-103.png
- PDF 页: 292
- 人工校对: 已校对（Trae 依正文 §9.5.2 流程步骤核对 2026-09-24）

### 内容

本图为带生命线的消息序列图（MSC），描述 hibernate exit（un-hibernate）流程（§9.5.2）。参与方（生命线，从左到右）: `Local DME`, `L4,L3,L2`（local）, `Local PA`, `Remote PA`, `L4,L3,L2`（remote）, `Remote DME`。DME User / Application 未画成生命线: `DME_HIBERNATE_EXIT.req` 自图左边缘外进入 Local DME，`DME_HIBERNATE_EXIT.cnf_L` / `.ind` 自 Local DME 指向图左边缘外；远端 `DME_HIBERNATE_EXIT.ind` 指向图右边缘外。

消息序列表（已依正文校正，2026-09-24）:

| # | 发送方 → 接收方（或状态框位置） | 消息 / 动作 | 依据 |
|---|---|---|---|
| 1 | DME User（图外左侧） → Local DME | DME_HIBERNATE_EXIT.req | §9.5.2、§9.8.2.19 |
| 2 | Local DME（自消息框，落在 Local DME 生命线上） | DL_LM_PRE_HIBERNATE_EXIT → N_LM_PRE_HIBERNATE_EXIT → T_LM_PRE_HIBERNATE_EXIT（自上而下 DL→N→T，用于唤醒接收路径） | §9.5.2 |
| 3 | Local DME → Local PA | PA_LM_HIBERNATE_EXIT.req | §9.5.2、§5.7.13.3 |
| 4 | Local PA → Local DME | PA_LM_HIBERNATE_EXIT.cnf_L | §5.7.13.3 |
| 5 | Local PA → Remote PA（虚线） | M-LANE_HIBERN8Exit.ind（本地 M-TX 驱动 DIF-N，对端 M-RX 检测后唤醒对端 PA） | §5.7.13.3 |
| 6 | Remote PA → Remote DME | PA_LM_PRE_HIBERNATE_EXIT.ind | §9.5.2、§5.7.13.3 |
| 7 | Local PA（状态框 `WaitTActive`） | 等待 PA_TActivate 后启动 WAIT_HIBERN8EXIT_TIMER（置 PA_PeerWakeTimeout） | §5.7.13.3 |
| 8 | Local DME → DME User（图外左侧） | DME_HIBERNATE_EXIT.cnf_L | §9.8.2.20 |
| 9 | Remote PA（状态框 `WaitRsp`） | 等待 PA_LM_PRE_HIBERNATE_EXIT.rsp_L | §5.7.13.3 |
| 10 | Remote DME（自消息框，落在 Remote DME 生命线上） | DL_LM_PRE_HIBERNATE_EXIT → N_LM_PRE_HIBERNATE_EXIT → T_LM_PRE_HIBERNATE_EXIT（自上而下 DL→N→T） | §9.5.2 |
| 11 | Local PA（状态框 `WaitRxWake`） | 等待本地 M-RX 检测到 DIF-N；若 WAIT_HIBERN8EXIT_TIMER 超时则退出失败（见备注） | §5.7.13.3 |
| 12 | Remote DME → Remote PA | PA_LM_PRE_HIBERNATE_EXIT.rsp_L | §9.5.2、§5.7.13.3 |
| 13 | Remote PA → Local PA（虚线） | M-LANE_HIBERN8Exit.ind（对端 M-TX 驱动 DIF-N，本地 M-RX 检测后唤醒本地 PA） | §5.7.13.3 |
| 14 | Remote PA（状态框 `WaitTActive`） | 对端 PA TX 等待 PA_TActivate 到期（hibernate 结束） | §5.7.13.3 |
| 15 | Local PA 与 Remote PA（状态框 `Idle`） | 两侧 PA 同时回到 Idle | §5.7.13.3 |
| 16 | Local PA → Local DME | PA_LM_HIBERNATE_EXIT.ind(PWR_LOCAL) | §5.7.13.3 |
| 17 | Remote PA → Remote DME | PA_LM_HIBERNATE_EXIT.ind(PWR_REMOTE) | §5.7.13.3 |
| 18 | Local DME 与 Remote DME（各自生命线上的自消息框） | DL_LM_HIBERNATE_EXIT → N_LM_HIBERNATE_EXIT → T_LM_HIBERNATE_EXIT（自上而下 DL→N→T，激活发送路径） | §9.5.2 |
| 19 | Local DME → DME User（图外左侧）；Remote DME → Remote DME User（图外右侧） | DME_HIBERNATE_EXIT.ind（Link 已离开 Hibernate 状态） | §9.8.2.21 |

备注:
- 两条虚线 `M-LANE_HIBERN8Exit.ind` 表示 M-PHY Lane 层面的唤醒（本地 M-TX 驱动 DIF-N → 对端 M-RX 检测 → 通知对端 PA），不是 PA 层原语；§5.7.13.3 中该原语写作 M-LANE-HIBERN8Exit.indication。第一条方向为 Local PA → Remote PA，第二条为 Remote PA → Local PA，已逐条视读确认。
- 图内 DL/N/T_LM_PRE_HIBERNATE_EXIT 与 DL/N/T_LM_HIBERNATE_EXIT 均以「自消息框」形式标注在各自 DME 生命线上（框横跨该 DME 生命线，未连到 L4,L3,L2 生命线）；顺序自上而下均为 DL→N→T。§9.5.2 规定 `<layer-identifier>_LM_PRE_HIBERNATE_EXIT` 用于把各层从 Hibernate 唤醒（接收路径），`<layer-identifier>_LM_HIBERNATE_EXIT` 用于唤醒后激活各层（发送路径）；PA_LM_PRE_HIBERNATE_EXIT.ind 由 PA 层发给 DME，用来告诉 DME 何时执行 PRE_HIBERNATE_EXIT（对端发起的退出流程）。
- 状态框 `WaitTActive`（Local PA 与 Remote PA 各一次）、`WaitRsp`（Remote PA）、`WaitRxWake`（Local PA）、`Idle`（两侧 PA）均画在 PA 生命线上，不是 DME 生命线。
- 图中未画失败分支 `PA_LM_HIBERNATE_EXIT.ind(PWR_FATAL_ERROR)`（WAIT_HIBERN8EXIT_TIMER 超时，见 §5.7.13.3 与 Figure 52），也未画 PA 层内部的 Configure M-TX / DIF-N 细节。
- 各生命线底部的黑色实心矩形是 MSC 的生命线终止符，不是状态框；PNG 顶部边缘还残留上一张图被裁切的一小条黑色矩形。
- 类型说明: 本图为带生命线的 MSC，按语料既有分类更接近「时序图」而非「流程图」；依约束未改动 `类型` 字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | identifier>_LM_PRE_HIBERNATE_EXIT. |
| 2 | Local DME |
| 3 | L4,L3,L2 |
| 4 | Local PA |
| 5 | Remote PA |
| 6 | L4,L3,L2 |
| 7 | Remote DME |
| 8 | DME_HIBERNATE_EXIT.req |
| 9 | LinkHibernate |
| 10 | DL_LM_PRE_HIBERNATE_EXIT |
| 11 | N_LM_PRE_HIBERNATE_EXIT |
| 12 | T_LM_PRE_HIBERNATE_EXIT |
| 13 | PA_LM_HIBERNATE_EXIT.req |
| 14 | PA_LM_HIBERNATE_EXIT.cnf_L |
| 15 | M-LANE_HIBERN8Exit.ind |
| 16 | PA_LM_PRE_HIBERNATE_EXIT.ind |
| 17 | WaitTActive |
| 18 | DME_HIBERNATE_EXIT.cnf_L |
| 19 | WaitRsp |
| 20 | DL_LM_PRE_HIBERNATE_EXIT |
| 21 | N_LM_PRE_HIBERNATE_EXIT |
| 22 | T_LM_PRE_HIBERNATE_EXIT |
| 23 | WaitRxWake |
| 24 | PA_LM_PRE_HIBERNATE_EXIT.rsp_L |
| 25 | M-LANE_HIBERN8Exit.ind |
| 26 | WaitTActive |
| 27 | Idle |
| 28 | PA_LM_HIBERNATE_EXIT.ind |
| 29 | (PWR_LOCAL) |
| 30 | (PWR_REMOTE) |
| 31 | DL_LM_HIBERNATE_EXIT |
| 32 | N_LM_HIBERNATE_EXIT |
| 33 | T_LM_HIBERNATE_EXIT |
| 34 | DME_HIBERNATE_EXIT.ind |


## Figure 104 — Power Mode Change (DME Perspective)

- 图号: Figure 104
- 类型: 框图
- 所属章节: 9.6
- 图片: images/fig-104.png
- PDF 页: 293
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | is specified in Section 5.7.12. The power mode change from the DME perspective is provided in Figure 104. |
| 2 | Write PA_PWRModeUserData 0 to 11 |
| 3 | DME USER |
| 4 | DME |
| 5 | PA (L1.5) |
| 6 | DL (L2) |
| 7 | DME_POWERMODE.req |
| 8 | PA_LM_SET.req |
| 9 | Last cnf_L Primitive |
| 10 | PA_LM_SET.cnf_L |
| 11 | PA_LM_SET.req(PA_PWRMode) |
| 12 | Write timers in DL |
| 13 | PA_LM_SET.cnf_L(SUCCESS) |
| 14 | DME_POWERMODE.cnf_L(SUCCESS) |
| 15 | PA_LM_PWR_MODE.ind |
| 16 | DL_LM_SET.req |
| 17 | DL_LM_SET.cnf_L |
| 18 | PA_LM_PWR_MODE.rsp_L |
| 19 | Last cnf_L Primitive |
| 20 | PA_LM_PWR_MODE_CHANGED.ind |
| 21 | DME_POWERMODE.ind |


## Figure 105 — UniPro States

- 图号: Figure 105
- 类型: 状态机
- 所属章节: 9.9-9.10
- 图片: images/fig-105.png
- PDF 页: 315
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `Off`, `Disabled`, `Hibernate`, `LinkLost`, `LinkDown`, `LinkUp`, `LinkCfg`, `test-mode (PHY)`（另有一个记作 `/Off(*)` 的起点节点，脚注为「(*) Any state other than the Off state」）

转换关系（已依正文校正，2026-09-24）: 见下表。本图无独立状态转换表，以 §9.10「UniPro States」的状态描述为准，并由 §9.10 的 Table 105「DME_SAP Restrictions」给出各状态下的原语可用性。§9.10 原文说明本图为「an abstracted and simplified state diagram of the UniPro stack after power on and DME_RESET.req」。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Disabled | Off | DME_POWEROFF.req / DME_POWEROFF.cnf_L | 图内标注；§9.10、Table 105 |
| 2 | Off | Disabled | DME_POWERON.req / DME_POWERON.cnf_L | 图内标注；§9.10、Table 105 |
| 3 | 任意非 Off 状态（图内记作 `/Off(*)`） | Disabled | DME_RESET.req / DME_RESET.cnf_L | 图内标注（脚注「(*) Any state other than the Off state」）；§9.3.1（Cold Reset 结束时 Link 回到 Disabled 状态） |
| 4 | Disabled | LinkDown | DME_ENABLE.req / DME_ENABLE.cnf_L | 图内标注；§9.10「the stack is in the Disabled state until it gets a local request to start-up the Link (DME_ENABLE.req). It then moves to the LinkDown state」 |
| 5 | LinkDown | LinkDown（自环） | DME_LINKSTARTUP.req [no peer detected] / DME_LINKSTARTUP.cnf_L(FAILURE) | 图内标注；§9.10 |
| 6 | LinkDown | LinkDown（自环） | PA_LM_LINKSTARTUP.ind / DME_LINKSTARTUP.ind | 图内标注；§9.10 |
| 7 | LinkDown | LinkUp | DME_LINKSTARTUP.req [peer detected] / DME_LINKSTARTUP.cnf_L(SUCCESS) | 图内标注；§9.10「waits until it receives a confirmation of the LinkStartUp procedure (PA_LM_LINKSTARTUP.cnf_L). If the LinkStartUp sequence is successful, the stack moves to the LinkUp state」 |
| 8 | LinkUp | LinkCfg | DME_POWERMODE.req [capability ok] / DME_POWERMODE.cnf_L(SUCCESS)，或 [remote power-mode change request] | 图内标注；§9.10「During Link configuration (such as a power mode change) the stack enters the LinkCfg state temporarily」 |
| 9 | LinkCfg | LinkUp | [pwrmode done] / DME_POWERMODE.ind | 图内标注；§9.10「Once the change in configuration is successfully applied, or it fails, the stack returns to the LinkUp state」 |
| 10 | LinkUp | Hibernate | DME_HIBERNATE_ENTER.req [Hibernate completed] / DME_HIBERNATE_ENTER.ind(PWR_LOCAL) 或 DME_HIBERNATE_ENTER.ind(PWR_REMOTE) | 图内标注；§9.10「The stack can enter hibernate mode from LinkUp state upon receipt of a request from the DME」 |
| 11 | Hibernate | LinkUp | DME_HIBERNATE_EXIT.req [Hibernate exit completed] / DME_HIBERNATE_EXIT.ind(PWR_LOCAL) 或 DME_HIBERNATE_EXIT.ind(PWR_REMOTE) | 图内标注；Table 105（DME_HIBERNATE_EXIT.req 仅在 Hibernate 状态允许） |
| 12 | Hibernate | LinkLost | PA_LM_LINKSTARTUP.ind / DME_LINKLOST.ind | 图内标注；Table 105（DME_LINKLOST.ind 在 Hibernate 状态允许） |
| 13 | LinkUp | LinkLost | PA_LM_LINKSTARTUP.ind / DME_LINKLOST.ind | 图内标注；Table 105（DME_LINKLOST.ind 在 LinkUp 状态允许） |
| 14 | LinkDown | test-mode (PHY) | DME_TEST_MODE.req / DME_TEST_MODE.cnf_L(SUCCESS)，或 PACP_TEST_MODE_req / DME_TEST_MODE.ind() | 图内标注；Table 105（DME_TEST_MODE.req 仅在 LinkDown 状态允许） |

备注:
- 图内箭头方向已逐条视读确认。`LinkLost` 在图中只有入边（来自 `LinkUp` 与 `Hibernate`），未画出边；按 Table 105，`DME_LINKSTARTUP.req` 仅在 `LinkDown` 状态允许，故 LinkLost 的恢复须先回到 LinkDown（见 §9.11 的重置与启动流程）。
- Table 105 给出了各状态对 DME 原语的限制（例如 DME_SET.req 在 OFF 与 Disabled 状态受限；DME_POWERMODE.req 仅在 LinkUp 状态允许），可作为上表「触发条件」的补充约束。
- 图内 `/Off(*)` 与脚注「(*) Any state other than the Off state」表示该转换的起点是除 Off 以外的任意状态。
- 本图是 DME/UniPro 栈层面的抽象状态图；PA 层内部的 Power Mode Change 状态（Idle / Check Capability / WaitCnf 等）见 Figure 46~50。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | DME_POWEROFF.req / |
| 2 | DME_POWEROFF.cnf_L |
| 3 | Off |
| 4 | Disabled |
| 5 | Hibernate |
| 6 | PA_LM_LINKSTARTUP.ind / |
| 7 | DME_POWERON.req / |
| 8 | DME_LINKLOST.ind |
| 9 | DME_POWERON.cnf_L |
| 10 | DME_RESET.req / |
| 11 | DME_HIBERNATE_ENTER.req |
| 12 | DME_RESET.cnf_L |
| 13 | [Hibernate completed] / |
| 14 | DME_HIBERNATE_ENTER.ind |
| 15 | DME_ENABLE.req / |
| 16 | (PWR_LOCAL) |
| 17 | DME_ENABLE.cnf_L |
| 18 | OR |
| 19 | LinkLost |
| 20 | DME_HIBERNATE_ENTER.ind |
| 21 | /Off(*) |
| 22 | (PWR_REMOTE) |
| 23 | DME_HIBERNATE_EXIT.req |
| 24 | (*) Any state other than the Off state |
| 25 | [Hibernate exit completed] / |
| 26 | DME_HIBERNATE_EXIT.ind |
| 27 | PA_LM_LINKSTARTUP.ind / |
| 28 | (PWR_LOCAL) |
| 29 | DME_LINKLOST.ind |
| 30 | OR |
| 31 | DME_HIBERNATE_EXIT.ind |
| 32 | (PWR_REMOTE) |
| 33 | DME_POWERMODE.req |
| 34 | PA_LM_LINKSTARTUP.ind / |
| 35 | [capability ok] \| / |
| 36 | DME_LINKSTARTUP.ind |
| 37 | DME_POWERMODE.cnf_L(SUCCESS) |
| 38 | LinkDown |
| 39 | LinkUp |
| 40 | LinkCfg |
| 41 | OR |
| 42 | DME_LINKSTARTUP.req |
| 43 | [remote power-mode change request] |
| 44 | [peer detected] / |
| 45 | DME_LINKSTARTUP.cnf_L(SUCCESS) |
| 46 | DME_LINKSTARTUP.req |
| 47 | [pwrmode done] |
| 48 | [no peer detected] / |
| 49 | DME_POWERMODE.ind |
| 50 | DME_LINKSTARTUP.cnf_L(FAILURE) |
| 51 | DME_TEST_MODE.req/ |
| 52 | DME_TEST_MODE.cnf_L(SUCCESS) |
| 53 | test-mode |
| 54 | OR |
| 55 | (PHY) |
| 56 | PACP_TEST_MODE_req/ |
| 57 | DME_TEST_MODE.ind() |


## Figure 106 — Default Boot Procedure

- 图号: Figure 106
- 类型: 流程图
- 所属章节: 9.11.1-9.11.3
- 图片: images/fig-106.png
- PDF 页: 318
- 人工校对: 已校对（Trae 依正文 §9.11.2 流程步骤核对 2026-09-24）

### 内容

本图为带生命线的消息序列图（MSC），即 §9.11.3 所列 "Default" 启动序列（§9.11.3 明确指出 Figure 106 为 Default）。参与方（生命线，从左到右）: `DME USER`, `DME`, `PA (L1.5)`, `DL (L2)`, `N (L3)`, `T (L4)`

步骤序列表（已依正文校正，2026-09-24）:

| # | 参与方（发送 → 接收） | 步骤 / 消息 | 依据 |
|---|---|---|---|
| 1 | —（DME 生命线上的状态框） | 初始状态: `Disabled` | §9.11.2、§9.3.1、Table 105 |
| 2 | DME USER → DME | DME_ENABLE.req（DME User 启动 boot 过程） | §9.11.2、§9.8.2.5、Table 105 |
| 3 | DME → PA (L1.5) | PA_LM_ENABLE_LAYER.req | §9.11.2 |
| 4 | PA (L1.5) → DME | PA_LM_ENABLE_LAYER.cnf_L（该层初始化完成） | §9.11.2 |
| 5 | DME → DL (L2) | DL_LM_ENABLE_LAYER.req（L1.5 报完成后才启用 L2） | §9.11.2 |
| 6 | DL (L2) → DME | DL_LM_ENABLE_LAYER.cnf_L | §9.11.2 |
| 7 | DME → N (L3) | N_LM_ENABLE_LAYER.req | §9.11.2 |
| 8 | N (L3) → DME | N_LM_ENABLE_LAYER.cnf_L | §9.11.2 |
| 9 | DME → T (L4) | T_LM_ENABLE_LAYER.req | §9.11.2 |
| 10 | T (L4) → DME | T_LM_ENABLE_LAYER.cnf_L | §9.11.2 |
| 11 | DME → DME USER | DME_ENABLE.cnf_L（DME 已启用所有层） | §9.11.2、§9.8.2.6 |
| 12 | —（DME 生命线上的状态框） | Link 到达 `LinkDown` 状态 | §9.11.2 |
| 13 | DME USER → DME | DME_LINKSTARTUP.req（把 Link 转到 LinkUp） | §9.11.2、§9.8.2.12、Table 105 |
| 14 | DME → PA (L1.5) | PA_LM_LINKSTARTUP.req（先启动 L1.5，执行 Link Startup Sequence） | §9.11.2、§9.8.2.12 |
| 15 | PA (L1.5) → DME | PA_LM_LINKSTARTUP.cnf_L(SUCCESS)（PHY 已可用） | §9.11.2 |
| 16 | DME → DL (L2) | DL_LM_LINKSTARTUP.req（L1.5 报成功后再启动 L2；L2 不早于 L1.5 开始 AFC 交换） | §9.11.2 |
| 17 | DL (L2) → DME | DL_LM_LINKSTARTUP.cnf_L | §9.11.2 |
| 18 | DME → DME USER | DME_LINKSTARTUP.cnf_L(SUCCESS) | §9.11.2、§9.8.2.13 |
| 19 | —（DME 生命线上的状态框） | Link 到达 `LinkUp` 状态；此后按 §9.11.2 配置 N_DeviceID/N_DeviceID_valid 与 T 层连接属性，boot 完成 | §9.11.2、§9.8.2.13 |

备注:
- 启用顺序为自下而上 L1.5→L2→L3→L4（§9.11.2「the DME enables a layer only after the layer below it has reported that it is enabled」；§9.8.2.5「The layers are enabled in order from bottom to top by the DME」），与 Table 105「DME_ENABLE.req 仅在 Disabled 状态有效」一致。
- Link Startup 阶段只涉及 L1.5 与 L2（图中无 N_LM_LINKSTARTUP / T_LM_LINKSTARTUP），与 §9.11.2「the DME shall startup L1.5 followed by L2」一致。
- `Disabled` / `LinkDown` / `LinkUp` 三个状态框都画在 DME 生命线上；所有箭头方向已逐条视读确认（req 由 DME USER/DME 发出，cnf_L 回到 DME）。§9.8.2.13 规定 cnf_L(FAILURE) 时 Link 保持 LinkDown，本图为成功路径。
- 各生命线底部的黑色实心矩形是 MSC 的生命线终止符，不是状态框。
- 类型说明: 本图为带生命线的 MSC，按语料既有分类更接近「时序图」而非「流程图」；依约束未改动 `类型` 字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | DME USER |
| 2 | DME |
| 3 | PA (L1.5) |
| 4 | DL (L2) |
| 5 | N (L3) |
| 6 | T (L4) |
| 7 | Disabled |
| 8 | DME_ENABLE.req |
| 9 | PA_LM_ENABLE_LAYER.req |
| 10 | PA_LM_ENABLE_LAYER.cnf_L |
| 11 | DL_LM_ENABLE_LAYER.req |
| 12 | DL_LM_ENABLE_LAYER.cnf_L |
| 13 | N_LM_ENABLE_LAYER.req |
| 14 | N_LM_ENABLE_LAYER.cnf_L |
| 15 | T_LM_ENABLE_LAYER.req |
| 16 | T_LM_ENABLE_LAYER.cnf_L |
| 17 | DME_ENABLE.cnf_L |
| 18 | LinkDown |
| 19 | DME_LINKSTARTUP.req |
| 20 | PA_LM_LINKSTARTUP.req |
| 21 | PA_LM_LINKSTARTUP.cnf_L(SUCCESS) |
| 22 | DL_LM_LINKSTARTUP.req |
| 23 | DL_LM_LINKSTARTUP.cnf_L |
| 24 | DME_LINKSTARTUP.cnf_L(SUCCESS) |
| 25 | LinkUp |


## Figure 107 — Peer Initiated Boot Procedure

- 图号: Figure 107
- 类型: 流程图
- 所属章节: 9.11.1-9.11.3
- 图片: images/fig-107.png
- PDF 页: 319
- 人工校对: 已校对（Trae 依正文 §9.11.2 流程步骤核对 2026-09-24）

### 内容

本图为带生命线的消息序列图（MSC），即 §9.11.3 所列 "Peer initiated" 启动序列（§9.11.3 明确指出 Figure 107 为 Peer initiated）。参与方（生命线，从左到右）: `DME USER`, `DME`, `PA (L1.5)`, `DL (L2)`, `N (L3)`, `T (L4)`

步骤序列表（已依正文校正，2026-09-24）:

| # | 参与方（发送 → 接收） | 步骤 / 消息 | 依据 |
|---|---|---|---|
| 1 | —（DME 生命线上的状态框） | 初始状态: `Disabled` | §9.11.2、§9.3.1、Table 105 |
| 2 | DME USER → DME | DME_ENABLE.req | §9.11.2、§9.8.2.5 |
| 3 | DME → PA (L1.5) | PA_LM_ENABLE_LAYER.req | §9.11.2 |
| 4 | PA (L1.5) → DME | PA_LM_ENABLE_LAYER.cnf_L | §9.11.2 |
| 5 | DME → DL (L2) | DL_LM_ENABLE_LAYER.req | §9.11.2 |
| 6 | DL (L2) → DME | DL_LM_ENABLE_LAYER.cnf_L | §9.11.2 |
| 7 | DME → N (L3) | N_LM_ENABLE_LAYER.req | §9.11.2 |
| 8 | N (L3) → DME | N_LM_ENABLE_LAYER.cnf_L | §9.11.2 |
| 9 | DME → T (L4) | T_LM_ENABLE_LAYER.req | §9.11.2 |
| 10 | T (L4) → DME | T_LM_ENABLE_LAYER.cnf_L | §9.11.2 |
| 11 | DME → DME USER | DME_ENABLE.cnf_L | §9.11.2、§9.8.2.6 |
| 12 | —（DME 生命线上的状态框） | Link 到达 `LinkDown` 状态 | §9.11.2 |
| 13 | DME USER → DME | DME_LINKSTARTUP.req（第一次尝试） | §9.11.2、§9.8.2.12、Table 105 |
| 14 | DME → PA (L1.5) | PA_LM_LINKSTARTUP.req | §9.11.2 |
| 15 | PA (L1.5) → DME | PA_LM_LINKSTARTUP.cnf_L(FAILURE)（对端已先行发起 Link Startup，本次本地启动失败） | §9.11.2、§5.4.2.7 |
| 16 | DME → DME USER | DME_LINKSTARTUP.cnf_L(FAILURE) | §9.8.2.13 |
| 17 | —（DME 生命线上的状态框） | Link 仍停留在 `LinkDown` 状态（图中第二次出现 LinkDown 框） | §9.8.2.13、§9.8.2.14 |
| 18 | PA (L1.5) → DME | PA_LM_LINKSTARTUP.ind（PA 层在 PWM-G1 收到 TRG_UPR0 触发、且未在执行 Link Startup Sequence，指示对端在建立 Link） | §5.4.2.7、§9.8.2.14 |
| 19 | DME → DME USER | DME_LINKSTARTUP.ind（对端发起了 Link start-up 的指示） | §9.8.2.14 |
| 20 | DME USER → DME | DME_LINKSTARTUP.req（DME User 以此完成 Link start-up） | §9.8.2.14 |
| 21 | DME → PA (L1.5) | PA_LM_LINKSTARTUP.req | §9.11.2 |
| 22 | PA (L1.5) → DME | PA_LM_LINKSTARTUP.cnf_L(SUCCESS) | §9.11.2 |
| 23 | DME → DL (L2) | DL_LM_LINKSTARTUP.req | §9.11.2 |
| 24 | DL (L2) → DME | DL_LM_LINKSTARTUP.cnf_L | §9.11.2 |
| 25 | DME → DME USER | DME_LINKSTARTUP.cnf_L(SUCCESS) | §9.11.2、§9.8.2.13 |
| 26 | —（DME 生命线上的状态框） | Link 到达 `LinkUp` 状态 | §9.11.2 |

备注:
- 与 Figure 106 的差别全在 Link Startup 阶段: 第一次 DME_LINKSTARTUP.req 返回 PA_LM_LINKSTARTUP.cnf_L(FAILURE) → DME_LINKSTARTUP.cnf_L(FAILURE)，Link 保持 LinkDown（§9.8.2.13「Otherwise the Link remains in the LinkDown state」）；随后 PA_LM_LINKSTARTUP.ind 上报对端已发起，DME 转为 DME_LINKSTARTUP.ind 交 DME User，DME User 再发一次 DME_LINKSTARTUP.req 才成功（§9.8.2.14）。
- 第 1–12 步（DME_ENABLE.req 到 LinkDown）与 Figure 106 完全相同；启用顺序同样是自下而上 L1.5→L2→L3→L4（§9.11.2）。
- 状态框 `Disabled` / `LinkDown`（出现两次）/ `LinkUp` 都画在 DME 生命线上；所有箭头方向已逐条视读确认（req 由 DME USER/DME 发出，cnf_L/ind 回到 DME USER 或 DME）。Table 105 与图中状态一致: DME_LINKSTARTUP.ind 仅在 LinkDown 有效、DME_LINKSTARTUP.req 仅在 LinkDown 有效。
- 各生命线底部的黑色实心矩形是 MSC 的生命线终止符，不是状态框。
- 类型说明: 本图为带生命线的 MSC，按语料既有分类更接近「时序图」而非「流程图」；依约束未改动 `类型` 字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | DME USER |
| 2 | DME |
| 3 | PA (L1.5) |
| 4 | DL (L2) |
| 5 | N (L3) |
| 6 | T (L4) |
| 7 | Disabled |
| 8 | DME_ENABLE.req |
| 9 | PA_LM_ENABLE_LAYER.req |
| 10 | PA_LM_ENABLE_LAYER.cnf_L |
| 11 | DL_LM_ENABLE_LAYER.req |
| 12 | DL_LM_ENABLE_LAYER.cnf_L |
| 13 | N_LM_ENABLE_LAYER.req |
| 14 | N_LM_ENABLE_LAYER.cnf_L |
| 15 | T_LM_ENABLE_LAYER.req |
| 16 | T_LM_ENABLE_LAYER.cnf_L |
| 17 | DME_ENABLE.cnf_L |
| 18 | LinkDown |
| 19 | DME_LINKSTARTUP.req |
| 20 | PA_LM_LINKSTARTUP.req |
| 21 | PA_LM_LINKSTARTUP.cnf_L(FAILURE) |
| 22 | DME_LINKSTARTUP.cnf_L(FAILURE) |
| 23 | LinkDown |
| 24 | PA_LM_LINKSTARTUP.ind |
| 25 | DME_LINKSTARTUP.ind |
| 26 | DME_LINKSTARTUP.req |
| 27 | PA_LM_LINKSTARTUP.req |
| 28 | PA_LM_LINKSTARTUP.cnf_L(SUCCESS) |
| 29 | DL_LM_LINKSTARTUP.req |
| 30 | DL_LM_LINKSTARTUP.cnf_L |
| 31 | DME_LINKSTARTUP.cnf_L(SUCCESS) |
| 32 | LinkUp |


## Figure 108 — Link Lost Triggered Boot Procedure

- 图号: Figure 108
- 类型: 流程图
- 所属章节: 9.11.1-9.11.3
- 图片: images/fig-108.png
- PDF 页: 320
- 人工校对: 已校对（Trae 依正文 §9.11.2 流程步骤核对 2026-09-24）

### 内容

本图为带生命线的消息序列图（MSC），即 §9.11.3 所述特殊情形: 对端发起的启动序列使 Link 到达 LinkUp，同时收到 DME_LINKLOST.ind。参与方（生命线，从左到右）: `DME USER`, `DME`, `PA (L1.5)`, `DL (L2)`, `N (L3)`, `T (L4)`

步骤序列表（已依正文校正，2026-09-24）:

| # | 参与方（发送 → 接收） | 步骤 / 消息 | 依据 |
|---|---|---|---|
| 1 | —（DME 生命线上的状态框） | 初始状态: `LinkUp` | §9.11.3、§9.8.2.15 |
| 2 | PA (L1.5) → DME | PA_LM_LINKSTARTUP.ind | §5.4.2.7 |
| 3 | DME → DME USER | DME_LINKLOST.ind（Link 处于 LinkUp 时收到 PA_LM_LINKSTARTUP.ind ⇒ 对端在重建 Link，Link 已丢失） | §9.8.2.15、Table 105 |
| 4 | —（DME 生命线上的状态框） | Link 进入 `LinkLost` 状态 | §9.8.2.15 |
| 5 | DME USER → DME | DME_RESET.req（DME User 必须 reset 才能重做 boot 序列） | §9.8.2.15、§9.8.2.7 |
| 6 | DME → PA (L1.5) | PA_LM_RESET.req | §9.3.1 |
| 7 | PA (L1.5) → DME | PA_LM_RESET.cnf_L | §9.3.1 |
| 8 | —（DME 生命线上的省略号 `...`） | DME 与 DL (L2)、N (L3) 之间的 RESET 原语在图中省略 | §9.3.1 |
| 9 | DME → T (L4) | T_LM_RESET.req（reset 顺序自下而上 L1.5→L4，T 层最后） | §9.3.1 |
| 10 | T (L4) → DME | T_LM_RESET.cnf_L | §9.3.1 |
| 11 | DME → DME USER | DME_RESET.cnf_L | §9.8.2.8 |
| 12 | —（DME 生命线上的状态框） | Link 进入 `Disabled` 状态 | §9.8.2.7、§9.3.1 |
| 13 | DME USER → DME | DME_ENABLE.req | §9.11.2、§9.8.2.5、Table 105 |
| 14 | DME → PA (L1.5) | PA_LM_ENABLE_LAYER.req | §9.11.2 |
| 15 | PA (L1.5) → DME | PA_LM_ENABLE_LAYER.cnf_L | §9.11.2 |
| 16 | —（DME 生命线上的省略号 `...`） | DME 与 DL (L2)、N (L3) 之间的 ENABLE_LAYER 原语在图中省略 | §9.11.2 |
| 17 | DME → T (L4) | T_LM_ENABLE_LAYER.req（enable 顺序自下而上，T 层最后） | §9.11.2 |
| 18 | T (L4) → DME | T_LM_ENABLE_LAYER.cnf_L | §9.11.2 |
| 19 | DME → DME USER | DME_ENABLE.cnf_L | §9.11.2、§9.8.2.6 |
| 20 | —（DME 生命线上的状态框） | Link 进入 `LinkDown` 状态 | §9.11.2 |
| 21 | DME USER → DME | DME_LINKSTARTUP.req | §9.11.2、§9.8.2.12、Table 105 |
| 22 | DME → PA (L1.5) | PA_LM_LINKSTARTUP.req | §9.11.2 |
| 23 | PA (L1.5) → DME | PA_LM_LINKSTARTUP.cnf_L(SUCCESS) | §9.11.2 |
| 24 | DME → DL (L2) | DL_LM_LINKSTARTUP.req | §9.11.2 |
| 25 | DL (L2) → DME | DL_LM_LINKSTARTUP.cnf_L | §9.11.2 |
| 26 | DME → DME USER | DME_LINKSTARTUP.cnf_L(SUCCESS) | §9.11.2、§9.8.2.13 |
| 27 | —（DME 生命线上的状态框） | Link 到达 `LinkUp` 状态 | §9.11.2 |

备注:
- 图内顶部注记: "User may at this point read the CPort buffers etc, and then proceed with the normal bootup sequence."（虚线指向 DME USER 生命线，位置在 LinkUp 状态框与 DME_RESET.req 之间）——即 LinkLost 后由 DME User 先读取 CPort buffer 等，再走正常 boot 序列。
- reset 与 enable 均为自下而上顺序（§9.3.1「The DME shall address the layers in bottom up order (L1.5 to L4)」、§9.11.2「beginning with L1.5 up to L4」），图中仅显式画出 PA (L1.5) 与 T (L4)，中间的 DL/N 以 `...` 省略；`T_LM_RESET.req` / `T_LM_ENABLE_LAYER.req` 的箭头自 DME 生命线跨过 DL、N 生命线直达 T 生命线（已视读确认）。
- 状态框序列为 `LinkUp` → `LinkLost` → `Disabled` → `LinkDown` → `LinkUp`；与 §9.10「After Power On, the stack is in the Disabled state ... It then moves to the LinkDown state ... the stack moves to the LinkUp state」及 §9.8.2.15 的 LinkLost 分支一致，也与 Table 105 的状态限制一致（DME_LINKLOST.ind 仅在非 LinkUp/Hibernate 状态之外无效，即只在 LinkUp/Hibernate 有效；DME_RESET.req 使栈回到 Disabled）。
- 所有箭头方向已逐条视读确认（req 由 DME USER/DME 发出，cnf_L/ind 回到 DME USER 或 DME）。
- 各生命线底部的黑色实心矩形是 MSC 的生命线终止符，不是状态框。
- 类型说明: 本图为带生命线的 MSC，按语料既有分类更接近「时序图」而非「流程图」；依约束未改动 `类型` 字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | User may at this |
| 2 | point read the CPort |
| 3 | buffers etc, and then |
| 4 | proceed with the normal |
| 5 | bootup sequence. |
| 6 | DME USER |
| 7 | DME |
| 8 | PA (L1.5) |
| 9 | DL (L2) |
| 10 | N (L3) |
| 11 | T (L4) |
| 12 | LinkUp |
| 13 | PA_LM_LINKSTARTUP.ind |
| 14 | DME_LINKLOST.ind |
| 15 | LinkLost |
| 16 | DME_RESET.req |
| 17 | PA_LM_RESET.req |
| 18 | PA_LM_RESET.cnf_L |
| 19 | ... |
| 20 | T_LM_RESET.req |
| 21 | T_LM_RESET.cnf_L |
| 22 | DME_RESET.cnf_L |
| 23 | Disabled |
| 24 | DME_ENABLE.req |
| 25 | PA_LM_ENABLE_LAYER.req |
| 26 | PA_LM_ENABLE_LAYER.cnf_L |
| 27 | ... |
| 28 | T_LM_ENABLE_LAYER.req |
| 29 | T_LM_ENABLE_LAYER.cnf_L |
| 30 | DME_ENABLE.cnf_L |
| 31 | LinkDown |
| 32 | DME_LINKSTARTUP.req |
| 33 | PA_LM_LINKSTARTUP.req |
| 34 | PA_LM_LINKSTARTUP.cnf_L(SUCCESS) |
| 35 | DL_LM_LINKSTARTUP.req |
| 36 | DL_LM_LINKSTARTUP.cnf_L |
| 37 | DME_LINKSTARTUP.cnf_L(SUCCESS) |
| 38 | LinkUp |


## Figure 109 — DME_QoS.ind Generation for Inbound Link Monitoring

- 图号: Figure 109
- 类型: 框图
- 所属章节: 9.13.1-9.13.3
- 图片: images/fig-109.png
- PDF 页: 323
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | DL_LM_ ERROR.ind(CRC_ ERROR) |
| 2 | PA_LM_RX_ SYMBOL_CNT.ind |
| 3 | 2**(RX_ DATA_OFL+10) |
| 4 | Byte Count Overflow |
| 5 | RX QoS counter |
| 6 | DME_QoS.ind(RX), |
| 7 | Latching |
| 8 | DME_RX_QoS_COUNT |
| 9 | DME_RX_CRC_ ERROR |
| 10 | Error Threshold |
| 11 | DME_RX_DL_LM_ERROR |
| 12 | time |


## Figure 110 — Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.61)

- 图号: Figure 110
- 类型: 时序图
- 所属章节: A.1
- 图片: images/fig-110.png
- PDF 页: 328
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | A.1 |
| 2 | PowerMode Change |
| 3 | RCT |
| 4 | BURST |
| 5 | SLEEP/STALL |
| 6 | PMC BURST |
| 7 | ACTIVATE |
| 8 | LRST |
| 9 | SLEEP |
| 10 | PMC BURST |
| 11 | SLEEP/STALL |
| 12 | Save |
| 13 | M-TX 0 |
| 14 | SaveConfig |
| 15 | PACP_PWR |
| 16 | TActivate |
| 17 | Config |
| 18 | GEAR X |
| 19 | req(X,1;Y,1) |
| 20 | (activated) |
| 21 | MODE X |
| 22 | GEAR U |
| 23 | PWM-G1 |
| 24 | MK0,MK1 |
| 25 | MK2,FLR |
| 26 | MK0,MK1 |
| 27 | configure (X) |
| 28 | MODE U |
| 29 | M-Ctrl-CfgReady.request |
| 30 | Local |
| 31 | RCT |
| 32 | RCT |
| 33 | HIBERN8 |
| 34 | ACTIVATE |
| 35 | DUMMY BURST |
| 36 | ACTIVATE |
| 37 | LRST |
| 38 | SLEEP |
| 39 | DUMMY BURST |
| 40 | Save |
| 41 | TActivate |
| 42 | M-TX 1 |
| 43 | DIF-Z |
| 44 | FLR sequence |
| 45 | Config |
| 46 | GEAR X |
| 47 | (inactive) |
| 48 | GEAR U |
| 49 | MK0,FLR |
| 50 | MK2,FLR |
| 51 | MK0,FLR |
| 52 | PWM-G1 |
| 53 | MODE X |
| 54 | MODE U |
| 55 | configure (X, H8) |
| 56 | HIBERN8 |
| 57 | M-Ctrl-CfgReady.request |
| 58 | RCT |
| 59 | SLEEP/ |
| 60 | BURST |
| 61 | SLEEP/STALL |
| 62 | PMC BURST |
| 63 | ACTIVATE |
| 64 | LRST |
| 65 | SLEEP |
| 66 | PMC BURST |
| 67 | STALL |
| 68 | NoConfig |
| 69 | Save |
| 70 | M-RX 0 |
| 71 | corrupted PACP_ |
| 72 | TActivate |
| 73 | PACP_PWR |
| 74 | SaveConfig |
| 75 | Time |
| 76 | Config |
| 77 | PWR_cnf |
| 78 | cnf(OK) |
| 79 | (activated) |
| 80 | PWM-G1 |
| 81 | GEAR V |
| 82 | GEAR Y |
| 83 | MK0,MK1 |
| 84 | MK2,FLR |
| 85 | MK0,MK1 |
| 86 | configure (Y) |
| 87 | MODE V |
| 88 | MODE Y |
| 89 | Local |
| 90 | M-Ctrl-CfgReady.request |
| 91 | RCT |
| 92 | DUMMY BURST |
| 93 | LRST |
| 94 | HIBERN8 |
| 95 | ACTIVATE |
| 96 | DUMMY BURST |
| 97 | M-RX Save state, mismatching configuration |
| 98 | THibern8_ |
| 99 | Enter_RX |
| 100 | Save |
| 101 | TActivate |
| 102 | M-RX 1 |
| 103 | DIF-Z |
| 104 | FLR sequence |
| 105 | Config |
| 106 | (inactive) |
| 107 | GEAR V |
| 108 | GEAR Y |
| 109 | MK0,FLR |
| 110 | MK2,FLR |
| 111 | PWM-G1 |
| 112 | MK0,FLR |
| 113 | MK2,FLR |
| 114 | MODE V |
| 115 | MODE Y |
| 116 | configure (Y, H8) |
| 117 | HIBERN8 |
| 118 | M-Ctrl-CfgReady.request |
| 119 | RCT |
| 120 | BURST |
| 121 | SLEEP/STALL |
| 122 | PMC BURST |
| 123 | ACTIVATE |
| 124 | LRST |
| 125 | SLEEP |
| 126 | PMC BURST |
| 127 | Save |
| 128 | M-RX 0 |
| 129 | GEAR X |
| 130 | PACP_PWR |
| 131 | TActivate |
| 132 | SaveConfig |
| 133 | Config |
| 134 | req(X,1;Y,1) |
| 135 | (activated) |
| 136 | MODE X |
| 137 | GEAR U |
| 138 | PWM-G1 |
| 139 | MK0,MK1 |
| 140 | MK2,FLR |
| 141 | MK0,MK1 |
| 142 | configure (X) |
| 143 | MODE U |
| 144 | M-Ctrl-CfgReady.request |
| 145 | Peer |
| 146 | RCT |
| 147 | HIBERN8 |
| 148 | ACTIVATE |
| 149 | DUMMY BURST |
| 150 | M-RX configured to HIBERN8, mismatching configuration |
| 151 | TActivate |
| 152 | M-RX 1 |
| 153 | DIF-Z |
| 154 | FLR sequence |
| 155 | GEAR X |
| 156 | (inactive) |
| 157 | GEAR U |
| 158 | MK0,FLR |
| 159 | MK2,FLR |
| 160 | MK0,FLR |
| 161 | PWM-G1 |
| 162 | MODE X |
| 163 | MODE U |
| 164 | configure (X,H8) |
| 165 | configure (X, H8) |
| 166 | HIBERN8 |
| 167 | M-Ctrl-CfgReady.request |
| 168 | RCT |
| 169 | BURST |
| 170 | SLEEP/STALL |
| 171 | PMC BURST |
| 172 | ACTIVATE |
| 173 | LRST |
| 174 | SLEEP |
| 175 | PMC BURST |
| 176 | NoConfig |
| 177 | Save |
| 178 | M-TX 0 |
| 179 | PACP_ |
| 180 | PACP_PWR |
| 181 | SaveConfig |
| 182 | Time |
| 183 | Config |
| 184 | PWR_cnf(OK) |
| 185 | cnf(OK) |
| 186 | (activated) |
| 187 | PWM-G1 |
| 188 | GEAR V |
| 189 | GEAR Y |
| 190 | MK0,MK1 |
| 191 | MK2,FLR |
| 192 | MK0,MK1 |
| 193 | configure (Y) |
| 194 | configure (Y) |
| 195 | MODE V |
| 196 | MODE Y |
| 197 | M-Ctrl-CfgReady.request |
| 198 | M-Ctrl-CfgReady.request |
| 199 | Peer |
| 200 | RCT |
| 201 | ACTIV |
| 202 | DUMMY BURST |
| 203 | HIBERN8 |
| 204 | ACTIVATE |
| 205 | DUMMY BURST |
| 206 | HIBERN8 |
| 207 | LRST |
| 208 | THibern8_ |
| 209 | ATE |
| 210 | Enter_TX |
| 211 | Save |
| 212 | TActiv |
| 213 | TActivate |
| 214 | M-TX 1 |
| 215 | DIF-Z |
| 216 | FLR sequence |
| 217 | Config |
| 218 | ate |
| 219 | (inactive) |
| 220 | GEAR V |
| 221 | GEAR Y |
| 222 | MK0,FLR |
| 223 | MK2,FLR |
| 224 | MK0,FLR |
| 225 | MK2,FLR |
| 226 | PWM-G1 |
| 227 | MODE V |
| 228 | MODE Y |
| 229 | configure (Y, H8) |
| 230 | HIBERN8 |
| 231 | M-Ctrl-CfgReady.request |


## Figure 111 — Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.8)

- 图号: Figure 111
- 类型: 时序图
- 所属章节: A.1
- 图片: images/fig-111.png
- PDF 页: 329
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RCT |
| 2 | BURST/ |
| 3 | BURST |
| 4 | SLEEP/STALL |
| 5 | PMC BURST |
| 6 | ACTIVATE |
| 7 | LRST |
| 8 | SLEEP |
| 9 | PMC BURST |
| 10 | ADAPT |
| 11 | Save |
| 12 | GEAR X |
| 13 | M-TX 0 |
| 14 | PACP_PWR |
| 15 | TActivate |
| 16 | SaveConfig |
| 17 | Config |
| 18 | req(X,1;Y,1) |
| 19 | MODE X |
| 20 | req(X,1;Y,1) |
| 21 | (activated) |
| 22 | GEAR U |
| 23 | PWM-G1 |
| 24 | MK0,MK1 |
| 25 | MK2,FLR |
| 26 | MK0,MK1 |
| 27 | configure (X) |
| 28 | MODE U |
| 29 | M-Ctrl-CfgReady.request |
| 30 | Local |
| 31 | RCT |
| 32 | HIBERN8 |
| 33 | ACTIVATE |
| 34 | LRST |
| 35 | SLEEP |
| 36 | DUMMY BURST |
| 37 | GEAR X |
| 38 | Save |
| 39 | DIF-Z |
| 40 | TActivate |
| 41 | FLR Sequence |
| 42 | M-TX 1 |
| 43 | DIF-Z |
| 44 | Config |
| 45 | (inactive) |
| 46 | HIBERN8 |
| 47 | PWM-G1 |
| 48 | MK0,FLR |
| 49 | HIBERN8 |
| 50 | configure (X,H8Exit) |
| 51 | configure (X,H8) |
| 52 | M-Ctrl-CfgReady.request |
| 53 | RCT |
| 54 | BURST/ |
| 55 | BURST |
| 56 | SLEEP/STALL |
| 57 | PMC BURST |
| 58 | ACTIVATE |
| 59 | LRST |
| 60 | SLEEP |
| 61 | PMC BURST |
| 62 | ADAPT |
| 63 | NoConfig |
| 64 | Save |
| 65 | M-RX 0 |
| 66 | corrupted PACP_ |
| 67 | TActivate |
| 68 | PACP_PWR |
| 69 | SaveConfig |
| 70 | Time |
| 71 | Config |
| 72 | PWR_cnf |
| 73 | cnf(OK) |
| 74 | (activated) |
| 75 | PWM-G1 |
| 76 | GEAR V |
| 77 | GEAR Y |
| 78 | MK0,MK1 |
| 79 | MK2,FLR |
| 80 | MK0,MK1 |
| 81 | configure (Y) |
| 82 | MODE V |
| 83 | MODE Y |
| 84 | Local |
| 85 | M-Ctrl-CfgReady.request |
| 86 | RCT |
| 87 | ACTIVATE |
| 88 | LRST |
| 89 | SLEEP |
| 90 | DUMMY BURST |
| 91 | DIF-Z |
| 92 | Save |
| 93 | TActivate |
| 94 | DIF-Z |
| 95 | FLR Sequence |
| 96 | M-RX 1 |
| 97 | Config |
| 98 | DIF-Z |
| 99 | (inactive) |
| 100 | PWM-G1 |
| 101 | MK2,FLR |
| 102 | MK0,FLR |
| 103 | HIBERN8 |
| 104 | configure (Y,H8) |
| 105 | M-Ctrl-CfgReady.request |
| 106 | RCT |
| 107 | BURST/ |
| 108 | BURST |
| 109 | ADAPT |
| 110 | Save |
| 111 | M-RX 0 |
| 112 | GEAR X |
| 113 | PACP_PWR |
| 114 | TActivate |
| 115 | SaveConfig |
| 116 | Config |
| 117 | req(X,1;Y,1) |
| 118 | (activated) |
| 119 | MODE X |
| 120 | GEAR U |
| 121 | PWM-G1 |
| 122 | MK0,MK1 |
| 123 | MK2,FLR |
| 124 | MK0,MK1 |
| 125 | configure (X) |
| 126 | MODE U |
| 127 | Peer |
| 128 | configure (X) |
| 129 | M-Ctrl-CfgReady.request |
| 130 | M-Ctrl-CfgReady.request |
| 131 | HIBERN8 |
| 132 | ACTIVATE |
| 133 | LRST |
| 134 | SLEEP |
| 135 | DUMMY BURST |
| 136 | M-RX 1 |
| 137 | Save |
| 138 | DIF-Z |
| 139 | (inactive) |
| 140 | TActivate |
| 141 | FLR Sequence |
| 142 | DIF-Z |
| 143 | Config |
| 144 | HIBERN8 |
| 145 | PWM-G1 |
| 146 | MK0,FLR |
| 147 | configure (X,H8Exit) |
| 148 | configure (X,H8) |
| 149 | M-Ctrl-CfgReady.request |
| 150 | RCT |
| 151 | BURST/ |
| 152 | BURST |
| 153 | SLEEP/STALL |
| 154 | PMC BURST |
| 155 | ACTIVATE |
| 156 | LRST |
| 157 | SLEEP |
| 158 | PMC BURST |
| 159 | ADAPT |
| 160 | NoConfig |
| 161 | Save |
| 162 | M-TX 0 |
| 163 | PACP_ |
| 164 | TActivate |
| 165 | PACP_PWR |
| 166 | SaveConfig |
| 167 | Time |
| 168 | Config |
| 169 | PWR_cnf(OK) |
| 170 | cnf(OK) |
| 171 | (activated) |
| 172 | PWM-G1 |
| 173 | GEAR V |
| 174 | GEAR Y |
| 175 | MK0,MK1 |
| 176 | MK2,FLR |
| 177 | MK0,MK1 |
| 178 | configure (Y) |
| 179 | configure (Y) |
| 180 | MODE V |
| 181 | MODE Y |
| 182 | M-Ctrl-CfgReady.request |
| 183 | M-Ctrl-CfgReady.request |
| 184 | Peer |
| 185 | RCT |
| 186 | ACTIVATE |
| 187 | LRST |
| 188 | SLEEP |
| 189 | DUMMY BURST |
| 190 | DIF-Z |
| 191 | Save |
| 192 | TActivate |
| 193 | FLR Sequence |
| 194 | M-TX 1 |
| 195 | DIF-Z |
| 196 | Config |
| 197 | (inactive) |
| 198 | PWM-G1 |
| 199 | configure (H8Exit) |
| 200 | HIBERN8 |
| 201 | MK2,FLR |
| 202 | MK0,FLR |
| 203 | configure (Y,H8) |
| 204 | M-Ctrl-CfgReady.request |
| 205 | M-Ctrl-CfgReady.request |


## Figure 112 — Single Lane to Dual Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.61)

- 图号: Figure 112
- 类型: 时序图
- 所属章节: A.1
- 图片: images/fig-112.png
- PDF 页: 330
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RCT |
| 2 | BURST |
| 3 | SLEEP/STALL |
| 4 | PMC BURST |
| 5 | ACTIVATE |
| 6 | LRST |
| 7 | SLEEP |
| 8 | PMC BURST |
| 9 | Save |
| 10 | M-TX 0 |
| 11 | GEAR X |
| 12 | PACP_PWR |
| 13 | TActivate |
| 14 | PACP_PWR |
| 15 | SaveConfig |
| 16 | Config |
| 17 | req(X,2;Y,2) |
| 18 | (activated) |
| 19 | MODE X |
| 20 | GEAR U |
| 21 | PWM-G1 |
| 22 | MK0,MK1 |
| 23 | MK2,FLR |
| 24 | MK0,MK1 |
| 25 | configure (X) |
| 26 | MODE U |
| 27 | M-Ctrl-CfgReady.request |
| 28 | Local |
| 29 | RCT |
| 30 | RCT |
| 31 | BURST |
| 32 | HIBERN8 |
| 33 | ACTIVATE |
| 34 | DUMMY BURST |
| 35 | ACTIVATE |
| 36 | LRST |
| 37 | SLEEP |
| 38 | DUMMY BURST |
| 39 | Save |
| 40 | GEAR X |
| 41 | SaveConfig |
| 42 | TActivate |
| 43 | M-TX 1 |
| 44 | DIF-Z |
| 45 | FLR sequence |
| 46 | Config |
| 47 | MODE X |
| 48 | (inactive) |
| 49 | GEAR U |
| 50 | MK0,FLR |
| 51 | MK2,FLR |
| 52 | MK0,FLR |
| 53 | PWM-G1 |
| 54 | MODE U |
| 55 | configure (X) |
| 56 | HIBERN8 |
| 57 | M-Ctrl-CfgReady.request |
| 58 | RCT |
| 59 | BURST |
| 60 | SLEEP/STALL |
| 61 | PMC BURST |
| 62 | ACTIVATE |
| 63 | LRST |
| 64 | SLEEP |
| 65 | PMC BURST |
| 66 | NoConfig |
| 67 | Save |
| 68 | M-RX 0 |
| 69 | corrupted PACP_ |
| 70 | TActivate |
| 71 | PACP_PWR |
| 72 | SaveConfig |
| 73 | Time |
| 74 | Config |
| 75 | PWR_cnf |
| 76 | cnf(OK) |
| 77 | (activated) |
| 78 | PWM-G1 |
| 79 | GEAR V |
| 80 | GEAR Y |
| 81 | MK0,MK1 |
| 82 | MK2,FLR |
| 83 | MK0,MK1 |
| 84 | MK2,FLR |
| 85 | configure (Y) |
| 86 | MODE V |
| 87 | MODE Y |
| 88 | Local |
| 89 | M-Ctrl-CfgReady.request |
| 90 | RCT |
| 91 | BURST |
| 92 | DUMMY BURST |
| 93 | HIBERN8 |
| 94 | ACTIVATE |
| 95 | DUMMY BURST |
| 96 | ACTIVATE |
| 97 | LRST |
| 98 | Save |
| 99 | TActivate |
| 100 | M-RX 1 |
| 101 | DIF-Z |
| 102 | SaveConfig |
| 103 | FLR sequence |
| 104 | Config |
| 105 | (inactive) |
| 106 | MK0,FLR |
| 107 | MK2,FLR |
| 108 | PWM-G1 |
| 109 | MK2,FLR |
| 110 | MK0,FLR |
| 111 | GEAR Y |
| 112 | GEAR V |
| 113 | configure (Y) |
| 114 | MODE Y |
| 115 | MODE V |
| 116 | M-Ctrl-CfgReady.request |
| 117 | RCT |
| 118 | BURST |
| 119 | SLEEP/STALL |
| 120 | PMC BURST |
| 121 | ACTIVATE |
| 122 | LRST |
| 123 | SLEEP |
| 124 | PMC BURST |
| 125 | Save |
| 126 | M-RX 0 |
| 127 | GEAR X |
| 128 | PACP_PWR |
| 129 | TActivate |
| 130 | SaveConfig |
| 131 | Config |
| 132 | req(X,2;Y,2) |
| 133 | (activated) |
| 134 | MODE X |
| 135 | GEAR U |
| 136 | PWM-G1 |
| 137 | MK0,MK1 |
| 138 | MK2,FLR |
| 139 | MK0,MK1 |
| 140 | configure (X) |
| 141 | MODE U |
| 142 | configure (X) |
| 143 | M-Ctrl-CfgReady.request |
| 144 | Peer |
| 145 | M-Ctrl-CfgReady.request |
| 146 | RCT |
| 147 | BURST |
| 148 | HIBERN8 |
| 149 | ACTIVATE |
| 150 | DUMMY BURST |
| 151 | ACTIVATE |
| 152 | LRST |
| 153 | SLEEP |
| 154 | DUMMY BURST |
| 155 | Save |
| 156 | GEAR X |
| 157 | TActivate |
| 158 | M-RX 1 |
| 159 | DIF-Z |
| 160 | SaveConfig |
| 161 | FLR sequence |
| 162 | Config |
| 163 | MODE X |
| 164 | (inactive) |
| 165 | GEAR U |
| 166 | MK0,FLR |
| 167 | MK2,FLR |
| 168 | MK0,FLR |
| 169 | PWM-G1 |
| 170 | MODE U |
| 171 | configure (X) |
| 172 | HIBERN8 |
| 173 | M-Ctrl-CfgReady.request |
| 174 | RCT |
| 175 | BURST |
| 176 | SLEEP/STALL |
| 177 | PMC BURST |
| 178 | ACTIVATE |
| 179 | LRST |
| 180 | SLEEP |
| 181 | PMC BURST |
| 182 | NoConfig |
| 183 | Save |
| 184 | M-TX 0 |
| 185 | PACP_ |
| 186 | TActivate |
| 187 | PACP_PWR |
| 188 | SaveConfig |
| 189 | Time |
| 190 | Config |
| 191 | PWR_cnf(OK) |
| 192 | cnf(OK) |
| 193 | (activated) |
| 194 | PWM-G1 |
| 195 | GEAR V |
| 196 | GEAR Y |
| 197 | MK0,MK1 |
| 198 | MK2,FLR |
| 199 | MK0,MK1 |
| 200 | configure (Y) |
| 201 | configure (Y) |
| 202 | MODE V |
| 203 | MODE Y |
| 204 | M-Ctrl-CfgReady.request |
| 205 | M-Ctrl-CfgReady.request |
| 206 | Peer |
| 207 | RCT |
| 208 | BURST |
| 209 | DUMMY BURST |
| 210 | HIBERN8 |
| 211 | ACTIVATE |
| 212 | DUMMY BURST |
| 213 | ACTIVATE |
| 214 | LRST |
| 215 | Save |
| 216 | TActivate |
| 217 | M-TX 1 |
| 218 | DIF-Z |
| 219 | SaveConfig |
| 220 | FLR sequence |
| 221 | Config |
| 222 | (inactive) |
| 223 | GEAR V |
| 224 | MK0,FLR |
| 225 | MK2,FLR |
| 226 | PWM-G1 |
| 227 | MK2,FLR |
| 228 | MK0,FLR |
| 229 | GEAR Y |
| 230 | MODE V |
| 231 | configure (Y) |
| 232 | MODE Y |
| 233 | HIBERN8 |
| 234 | M-Ctrl-CfgReady.request |


## Figure 113 — Single Lane to Dual Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.8)

- 图号: Figure 113
- 类型: 时序图
- 所属章节: A.1
- 图片: images/fig-113.png
- PDF 页: 331
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RCT |
| 2 | BURST/ |
| 3 | BURST |
| 4 | SLEEP/STALL |
| 5 | PMC BURST |
| 6 | ACTIVATE |
| 7 | LRST |
| 8 | SLEEP |
| 9 | PMC BURST |
| 10 | ADAPT |
| 11 | Save |
| 12 | M-TX 0 |
| 13 | GEAR X |
| 14 | PACP_PWR |
| 15 | TActivate |
| 16 | PACP_PWR |
| 17 | SaveConfig |
| 18 | Config |
| 19 | req(X,2;Y,2) |
| 20 | (activated) |
| 21 | MODE X |
| 22 | GEAR U |
| 23 | PWM-G1 |
| 24 | MK0,MK1 |
| 25 | MK2,FLR |
| 26 | MK0,MK1 |
| 27 | configure (X) |
| 28 | MODE U |
| 29 | M-Ctrl-CfgReady.request |
| 30 | Local |
| 31 | RCT |
| 32 | HIBERN8 |
| 33 | ACTIVATE |
| 34 | LRST |
| 35 | SLEEP |
| 36 | DUMMY BURST |
| 37 | Save |
| 38 | M-TX 1 |
| 39 | DIF-Z |
| 40 | TActivate |
| 41 | FLR Sequence |
| 42 | Config |
| 43 | (inactive) |
| 44 | GEAR X |
| 45 | configure (H8Exit) |
| 46 | PWM-G1 |
| 47 | MK0,FLR |
| 48 | HIBERN8 |
| 49 | MODE X |
| 50 | configure (X) |
| 51 | M-Ctrl-CfgReady.request |
| 52 | M-Ctrl-CfgReady.request |
| 53 | RCT |
| 54 | BURST/ |
| 55 | BURST |
| 56 | SLEEP/STALL |
| 57 | PMC BURST |
| 58 | ACTIVATE |
| 59 | LRST |
| 60 | SLEEP |
| 61 | PMC BURST |
| 62 | ADAPT |
| 63 | NoConfig |
| 64 | Save |
| 65 | M-RX 0 |
| 66 | corrupted PACP_ |
| 67 | TActivate |
| 68 | PACP_PWR |
| 69 | SaveConfig |
| 70 | GEAR V |
| 71 | GEAR Y |
| 72 | Time |
| 73 | Config |
| 74 | PWR_cnf |
| 75 | cnf(OK) |
| 76 | (activated) |
| 77 | MODE V |
| 78 | MODE Y |
| 79 | PWM-G1 |
| 80 | MK0,MK1 |
| 81 | MK2,FLR |
| 82 | MK0,MK1 |
| 83 | MK2,FLR |
| 84 | MK0,MK1 |
| 85 | configure (Y) |
| 86 | Local |
| 87 | M-Ctrl-CfgReady.request |
| 88 | BURST/ |
| 89 | RCT |
| 90 | ADAPT |
| 91 | LRST |
| 92 | SLEEP |
| 93 | DUMMY BURST |
| 94 | HIBERN8 |
| 95 | Save |
| 96 | DIF-Z |
| 97 | TActivate |
| 98 | SaveConfig |
| 99 | FLR Sequence |
| 100 | Config |
| 101 | GEAR Y |
| 102 | M-RX 1 |
| 103 | DIF-Z |
| 104 | PWM-G1 |
| 105 | MODE Y |
| 106 | MK0,FLR |
| 107 | MK2,FLR |
| 108 | (inactive) |
| 109 | HIBERN8 |
| 110 | configure (Y) |
| 111 | HIBERN8 |
| 112 | M-Ctrl-CfgReady.request |
| 113 | BURST/ |
| 114 | RCT |
| 115 | ADAPT |
| 116 | BURST |
| 117 | SLEEP/STALL |
| 118 | PMC BURST |
| 119 | ACTIVATE |
| 120 | LRST |
| 121 | SLEEP |
| 122 | PMC BURST |
| 123 | Save |
| 124 | M-RX 0 |
| 125 | GEAR X |
| 126 | PACP_PWR |
| 127 | TActivate |
| 128 | SaveConfig |
| 129 | Config |
| 130 | req(X,2;Y,2) |
| 131 | (activated) |
| 132 | MODE X |
| 133 | GEAR U |
| 134 | PWM-G1 |
| 135 | MK0,MK1 |
| 136 | MK2,FLR |
| 137 | MK0,MK1 |
| 138 | MODE U |
| 139 | configure (X) |
| 140 | Peer |
| 141 | M-Ctrl-CfgReady.request |
| 142 | BURST/ |
| 143 | ADAPT |
| 144 | DUMMY BURST |
| 145 | RCT |
| 146 | Save |
| 147 | M-RX 1 |
| 148 | GEAR X |
| 149 | DIF-Z |
| 150 | TActivate |
| 151 | DIF-Z |
| 152 | FLR Sequence |
| 153 | Config |
| 154 | (inactive) |
| 155 | MODE X |
| 156 | PWM-G1 |
| 157 | configure (X) |
| 158 | MK0,FLR |
| 159 | configure (X) |
| 160 | HIBERN8 |
| 161 | M-Ctrl-CfgReady.request |
| 162 | configure (X) |
| 163 | M-Ctrl-CfgReady.request |
| 164 | M-Ctrl-CfgReady.request |
| 165 | BURST/ |
| 166 | RCT |
| 167 | ADAPT |
| 168 | BURST |
| 169 | SLEEP/STALL |
| 170 | PMC BURST |
| 171 | ACTIVATE |
| 172 | LRST |
| 173 | SLEEP |
| 174 | PMC BURST |
| 175 | NoConfig |
| 176 | Save |
| 177 | M-TX 0 |
| 178 | GEAR Y |
| 179 | PACP_ |
| 180 | GEAR V |
| 181 | PACP_ |
| 182 | TActivate |
| 183 | PACP_PWR |
| 184 | SaveConfig |
| 185 | Time |
| 186 | Config |
| 187 | PWR_cnf(OK) |
| 188 | cnf(OK) |
| 189 | (activated) |
| 190 | MODE Y |
| 191 | MODE V |
| 192 | PWM-G1 |
| 193 | MK0,MK1 |
| 194 | MK2,FLR |
| 195 | MK0,MK1 |
| 196 | configure (Y) |
| 197 | Peer |
| 198 | M-Ctrl-CfgReady.request |
| 199 | BURST/ |
| 200 | RCT |
| 201 | ADAPT |
| 202 | LRST |
| 203 | SLEEP |
| 204 | DUMMY BURST |
| 205 | HIBERN8 |
| 206 | RCT |
| 207 | Save |
| 208 | GEAR Y |
| 209 | DIF-Z |
| 210 | TActivate |
| 211 | SaveConfig |
| 212 | Config |
| 213 | MODE Y |
| 214 | PWM-G1 |
| 215 | configure (Y, H8Exit) |
| 216 | MK2,FLR |
| 217 | MK0,FLR |
| 218 | M-TX 1 |
| 219 | HIBERN8 |
| 220 | M-Ctrl-CfgReady.request |
| 221 | (inactive) |
| 222 | configure (Y) |
| 223 | M-Ctrl-CfgReady.request |


## Figure 114 — Dual to Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.8)

- 图号: Figure 114
- 类型: 时序图
- 所属章节: A.1
- 图片: images/fig-114.png
- PDF 页: 332
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RCT |
| 2 | BURST/ |
| 3 | BURST |
| 4 | SLEEP/STALL |
| 5 | PMC BURST |
| 6 | ACTIVATE |
| 7 | LRST |
| 8 | SLEEP |
| 9 | PMC BURST |
| 10 | ADAPT |
| 11 | Save |
| 12 | SaveConfig |
| 13 | M-TX 0 |
| 14 | GEAR X |
| 15 | NoConfig Time |
| 16 | PACP_PWR |
| 17 | TActivate |
| 18 | Config |
| 19 | req(X,1;Y,1) |
| 20 | (activated) |
| 21 | MODE X |
| 22 | GEAR U |
| 23 | PWM-G1 |
| 24 | MK0,MK1 |
| 25 | MK2,FLR |
| 26 | MK0,MK1 |
| 27 | configure (X) |
| 28 | MODE U |
| 29 | M-Ctrl-CfgReady.request |
| 30 | Local |
| 31 | RCT |
| 32 | SLEEP/STALL |
| 33 | BURST |
| 34 | PMC Burst |
| 35 | ACTIVATE |
| 36 | LRST |
| 37 | SLEEP |
| 38 | DUMMY BURST |
| 39 | HIBERN8 |
| 40 | Save |
| 41 | NoConfig Time |
| 42 | PACP_PWR |
| 43 | M-TX 1 |
| 44 | PACP_PWR |
| 45 | DIF-Z |
| 46 | FLR sequence |
| 47 | Config |
| 48 | req(X,1;Y,1) |
| 49 | (activated) |
| 50 | MK0,MK1 |
| 51 | MK2,FLR |
| 52 | MK0,FLR |
| 53 | GEAR U |
| 54 | PWM-G1 |
| 55 | HIBERN8 |
| 56 | configure (X, H8) |
| 57 | MODE U |
| 58 | M-Ctrl-CfgReady.request |
| 59 | RCT |
| 60 | BURST/ |
| 61 | BURST |
| 62 | SLEEP/STALL |
| 63 | PMC BURST |
| 64 | ACTIVATE |
| 65 | LRST |
| 66 | SLEEP |
| 67 | PMC BURST |
| 68 | ADAPT |
| 69 | Save |
| 70 | TActivat |
| 71 | M-RX 0 |
| 72 | NoConfig Time |
| 73 | corrupted PACP_ |
| 74 | PACP_PWR |
| 75 | SaveConfig |
| 76 | GEAR V |
| 77 | Config |
| 78 | e |
| 79 | PWR_cnf |
| 80 | cnf(OK) |
| 81 | (activated) |
| 82 | MODE V |
| 83 | PWM-G1 |
| 84 | GEAR Y |
| 85 | MK0,MK1 |
| 86 | MK2,FLR |
| 87 | MK0,MK1 |
| 88 | MK2,FLR |
| 89 | configure (Y) |
| 90 | MODE Y |
| 91 | Local |
| 92 | M-Ctrl-CfgReady.request |
| 93 | RCT |
| 94 | ACTIV |
| 95 | SLEEP |
| 96 | DUMMY BURST |
| 97 | BURST |
| 98 | SLEEP/STALL |
| 99 | PMC BURST |
| 100 | M-RX SAVE, mismatching configuration |
| 101 | THibern8_ |
| 102 | LRST |
| 103 | ATE |
| 104 | Enter_RX |
| 105 | Save |
| 106 | NoConfig Time |
| 107 | corrupted PACP_ |
| 108 | M-RX 1 |
| 109 | corrupted PACP_ |
| 110 | DIF-Z |
| 111 | GEAR V |
| 112 | FLR sequence |
| 113 | Config |
| 114 | PWR_cnf |
| 115 | (activated) |
| 116 | MODE V |
| 117 | GEAR Y |
| 118 | MK2,FLR |
| 119 | PWM-G1 |
| 120 | MK0,FLR |
| 121 | MK2,FLR |
| 122 | MK0,MK1 |
| 123 | MODE Y |
| 124 | configure (Y, H8) |
| 125 | HIBERN8 |
| 126 | M-Ctrl-CfgReady.request |
| 127 | RCT |
| 128 | BURST/ |
| 129 | BURST |
| 130 | SLEEP/STALL |
| 131 | PMC BURST |
| 132 | ACTIVATE |
| 133 | LRST |
| 134 | SLEEP |
| 135 | PMC BURST |
| 136 | ADAPT |
| 137 | Save |
| 138 | NoConfig Time |
| 139 | M-RX 0 |
| 140 | GEAR X |
| 141 | SaveConfig |
| 142 | PACP_PWR |
| 143 | TActivate |
| 144 | Config |
| 145 | req(X,1;Y,1) |
| 146 | (activated) |
| 147 | MODE X |
| 148 | GEAR U |
| 149 | PWM-G1 |
| 150 | MK0,MK1 |
| 151 | MK2,FLR |
| 152 | MK0,MK1 |
| 153 | configure (X) |
| 154 | MODE U |
| 155 | configure (X) |
| 156 | M-Ctrl-CfgReady.request |
| 157 | Peer |
| 158 | M-Ctrl-CfgReady.request |
| 159 | RCT |
| 160 | BURST |
| 161 | SLEEP/STALL |
| 162 | PMC BURST |
| 163 | M-RX configured to HIBERN8, mismatching configuration |
| 164 | NoConfig Time |
| 165 | M-RX 1 |
| 166 | PACP_PWR |
| 167 | DIF-Z |
| 168 | FLR sequence |
| 169 | req(X,1;Y,1) |
| 170 | (activated) |
| 171 | MK0,MK1 |
| 172 | MK2,FLR |
| 173 | MK0,FLR |
| 174 | MK0,MK1 |
| 175 | PWM-G1 |
| 176 | HIBERN8 |
| 177 | GEAR U |
| 178 | configure (X, H8) |
| 179 | MODE U |
| 180 | M-Ctrl-CfgReady.request |
| 181 | RCT |
| 182 | BURST/ |
| 183 | BURST |
| 184 | SLEEP/STALL |
| 185 | PMC BURST |
| 186 | ACTIVATE |
| 187 | LRST |
| 188 | SLEEP |
| 189 | PMC BURST |
| 190 | ADAPT |
| 191 | NoConfig |
| 192 | Save |
| 193 | TActivat |
| 194 | M-TX 0 |
| 195 | PACP_ |
| 196 | PACP_PWR |
| 197 | SaveConfig |
| 198 | Time |
| 199 | Config |
| 200 | e |
| 201 | PWR_cnf(OK) |
| 202 | cnf(OK) |
| 203 | (activated) |
| 204 | PWM-G1 |
| 205 | GEAR V |
| 206 | GEAR Y |
| 207 | MK0,MK1 |
| 208 | MK2,FLR |
| 209 | MK0,MK1 |
| 210 | MK2,FLR |
| 211 | configure (Y) |
| 212 | configure (Y) |
| 213 | MODE V |
| 214 | MODE Y |
| 215 | M-Ctrl-CfgReady.request |
| 216 | M-Ctrl-CfgReady.request |
| 217 | Peer |
| 218 | RCT |
| 219 | ACTIV |
| 220 | LRST |
| 221 | SLEEP |
| 222 | DUMMY BURST |
| 223 | HIBERN8 |
| 224 | ACTIVATE |
| 225 | PMC BURST |
| 226 | THibern8_ |
| 227 | ATE |
| 228 | THibern8_ |
| 229 | Enter_TX |
| 230 | Save |
| 231 | Enter_TX |
| 232 | TActivate |
| 233 | M-TX 1 |
| 234 | PACP_ |
| 235 | DIF-Z |
| 236 | FLR sequence |
| 237 | Config |
| 238 | PWR_cnf(OK) |
| 239 | (activated) |
| 240 | GEAR V |
| 241 | MK0,FLR |
| 242 | MK2,FLR |
| 243 | MK0,FLR |
| 244 | MK2,FLR |
| 245 | HIBERN8 |
| 246 | MODE V |
| 247 | configure (Y, H8) |
| 248 | HIBERN8 |
| 249 | M-Ctrl-CfgReady.request |


## Figure 115 — Dual to Single Lane PACP_PWR Exchange Error Recovery (UniPro v1.8 <-> v1.61)

- 图号: Figure 115
- 类型: 时序图
- 所属章节: A.1
- 图片: images/fig-115.png
- PDF 页: 333
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RCT |
| 2 | BURST |
| 3 | SLEEP/STALL |
| 4 | PMC BURST |
| 5 | ACTIVATE |
| 6 | LRST |
| 7 | SLEEP |
| 8 | PMC BURST |
| 9 | Save |
| 10 | M-TX 0 |
| 11 | GEAR X |
| 12 | SaveConfig |
| 13 | NoConfig Time |
| 14 | PACP_PWR |
| 15 | TActivate |
| 16 | Config |
| 17 | req(X,1;Y,1) |
| 18 | (activated) |
| 19 | MODE X |
| 20 | GEAR U |
| 21 | PWM-G1 |
| 22 | MK0,MK1 |
| 23 | MK2,FLR |
| 24 | MK0,MK1 |
| 25 | configure (X) |
| 26 | MODE U |
| 27 | M-Ctrl-CfgReady.request |
| 28 | Local |
| 29 | RCT |
| 30 | SLEEP/STALL |
| 31 | BURST |
| 32 | PMC Burst |
| 33 | ACTIVATE |
| 34 | LRST |
| 35 | SLEEP |
| 36 | DUMMY BURST |
| 37 | HIBERN8 |
| 38 | Save |
| 39 | NoConfig Time |
| 40 | PACP_PWR |
| 41 | M-TX 1 |
| 42 | PACP_PWR |
| 43 | DIF-Z |
| 44 | FLR sequence |
| 45 | Config |
| 46 | req(X,1;Y,1) |
| 47 | (activated) |
| 48 | MK0,MK1 |
| 49 | MK2,FLR |
| 50 | MK0,FLR |
| 51 | GEAR U |
| 52 | PWM-G1 |
| 53 | HIBERN8 |
| 54 | configure (X, H8) |
| 55 | MODE U |
| 56 | M-Ctrl-CfgReady.request |
| 57 | RCT |
| 58 | BURST |
| 59 | LRST |
| 60 | SLEEP |
| 61 | PMC BURST |
| 62 | BURST |
| 63 | SLEEP/STALL |
| 64 | PMC BURST |
| 65 | ACTIVATE |
| 66 | Save |
| 67 | TActivat |
| 68 | M-RX 0 |
| 69 | NoConfig Time |
| 70 | corrupted PACP_ |
| 71 | PACP_PWR |
| 72 | SaveConfig |
| 73 | GEAR V |
| 74 | Config |
| 75 | e |
| 76 | PWR_cnf |
| 77 | cnf(OK) |
| 78 | (activated) |
| 79 | MODE V |
| 80 | PWM-G1 |
| 81 | GEAR Y |
| 82 | MK0,MK1 |
| 83 | MK2,FLR |
| 84 | MK0,MK1 |
| 85 | MK2,FLR |
| 86 | configure (Y) |
| 87 | MODE Y |
| 88 | Local |
| 89 | M-Ctrl-CfgReady.request |
| 90 | RCT |
| 91 | ACTIV |
| 92 | SLEEP |
| 93 | DUMMY BURST |
| 94 | BURST |
| 95 | SLEEP/STALL |
| 96 | PMC BURST |
| 97 | M-Rx SAVE, mismatching configuration |
| 98 | THibern8_ |
| 99 | LRST |
| 100 | ATE |
| 101 | Enter_RX |
| 102 | Save |
| 103 | NoConfig Time |
| 104 | corrupted PACP_ |
| 105 | M-RX 1 |
| 106 | corrupted PACP_ |
| 107 | DIF-Z |
| 108 | GEAR V |
| 109 | FLR sequence |
| 110 | Config |
| 111 | PWR_cnf |
| 112 | (activated) |
| 113 | MODE V |
| 114 | MK2,FLR |
| 115 | PWM-G1 |
| 116 | MK0,FLR |
| 117 | MK2,FLR |
| 118 | MK0,MK1 |
| 119 | HIBERN8 |
| 120 | configure (Y, H8) |
| 121 | M-Ctrl-CfgReady.request |
| 122 | RCT |
| 123 | BURST |
| 124 | SLEEP/STALL |
| 125 | PMC BURST |
| 126 | ACTIVATE |
| 127 | LRST |
| 128 | SLEEP |
| 129 | PMC BURST |
| 130 | Save |
| 131 | NoConfig Time |
| 132 | M-RX 0 |
| 133 | GEAR X |
| 134 | SaveConfig |
| 135 | PACP_PWR |
| 136 | TActivate |
| 137 | PACP_PWR |
| 138 | Config |
| 139 | req(X,1;Y,1) |
| 140 | (activated) |
| 141 | MODE X |
| 142 | GEAR U |
| 143 | PWM-G1 |
| 144 | MK0,MK1 |
| 145 | MK2,FLR |
| 146 | MK0,MK1 |
| 147 | configure (X) |
| 148 | MODE U |
| 149 | configure (X) |
| 150 | M-Ctrl-CfgReady.request |
| 151 | Peer |
| 152 | M-Ctrl-CfgReady.request |
| 153 | RCT |
| 154 | BURST |
| 155 | SLEEP/STALL |
| 156 | PMC BURST |
| 157 | M-RX configured to HIBERN8, mismatching configuration |
| 158 | NoConfig Time |
| 159 | M-RX 1 |
| 160 | PACP_PWR |
| 161 | DIF-Z |
| 162 | FLR sequence |
| 163 | req(X,1;Y,1) |
| 164 | (activated) |
| 165 | MK2,FLR |
| 166 | MK0,FLR |
| 167 | MK0,MK1 |
| 168 | PWM-G1 |
| 169 | HIBERN8 |
| 170 | GEAR U |
| 171 | configure (X, H8) |
| 172 | MODE U |
| 173 | M-Ctrl-CfgReady.request |
| 174 | RCT |
| 175 | BURST |
| 176 | SLEEP/STALL |
| 177 | PMC BURST |
| 178 | ACTIVATE |
| 179 | LRST |
| 180 | SLEEP |
| 181 | PMC BURST |
| 182 | NoConfig |
| 183 | Save |
| 184 | TActivat |
| 185 | M-TX 0 |
| 186 | PACP_ |
| 187 | PACP_PWR |
| 188 | SaveConfig |
| 189 | Time |
| 190 | Config |
| 191 | e |
| 192 | PWR_cnf(OK) |
| 193 | cnf(OK) |
| 194 | (activated) |
| 195 | PWM-G1 |
| 196 | GEAR V |
| 197 | GEAR Y |
| 198 | MK0,MK1 |
| 199 | MK2,FLR |
| 200 | MK0,MK1 |
| 201 | MK2,FLR |
| 202 | configure (Y) |
| 203 | configure (Y) |
| 204 | MODE V |
| 205 | MODE Y |
| 206 | M-Ctrl-CfgReady.request |
| 207 | M-Ctrl-CfgReady.request |
| 208 | Peer |
| 209 | RCT |
| 210 | ACTIV |
| 211 | LRST |
| 212 | SLEEP |
| 213 | DUMMY BURST |
| 214 | HIBERN8 |
| 215 | ACTIVATE |
| 216 | PMC BURST |
| 217 | THibern8_ |
| 218 | ATE |
| 219 | THibern8_ |
| 220 | Enter_TX |
| 221 | Save |
| 222 | Enter_TX |
| 223 | TActivate |
| 224 | M-TX 1 |
| 225 | PACP_ |
| 226 | DIF-Z |
| 227 | FLR sequence |
| 228 | Config |
| 229 | PWR_cnf(OK) |
| 230 | (activated) |
| 231 | GEAR V |
| 232 | MK0,FLR |
| 233 | MK2,FLR |
| 234 | MK0,FLR |
| 235 | HIBERN8 |
| 236 | MODE V |
| 237 | configure (Y, H8) |
| 238 | HIBERN8 |
| 239 | M-Ctrl-CfgReady.request |


## Figure 116 — PA_INIT Single Lane (UniPro v1.8 <-> v1.8)

- 图号: Figure 116
- 类型: 状态机
- 所属章节: A.1
- 图片: images/fig-116.png
- PDF 页: 334
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `BURST`, `SLEEP/STALL`, `HIBERN8`, `PWM-G1`, `DUMMY BURST`, `ADAPT`（各 M-TX/M-RX Lane 生命线上的 LINE 状态；`ACTIVATE`/`LRST`/`SLEEP`/`RCT`/`SaveConfig`/`NoConfig Time`/`TActivate`/`Config` 为瞬态或定时标注）

转换关系（已依正文校正，2026-09-24）: 见下表。本图为 Annex A.1 的说明性时序图（Local 与 Peer 两个 M-Port 各 4 条 Lane 走线），无独立状态转换表；以 §5.7.10「(Re-)Initialization」的 12 步过程为准（该节说明 PA_INIT「utilizes the Link Configuration procedure beginning with the first retry (see step 2 in Section 5.7.12.6), using the current power mode and does not exchange the PowerModeUserData」）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Local M-TX 0（activated，GEAR U / MODE U）: BURST | Local M-TX 0: SLEEP/STALL | PA_INIT.req 后 DL 被暂停；若已有 Burst 则插入 deskew pattern（图内 NoConfig Time 段），否则在活动 Lane 上新起 Burst | §5.7.10（step 1） |
| 2 | Local M-TX 0: SLEEP/STALL | Local M-TX 0: PMC BURST（MK0,MK1） | 发送 PACP_PWR req(U,1;V,1)：UserDataValid = 0、LINE-RESET request flag = 0；PACP_REQUEST_TIMER 置 PA_PACPReqTimeout | §5.7.10（step 2、step 3） |
| 3 | Local M-TX 0: PMC BURST | Local M-TX 0: ACTIVATE → LRST → SLEEP（Save Config）→ PWM-G1 | PACP_REQUEST_TIMER 超时仍未收到 PACP_PWR_cnf：发 LINE-RESET，把出向 M-TX/M-RX 复位到 PWM-G1 | §5.7.10（step 4、step 5） |
| 4 | Local M-TX 0: PWM-G1 | Local M-TX 0: PMC BURST（MK0,MK1） | 在 logical Lane 0 上重新起 Burst（其它已连接 Lane 起 dummy Burst），再次发送 PACP_PWR_req 并置位 LINE-RESET request flag；PACP_REQUEST_TIMER 置 PA_PACPReqTimeout + TLINE-RESET | §5.7.10（step 6、step 7、step 8） |
| 5 | Local M-TX 0: PMC BURST | Local M-TX 0: BURST/ADAPT（GEAR U / MODE U） | 收到有效 PACP_PWR_cnf：configure (U) + M-Ctrl-CfgReady.request，结束 Burst 以激活新 PHY 配置 | §5.7.10（step 9、step 10、step 11） |
| 6 | Local M-TX 1（inactive）: HIBERN8（DIF-Z） | Local M-TX 1: DUMMY BURST（FLR sequence，MK0,FLR） | 已连接但未激活的 Lane 经 ACTIVATE/LRST/SLEEP 到 PWM-G1 后进入 dummy Burst（dummy Burst 不承载数据，仅用于把非活动 Lane 的属性激活同步到 Burst 结束的 RCT 事件） | §5.7.10（step 6）、§5.7.3、§5.7.12.3.1 |
| 7 | Local M-TX 1: DUMMY BURST | Local M-TX 1: HIBERN8（DIF-Z） | configure (U, H8) + M-Ctrl-CfgReady.request；配置完成后 inactive Lane 回到 HIBERN8 | §5.7.10（step 10）、§5.7.12.3.2 |
| 8 | Local M-RX 0（activated，GEAR V / MODE V）: BURST | Local M-RX 0: SLEEP/STALL（NoConfig Time） | PA_INIT 期间入向暂停 | §5.7.10（step 1） |
| 9 | Local M-RX 0: SLEEP/STALL | Local M-RX 0: PMC BURST（图内标注 corrupted PACP_PWR_cnf） | 首次 PACP_PWR_cnf 未被正确接收（§A.1 引言：所演示各例假定的底层 Link 错误即「failed reception of a PACP_PWR_cnf frame from the peer」） | §5.7.10（step 4）、§A.1 引言 |
| 10 | Local M-RX 0: PMC BURST | Local M-RX 0: ACTIVATE → LRST → SLEEP（Save Config）→ PWM-G1 | LINE-RESET 后入向也复位到 PWM-G1 | §5.7.10（step 5） |
| 11 | Local M-RX 0: PWM-G1 | Local M-RX 0: PMC BURST（PACP_PWR cnf(OK)，MK0,MK1） | 第二次握手成功：收到 PACP_PWR cnf(OK) | §5.7.10（step 9） |
| 12 | Local M-RX 0: PMC BURST | Local M-RX 0: BURST/ADAPT（GEAR V / MODE V） | configure (V) + M-Ctrl-CfgReady.request，结束 Burst 激活新配置 | §5.7.10（step 10、step 11） |
| 13 | Local M-RX 1（inactive）: HIBERN8（DIF-Z） | Local M-RX 1: DUMMY BURST（FLR sequence，MK0,FLR） | 同上，inactive Lane 进入 dummy Burst | §5.7.10（step 6） |
| 14 | Local M-RX 1: DUMMY BURST | Local M-RX 1: HIBERN8（DIF-Z） | THibern8_Enter_RX + configure (V, H8) + M-Ctrl-CfgReady.request 后回到 HIBERN8 | §5.7.10（step 10）、§5.7.12.3.2 |
| 15 | Peer 侧（M-RX 0 / M-RX 1 / M-TX 0 / M-TX 1） | 与 Local 侧镜像 | 对端按收到的 PACP_PWR_req 与 LINE-RESET request flag 做镜像动作（Peer M-RX 0 收 GEAR U/MODE U、Peer M-TX 0 发 GEAR V/MODE V） | §5.7.10（step 5、step 7、step 10） |
| 16 | PA 层 | DL 层 | 过程结束以 PA_INIT.cnf_L 回复 DL；若 step 9 超时则 Link 视为不可用、重初始化中止，但仍回 PA_INIT.cnf_L，PA 层准备接受 DL 的下一次重试 | §5.7.10（step 12） |

备注:
- 本图为时序/波形图（Local 与 Peer 两个 M-Port，每个 4 条 Lane 走线），不是状态框图；`PWM-G1` 是 LINE-RESET 后的速率标注、`PMC BURST`/`DUMMY BURST` 是 Burst 用途标注、`BURST/ADAPT` 是结束时同时发生 ADAPT 的标注，均非独立状态名。箭头/时序方向已视读确认。
- `ACTIVATE`、`LRST`、`SLEEP`、`RCT`、`SaveConfig`、`NoConfig Time`、`TActivate`、`Config` 是 M-PHY 的瞬态/定时事件标注（依 [MIPI02]）；其中 RCT 是 Burst 结束事件，§5.7.3 表述为「synchronize the activation of configured M-PHY Lane attributes across both, inactive and activated Lanes, to the end of the Burst ([MIPI02] RCT event)」。
- §A.1 引言明确「for Figure 116, the Gear and Mode parameters and the number of Lanes set by PACP_PWR_req are identical to the initial Link state before PA_INIT」，即图内 req(U,1;V,1) 的 Gear/Mode/Lane 数与 PA_INIT 前的初始 Link 配置相同（U、V 为初始 Gear/Mode）。
- PA_INIT 不在 PACP_PWR_req/cnf 中交换 PowerModeUserData（UserDataValid = 0），且第二次发送时 LINE-RESET request flag 置位，请对端在入向也做 LINE-RESET（§5.7.10 step 2、step 7）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RCT |
| 2 | BURST/ |
| 3 | BURST |
| 4 | SLEEP/STALL |
| 5 | PMC BURST |
| 6 | ACTIVATE |
| 7 | LRST |
| 8 | SLEEP |
| 9 | PMC BURST |
| 10 | ADAPT |
| 11 | Save |
| 12 | M-TX 0 |
| 13 | GEAR U |
| 14 | NoConfig Time |
| 15 | PACP_PWR |
| 16 | TActivate |
| 17 | SaveConfig |
| 18 | Config |
| 19 | req(U,1;V,1) |
| 20 | (activated) |
| 21 | MODE U |
| 22 | GEAR U |
| 23 | PWM-G1 |
| 24 | MK0,MK1 |
| 25 | MK2,FLR |
| 26 | MK0,MK1 |
| 27 | configure (U) |
| 28 | MODE U |
| 29 | M-Ctrl-CfgReady.request |
| 30 | Local |
| 31 | RCT |
| 32 | ACTIVATE |
| 33 | LRST |
| 34 | SLEEP |
| 35 | HIBERN8 |
| 36 | DUMMY BURST |
| 37 | HIBERN8 |
| 38 | Save |
| 39 | M-TX 1 |
| 40 | DIF-Z |
| 41 | FLR sequence |
| 42 | DIF-Z |
| 43 | Config |
| 44 | (inactive) |
| 45 | MK0,FLR |
| 46 | PWM-G1 |
| 47 | HIBERN8 |
| 48 | HIBERN8 |
| 49 | configure (U, H8) |
| 50 | M-Ctrl-CfgReady.request |
| 51 | RCT |
| 52 | BURST/ |
| 53 | BURST |
| 54 | SLEEP/STALL |
| 55 | PMC BURST |
| 56 | ACTIVATE |
| 57 | LRST |
| 58 | SLEEP |
| 59 | PMC BURST |
| 60 | ADAPT |
| 61 | Save |
| 62 | TActivat |
| 63 | M-RX 0 |
| 64 | NoConfig Time |
| 65 | corrupted PACP_ |
| 66 | PACP_PWR |
| 67 | SaveConfig |
| 68 | GEAR V |
| 69 | Config |
| 70 | e |
| 71 | PWR_cnf |
| 72 | cnf(OK) |
| 73 | (activated) |
| 74 | MODE V |
| 75 | PWM-G1 |
| 76 | GEAR V |
| 77 | MK0,MK1 |
| 78 | MK2,FLR |
| 79 | MK0,MK1 |
| 80 | MK2,FLR |
| 81 | configure (V) |
| 82 | MODE V |
| 83 | Local |
| 84 | M-Ctrl-CfgReady.request |
| 85 | RCT |
| 86 | ACTIV |
| 87 | SLEEP |
| 88 | DUMMY BURST |
| 89 | HIBERN8 |
| 90 | THibern8_ |
| 91 | LRST |
| 92 | ATE |
| 93 | Enter_RX |
| 94 | Save |
| 95 | M-RX 1 |
| 96 | DIF-Z |
| 97 | FLR sequence |
| 98 | Config |
| 99 | (inactive) |
| 100 | PWM-G1 |
| 101 | MK2,FLR |
| 102 | MK0,FLR |
| 103 | HIBERN8 |
| 104 | configure (V, H8) |
| 105 | M-Ctrl-CfgReady.request |
| 106 | RCT |
| 107 | BURST/ |
| 108 | BURST |
| 109 | SLEEP/STALL |
| 110 | PMC BURST |
| 111 | ACTIVATE |
| 112 | LRST |
| 113 | SLEEP |
| 114 | PMC BURST |
| 115 | ADAPT |
| 116 | Save |
| 117 | NoConfig Time |
| 118 | M-RX 0 |
| 119 | GEAR U |
| 120 | SaveConfig |
| 121 | PACP_PWR |
| 122 | TActivate |
| 123 | PACP_PWR |
| 124 | Config |
| 125 | req(U,1;V,1) |
| 126 | (activated) |
| 127 | MODE U |
| 128 | GEAR U |
| 129 | PWM-G1 |
| 130 | MK0,MK1 |
| 131 | MK2,FLR |
| 132 | MK0,MK1 |
| 133 | configure (U) |
| 134 | MODE U |
| 135 | configure (U) |
| 136 | M-Ctrl-CfgReady.request |
| 137 | Peer |
| 138 | M-Ctrl-CfgReady.request |
| 139 | RCT |
| 140 | ACTIVATE |
| 141 | LRST |
| 142 | SLEEP |
| 143 | HIBERN8 |
| 144 | DUMMY BURST |
| 145 | HIBERN8 |
| 146 | Save |
| 147 | M-RX 1 |
| 148 | DIF-Z |
| 149 | FLR sequence |
| 150 | DIF-Z |
| 151 | Config |
| 152 | (inactive) |
| 153 | MK0,FLR |
| 154 | PWM-G1 |
| 155 | HIBERN8 |
| 156 | configure (U, H8) |
| 157 | M-Ctrl-CfgReady.request |
| 158 | RCT |
| 159 | BURST/ |
| 160 | ACTIV |
| 161 | BURST |
| 162 | SLEEP/STALL |
| 163 | PMC BURST |
| 164 | SLEEP/STALL or potential DL traffic |
| 165 | LRST |
| 166 | SLEEP |
| 167 | PMC BURST |
| 168 | ADAPT |
| 169 | ATE |
| 170 | NoConfig |
| 171 | Save |
| 172 | TActivat |
| 173 | M-TX 0 |
| 174 | PACP_ |
| 175 | PACP_PWR |
| 176 | SaveConfig |
| 177 | Time |
| 178 | Config |
| 179 | e |
| 180 | PWR_cnf(OK) |
| 181 | cnf(OK) |
| 182 | (activated) |
| 183 | PWM-G1 |
| 184 | GEAR V |
| 185 | MK0,MK1 |
| 186 | MK2,FLR |
| 187 | MK0,MK1 |
| 188 | MK2,FLR |
| 189 | configure (V) |
| 190 | MODE V |
| 191 | M-Ctrl-CfgReady.request |
| 192 | Peer |
| 193 | RCT |
| 194 | ACTIV |
| 195 | HIBERN8 |
| 196 | LRST |
| 197 | SLEEP |
| 198 | DUMMY BURST |
| 199 | THibern8_ |
| 200 | ATE |
| 201 | Enter_TX |
| 202 | Save |
| 203 | M-TX 1 |
| 204 | DIF-Z |
| 205 | FLR sequence |
| 206 | Config |
| 207 | (inactive) |
| 208 | MK0,FLR |
| 209 | MK2,FLR |
| 210 | HIBERN8 |
| 211 | configure (V, H8) |
| 212 | M-Ctrl-CfgReady.request |


## Figure 117 — Single Lane HIBERNATE Error Recovery (UniPro v1.8 <-> v1.61)

- 图号: Figure 117
- 类型: 结构图
- 所属章节: A.2
- 图片: images/fig-117.png
- PDF 页: 335
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Hibernate |
| 2 | RCT |
| 3 | BURST |
| 4 | SLEEP/STALL |
| 5 | PMC BURST |
| 6 | ACTIVATE |
| 7 | LRST |
| 8 | SLEEP |
| 9 | PMC BURST |
| 10 | Save |
| 11 | M-TX 0 |
| 12 | PACP_PWR |
| 13 | TActivate |
| 14 | DIF-Z |
| 15 | Config |
| 16 | req(H8,1;H8,1) |
| 17 | req(H8,1,H8,1) |
| 18 | (activated) |
| 19 | PWM-G1 |
| 20 | GEAR U |
| 21 | PWM-G1 |
| 22 | MK0,MK1 |
| 23 | MK2,FLR |
| 24 | MK0,MK1 |
| 25 | HIBERN8 |
| 26 | configure (H8) |
| 27 | MODE U |
| 28 | M-Ctrl-CfgReady.request |
| 29 | Local |
| 30 | RCT |
| 31 | RCT |
| 32 | HIBERN8 |
| 33 | ACTIVATE |
| 34 | DUMMY BURST |
| 35 | ACTIVATE |
| 36 | LRST |
| 37 | SLEEP |
| 38 | DUMMY BURST |
| 39 | Save |
| 40 | TActivate |
| 41 | M-TX 1 |
| 42 | DIF-Z |
| 43 | FLR sequence |
| 44 | Config |
| 45 | (inactive) |
| 46 | GEAR U |
| 47 | PWM-G1 |
| 48 | MK0,FLR |
| 49 | MK2,FLR |
| 50 | MK0,FLR |
| 51 | PWM-G1 |
| 52 | MODE U |
| 53 | HIBERN8 |
| 54 | configure (H8) |
| 55 | HIBERN8 |
| 56 | M-Ctrl-CfgReady.request |
| 57 | RCT |
| 58 | BURST |
| 59 | SLEEP/STALL |
| 60 | PMC BURST |
| 61 | M-RX Save state, mismatching configuration |
| 62 | LRST |
| 63 | SLEEP |
| 64 | PMC BURST |
| 65 | TActiva |
| 66 | NoConfig |
| 67 | Save |
| 68 | M-RX 0 |
| 69 | te |
| 70 | corrupted PACP_ |
| 71 | DIF-Z |
| 72 | PACP_PWR |
| 73 | Time |
| 74 | Config |
| 75 | PWR_cnf |
| 76 | cnf(OK) |
| 77 | (activated) |
| 78 | PWM-G1 |
| 79 | GEAR V |
| 80 | PWM-G1 |
| 81 | MK0,MK1 |
| 82 | MK2,FLR |
| 83 | MK0,MK1 |
| 84 | configure (H8) |
| 85 | MODE V |
| 86 | HIBERN8 |
| 87 | Local |
| 88 | M-Ctrl-CfgReady.request |
| 89 | RCT |
| 90 | DUMMY BURST |
| 91 | LRST |
| 92 | HIBERN8 |
| 93 | ACTIVATE |
| 94 | DUMMY BURST |
| 95 | M-RX Save state, mismatching configuration |
| 96 | THibern8_ |
| 97 | Enter_RX |
| 98 | Save |
| 99 | TActivate |
| 100 | M-RX 1 |
| 101 | DIF-Z |
| 102 | FLR sequence |
| 103 | Config |
| 104 | (inactive) |
| 105 | GEAR V |
| 106 | MK0,FLR |
| 107 | MK2,FLR |
| 108 | PWM-G1 |
| 109 | MK2,FLR |
| 110 | MK0,FLR |
| 111 | PWM-G1 |
| 112 | MODE V |
| 113 | configure (H8) |
| 114 | HIBERN8 |
| 115 | M-Ctrl-CfgReady.request |
| 116 | RCT |
| 117 | BURST |
| 118 | SLEEP/STALL |
| 119 | PMC BURST |
| 120 | M-RX configured to HIBERN8, mismatching configuration |
| 121 | M-RX 0 |
| 122 | PACP_PWR |
| 123 | DIF-Z |
| 124 | req(H8,1;H8,1) |
| 125 | (activated) |
| 126 | GEAR U |
| 127 | MK0,MK1 |
| 128 | MK2,FLR |
| 129 | MK0,MK1 |
| 130 | HIBERN8 |
| 131 | configure (H8) |
| 132 | MODE U |
| 133 | M-Ctrl-CfgReady.request |
| 134 | Peer |
| 135 | RCT |
| 136 | HIBERN8 |
| 137 | ACTIVATE |
| 138 | DUMMY BURST |
| 139 | M-RX configured to HIBERN8, mismatching configuration |
| 140 | TActivate |
| 141 | M-RX 1 |
| 142 | DIF-Z |
| 143 | FLR sequence |
| 144 | (inactive) |
| 145 | GEAR U |
| 146 | MK0,FLR |
| 147 | MK2,FLR |
| 148 | MK0,FLR |
| 149 | HIBERN8 |
| 150 | MODE U |
| 151 | configure (H8) |
| 152 | HIBERN8 |
| 153 | M-Ctrl-CfgReady.request |
| 154 | RCT |
| 155 | ACTIV |
| 156 | BURST |
| 157 | SLEEP/STALL |
| 158 | PMC BURST |
| 159 | LRST |
| 160 | SLEEP |
| 161 | PMC BURST |
| 162 | HIBERN8 |
| 163 | THibern8_ |
| 164 | ATE |
| 165 | Enter_TX |
| 166 | NoConfig |
| 167 | Save |
| 168 | TActiv |
| 169 | M-TX 0 |
| 170 | PACP_ |
| 171 | PACP_PWR |
| 172 | DIF-Z |
| 173 | Time |
| 174 | Config |
| 175 | ate |
| 176 | PWR_cnf(OK) |
| 177 | cnf(OK) |
| 178 | (activated) |
| 179 | PWM-G1 |
| 180 | GEAR V |
| 181 | MK0,MK1 |
| 182 | MK2,FLR |
| 183 | MK0,MK1 |
| 184 | MK2,FLR |
| 185 | configure (H8) |
| 186 | configure (H8) |
| 187 | HIBERN8 |
| 188 | MODE V |
| 189 | M-Ctrl-CfgReady.request |
| 190 | M-Ctrl-CfgReady.request |
| 191 | Peer |
| 192 | RCT |
| 193 | ACTIV |
| 194 | DUMMY BURST |
| 195 | HIBERN8 |
| 196 | ACTIVATE |
| 197 | DUMMY BURST |
| 198 | HIBERN8 |
| 199 | LRST |
| 200 | THibern8_ |
| 201 | ATE |
| 202 | Enter_TX |
| 203 | Save |
| 204 | TActiv |
| 205 | TActivate |
| 206 | M-TX 1 |
| 207 | DIF-Z |
| 208 | FLR sequence |
| 209 | Config |
| 210 | ate |
| 211 | (inactive) |
| 212 | GEAR V |
| 213 | MK0,FLR |
| 214 | MK2,FLR |
| 215 | MK0,FLR |
| 216 | PWM-G1 |
| 217 | MODE V |
| 218 | configure (H8) |
| 219 | HIBERN8 |
| 220 | M-Ctrl-CfgReady.request |


## Figure 118 — Single Lane HIBERNATE Error Recovery (UniPro v1.8 <-> v1.8)

- 图号: Figure 118
- 类型: 结构图
- 所属章节: A.2
- 图片: images/fig-118.png
- PDF 页: 336
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RCT |
| 2 | BURST |
| 3 | SLEEP/STALL |
| 4 | PMC BURST |
| 5 | ACTIVATE |
| 6 | LRST |
| 7 | SLEEP |
| 8 | PMC BURST |
| 9 | Save |
| 10 | M-TX 0 |
| 11 | PACP_PWR |
| 12 | TActivate |
| 13 | DIF-Z |
| 14 | Config |
| 15 | req(H8,1;H8,1) |
| 16 | (activated) |
| 17 | PWM-G1 |
| 18 | GEAR U |
| 19 | PWM-G1 |
| 20 | MK0,MK1 |
| 21 | MK2,FLR |
| 22 | MK0,MK1 |
| 23 | HIBERN8 |
| 24 | configure (H8) |
| 25 | MODE U |
| 26 | M-Ctrl-CfgReady.request |
| 27 | Local |
| 28 | RCT |
| 29 | HIBERN8 |
| 30 | ACTIVATE |
| 31 | LRST |
| 32 | SLEEP |
| 33 | DUMMY BURST |
| 34 | Save |
| 35 | M-TX 1 |
| 36 | DIF-Z |
| 37 | TActivate |
| 38 | FLR sequence |
| 39 | Config |
| 40 | (inactive) |
| 41 | GEAR U |
| 42 | PWM-G1 |
| 43 | MK2,FLR |
| 44 | MK0,FLR |
| 45 | configure (H8Exit) |
| 46 | PWM-G1 |
| 47 | MODE U |
| 48 | HIBERN8 |
| 49 | M-Ctrl-CfgReady.request |
| 50 | configure (H8) |
| 51 | HIBERN8 |
| 52 | M-Ctrl-CfgReady.request |
| 53 | RCT |
| 54 | THibern8_ |
| 55 | BURST |
| 56 | SLEEP/STALL |
| 57 | PMC BURST |
| 58 | Unknown |
| 59 | LRST |
| 60 | SLEEP |
| 61 | PMC BURST |
| 62 | Enter_RX |
| 63 | TActiva |
| 64 | NoConfig |
| 65 | Save |
| 66 | M-RX 0 |
| 67 | corrupted PACP_ |
| 68 | te |
| 69 | corrupted PACP_ |
| 70 | DIF-Z |
| 71 | PACP_PWR |
| 72 | Time |
| 73 | Config |
| 74 | PWR_cnf |
| 75 | cnf(OK) |
| 76 | (activated) |
| 77 | PWM-G1 |
| 78 | GEAR V |
| 79 | MK0,MK1 |
| 80 | MK2,FLR |
| 81 | MK0,MK1 |
| 82 | MK2,FLR |
| 83 | MK0,MK1 |
| 84 | HIBERN8 |
| 85 | configure (H8) |
| 86 | MODE V |
| 87 | Local |
| 88 | M-Ctrl-CfgReady.request |
| 89 | RCT |
| 90 | DUMMY BURST |
| 91 | THibern8_ |
| 92 | LRST |
| 93 | HIBERN8 |
| 94 | TActi |
| 95 | Enter_RX |
| 96 | vate |
| 97 | Save |
| 98 | M-RX 1 |
| 99 | DIF-Z |
| 100 | FLR sequence |
| 101 | Config |
| 102 | (inactive) |
| 103 | GEAR V |
| 104 | PWM-G1 |
| 105 | MK2,FLR |
| 106 | MK0,FLR |
| 107 | PWM-G1 |
| 108 | MODE V |
| 109 | configure (H8) |
| 110 | HIBERN8 |
| 111 | M-Ctrl-CfgReady.request |
| 112 | RCT |
| 113 | BURST |
| 114 | SLEEP/STALL |
| 115 | PMC BURST |
| 116 | configured to HIBERN8, configuration mismatch |
| 117 | M-RX 0 |
| 118 | PACP_PWR |
| 119 | DIF-Z |
| 120 | req(H8,1;H8,1) |
| 121 | (activated) |
| 122 | GEAR U |
| 123 | MK0,MK1 |
| 124 | MK2,FLR |
| 125 | HIBERN8 |
| 126 | configure (H8) |
| 127 | MODE U |
| 128 | MK0,MK1 |
| 129 | M-Ctrl-CfgReady.request |
| 130 | Peer |
| 131 | RCT |
| 132 | HIBERN8 |
| 133 | Save state |
| 134 | M-RX 1 |
| 135 | DIF-Z |
| 136 | FLR sequence |
| 137 | (inactive) |
| 138 | GEAR U |
| 139 | HIBERN8 |
| 140 | MODE U |
| 141 | configure (H8) |
| 142 | HIBERN8 |
| 143 | M-Ctrl-CfgReady.request |
| 144 | RCT |
| 145 | ACTIV |
| 146 | BURST |
| 147 | SLEEP/STALL |
| 148 | PMC BURST |
| 149 | LRST |
| 150 | SLEEP |
| 151 | PMC BURST |
| 152 | HIBERN8 |
| 153 | THibern8_ |
| 154 | ATE |
| 155 | Enter_TX |
| 156 | NoConfig |
| 157 | Save |
| 158 | TActiv |
| 159 | M-TX 0 |
| 160 | PACP_ |
| 161 | PACP_PWR |
| 162 | DIF-Z |
| 163 | Time |
| 164 | Config |
| 165 | ate |
| 166 | PWR_cnf(OK) |
| 167 | cnf(OK) |
| 168 | (activated) |
| 169 | PWM-G1 |
| 170 | GEAR V |
| 171 | MK0,MK1 |
| 172 | MK2,FLR |
| 173 | MK0,MK1 |
| 174 | configure (H8) |
| 175 | configure (H8Exit) |
| 176 | configure (H8) |
| 177 | HIBERN8 |
| 178 | MODE V |
| 179 | M-Ctrl-CfgReady.request |
| 180 | M-Ctrl-CfgReady.request |
| 181 | Peer |
| 182 | RCT |
| 183 | ACTIV |
| 184 | DUMMY BURST |
| 185 | THibern8_ |
| 186 | LRST |
| 187 | HIBERN8 |
| 188 | ATE |
| 189 | Enter_TX |
| 190 | Save |
| 191 | TActiv |
| 192 | M-TX 1 |
| 193 | DIF-Z |
| 194 | FLR sequence |
| 195 | Config |
| 196 | ate |
| 197 | (inactive) |
| 198 | GEAR V |
| 199 | configure (H8Exit) |
| 200 | MK2,FLR |
| 201 | MK0,FLR |
| 202 | PWM-G1 |
| 203 | MODE V |
| 204 | configure (H8) |
| 205 | M-Ctrl-CfgReady.request |
| 206 | HIBERN8 |
| 207 | HIBERN8 |
| 208 | M-Ctrl-CfgReady.request |


## Figure 119 — TC0 Replay Timer Operation for Simple ACK (No Grouping ACK)

- 图号: Figure 119
- 类型: 状态机
- 所属章节: B.1.1
- 图片: images/fig-119.png
- PDF 页: 337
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
| 16 | No unacknowledged Frames |
| 17 | TC0 |
| 18 | AFC |
| 19 | in the TC0 TX buffer so the |
| 20 | #0 |
| 21 | TC0_REPLAY_TIMER is |
| 22 | TC0 |
| 23 | CRC |
| 24 | #0 |
| 25 | stopped. |
| 26 | CRC |
| 27 | TC0_REPLAY_TIMER |
| 28 | Timer Reset |
| 29 | Legend |
| 30 | Timer Stopped |
| 31 | Timer Running |
| 32 | Timer Expired |
| 33 | and Running |


## Figure 120 — TC0 Replay Timer Operation for Grouped ACK

- 图号: Figure 120
- 类型: 状态机
- 所属章节: B.1.1
- 图片: images/fig-120.png
- PDF 页: 338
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
| 5 | TC0_REPLAY_TIMER |
| 6 | SOF |
| 7 | TC0 |
| 8 | SOF |
| 9 | #0 |
| 10 | TC0 |
| 11 | EOF |
| 12 | #0 |
| 13 | CRC |
| 14 | SOF |
| 15 | EOF |
| 16 | CRC |
| 17 | TC0 |
| 18 | SOF |
| 19 | #1 |
| 20 | TC0 |
| 21 | EOF |
| 22 | #1 |
| 23 | CRC |
| 24 | SOF |
| 25 | EOF |
| 26 | CRC |
| 27 | TC0 |
| 28 | SOF |
| 29 | #2 |
| 30 | TC0 |
| 31 | EOF |
| 32 | #2 |
| 33 | CRC |
| 34 | AFC |
| 35 | EOF |
| 36 | TC0 |
| 37 | CRC |
| 38 | AFC |
| 39 | #1 |
| 40 | TC0 |
| 41 | CRC |
| 42 | #1 |
| 43 | CRC |
| 44 | AFC |
| 45 | TC0_REPLAY_TIMER is reset |
| 46 | with each received AFC0 as |
| 47 | TC0 |
| 48 | AFC |
| 49 | long as there are |
| 50 | #2 |
| 51 | unacknowledged Frames in |
| 52 | TC0 |
| 53 | the TC0 TX buffer |
| 54 | CRC |
| 55 | #2 |
| 56 | CRC |
| 57 | No unacknowledged Frames |
| 58 | in the TC0 TX buffer so the |
| 59 | TC0_REPLAY_TIMER is |
| 60 | stopped. |
| 61 | Timer Reset |
| 62 | Legend |
| 63 | Timer Stopped |
| 64 | Timer Running |
| 65 | Timer Expired |
| 66 | and Running |


## Figure 121 — TCx Replay Timer Behavior During Preemption

- 图号: Figure 121
- 类型: 状态机
- 所属章节: B.1.1
- 图片: images/fig-121.png
- PDF 页: 339
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | as there are no unacknowledged Frames for TC0. |
| 2 | Replay Timers |
| 3 | Local TX |
| 4 | Remote RX |
| 5 | Remote TX |
| 6 | Local RX |
| 7 | TC0 |
| 8 | TC1 |
| 9 | SOF |
| 10 | TC0 |
| 11 | SOF |
| 12 | #0 |
| 13 | TC0 |
| 14 | EOF |
| 15 | #0 |
| 16 | CRC |
| 17 | SOF |
| 18 | EOF |
| 19 | CRC |
| 20 | TC0 |
| 21 | SOF |
| 22 | #1 |
| 23 | TC0 |
| 24 | SOF |
| 25 | #1 |
| 26 | TC1 |
| 27 | SOF |
| 28 | #0 |
| 29 | TC1 |
| 30 | EOF |
| 31 | #0 |
| 32 | CRC |
| 33 | COF |
| 34 | EOF |
| 35 | CRC |
| 36 | TC0 |
| 37 | COF |
| 38 | AFC |
| 39 | #1 |
| 40 | TC0 |
| 41 | TC1 |
| 42 | EOF |
| 43 | AFC |
| 44 | #1 |
| 45 | CRC |
| 46 | #0 |
| 47 | TC1 |
| 48 | EOF |
| 49 | CRC |
| 50 | #0 |
| 51 | No unacknowledged Frames |
| 52 | in the TC1 TX buffer so the |
| 53 | CRC |
| 54 | TC1_REPLAY_TIMER is |
| 55 | AFC |
| 56 | TC0 |
| 57 | AFC |
| 58 | #1 |
| 59 | TC0 |
| 60 | CRC |
| 61 | #1 |
| 62 | No unacknowledged Frames |
| 63 | in the TC0 TX buffer so the |
| 64 | CRC |
| 65 | TC0_REPLAY_TIMER is |
| 66 | Timer Reset |
| 67 | Legend |
| 68 | Timer Stopped |
| 69 | Timer Running |
| 70 | Timer Expired |
| 71 | and Running |


## Figure 122 — Retransmission Triggered by NAC Frame

- 图号: Figure 122
- 类型: 状态机
- 所属章节: B.1.2
- 图片: images/fig-122.png
- PDF 页: 341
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
| 5 | TC0_REPLAY_TIMER |
| 6 | SOF |
| 7 | TC0 |
| 8 | SOF |
| 9 | #0 |
| 10 | TC0 |
| 11 | EOF |
| 12 | #0 |
| 13 | CRC |
| 14 | SOF |
| 15 | EOF |
| 16 | CRC |
| 17 | TC0 |
| 18 | SOF |
| 19 | #1 |
| 20 | Bit error, Frame #1 is |
| 21 | TC0 |
| 22 | discarded |
| 23 | EOF |
| 24 | #1 |
| 25 | CRC |
| 26 | EOF |
| 27 | CRC |
| 28 | AFC |
| 29 | AFC |
| 30 | TC0 |
| 31 | #0 |
| 32 | TC0 |
| 33 | CRC |
| 34 | #0 |
| 35 | CRC |
| 36 | NAC |
| 37 | NAC |
| 38 | CRC |
| 39 | CRC |
| 40 | AFC |
| 41 | AFC transmission for |
| 42 | TC0_REPLAY_TIMER is |
| 43 | TC1 |
| 44 | AFC |
| 45 | prior TC1 transmission |
| 46 | stopped on the receipt of |
| 47 | #31 |
| 48 | the NAC Frame. |
| 49 | TC1 |
| 50 | CRC |
| 51 | #31 |
| 52 | AFC |
| 53 | AFC transmission for |
| 54 | CRC |
| 55 | TC0 |
| 56 | AFC |
| 57 | prior TC0 transmission |
| 58 | #31 |
| 59 | TC0 |
| 60 | CRC |
| 61 | #31 |
| 62 | SOF |
| 63 | CRC |
| 64 | TC0 |
| 65 | SOF |
| 66 | #1 |
| 67 | TC0 |
| 68 | EOF |
| 69 | #1 |
| 70 | CRC |
| 71 | EOF |
| 72 | CRC |
| 73 | AFC |
| 74 | TC0 |
| 75 | AFC |
| 76 | No unacknowledged Frames |
| 77 | #1 |
| 78 | in the TC0 TX buffer so the |
| 79 | TC0 |
| 80 | TC0_REPLAY_TIMER is |
| 81 | CRC |
| 82 | #1 |
| 83 | stopped. |
| 84 | CRC |
| 85 | Timer Reset |
| 86 | Legend |
| 87 | Timer Stopped |
| 88 | Timer Running |
| 89 | Timer Expired |
| 90 | and Running |


## Figure 123 — Retransmission Triggered by NAC Frame while Stopping Current Frame

- 图号: Figure 123
- 类型: 波形图
- 所属章节: B.1.2
- 图片: images/fig-123.png
- PDF 页: 343
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Local TX |
| 2 | Remote RX |
| 3 | Remote TX |
| 4 | Local RX |
| 5 | TC0_REPLAY_TIMER |
| 6 | SOF |
| 7 | TC0 |
| 8 | SOF |
| 9 | #0 |
| 10 | TC0 |
| 11 | EOF |
| 12 | #0 |
| 13 | CRC |
| 14 | SOF |
| 15 | EOF |
| 16 | CRC |
| 17 | TC0 |
| 18 | SOF |
| 19 | #1 |
| 20 | Bit error, Frame #1 |
| 21 | TC0 |
| 22 | is discarded |
| 23 | EOF |
| 24 | #1 |
| 25 | CRC |
| 26 | EOF |
| 27 | CRC |
| 28 | AFC |
| 29 | SOF |
| 30 | AFC |
| 31 | TC0 |
| 32 | The Remote RX is |
| 33 | TC0 |
| 34 | SOF |
| 35 | #0 |
| 36 | expecting Frame #1 |
| 37 | TC0 |
| 38 | #2 |
| 39 | to be retransmitted |
| 40 | TC0 |
| 41 | CRC |
| 42 | #0 |
| 43 | so Frame #2 is |
| 44 | EOF |
| 45 | #2 |
| 46 | discarded. |
| 47 | CRC |
| 48 | The current Frame |
| 49 | EOF |
| 50 | NAC |
| 51 | transmission is |
| 52 | CRC |
| 53 | stopped. |
| 54 | NAC |
| 55 | AFC for TC1 and TC0 |
| 56 | is transmitted. |
| 57 | Any unacknowledged |
| 58 | SOF |
| 59 | CRC |
| 60 | Frames are |
| 61 | SOF |
| 62 | CRC |
| 63 | retransmitted. |
| 64 | AFC |
| 65 | TC1 |
| 66 | AFC |
| 67 | TC0_REPLAY_TIMER is |
| 68 | #31 |
| 69 | stopped on the receipt of |
| 70 | TC1 |
| 71 | the NAC Frame. |
| 72 | CRC |
| 73 | #31 |
| 74 | AFC |
| 75 | CRC |
| 76 | TC0 |
| 77 | AFC |
| 78 | #31 |
| 79 | TC0 |
| 80 | CRC |
| 81 | #31 |
| 82 | SOF |
| 83 | CRC |
| 84 | TC0 |
| 85 | SOF |
| 86 | #1 |
| 87 | TC0 |
| 88 | EOF |
| 89 | #1 |
| 90 | CRC |
| 91 | SOF |
| 92 | EOF |
| 93 | CRC |
| 94 | TC0 |
| 95 | SOF |
| 96 | #2 |
| 97 | TC0 |
| 98 | EOF |
| 99 | #2 |
| 100 | CRC |
| 101 | SOF |
| 102 | EOF |
| 103 | CRC |
| 104 | TC0 |
| 105 | SOF |
| 106 | #3 |
| 107 | TC0 |
| 108 | EOF |
| 109 | #3 |
| 110 | CRC |
| 111 | EOF |
| 112 | CRC |
| 113 | AFC |
| 114 | TC0 |
| 115 | AFC |
| 116 | No unacknowledged Frames |
| 117 | #3 |
| 118 | in the TC0 TX buffer so the |
| 119 | TC0 |
| 120 | TC0_REPLAY_TIMER is |
| 121 | CRC |
| 122 | #3 |
| 123 | stopped. |
| 124 | CRC |
| 125 | Timer Reset |
| 126 | Legend |
| 127 | Timer Stopped |
| 128 | Timer Running |
| 129 | Timer Expired |
| 130 | and Running |


## Figure 124 — Retransmission Triggered by TC0_REPLAY_TIMER Expiration

- 图号: Figure 124
- 类型: 状态机
- 所属章节: B.1.2
- 图片: images/fig-124.png
- PDF 页: 345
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
| 5 | TC0_REPLAY_TIMER |
| 6 | AFC |
| 7 | TC0 |
| 8 | AFC |
| 9 | #15 |
| 10 | TC0 |
| 11 | CRC |
| 12 | #15 |
| 13 | CRC |
| 14 | SOF |
| 15 | TC0 |
| 16 | SOF |
| 17 | #16 |
| 18 | TC0 |
| 19 | Frame end is |
| 20 | EOF |
| 21 | #16 |
| 22 | CRC |
| 23 | not detected |
| 24 | XXX |
| 25 | CRC |
| 26 | PA_INIT.req |
| 27 | PA_INIT.cnf_L |
| 28 | NAC |
| 29 | NAC |
| 30 | CRC |
| 31 | AFC |
| 32 | AFC transmission for |
| 33 | CRC |
| 34 | TC1 |
| 35 | AFC |
| 36 | prior TC1 transmission |
| 37 | #31 |
| 38 | TC1 |
| 39 | AFC |
| 40 | AFC transmission due |
| 41 | CRC |
| 42 | #31 |
| 43 | TC1 |
| 44 | AFC |
| 45 | to NAC reception |
| 46 | AFC transmission for |
| 47 | CRC |
| 48 | #31 |
| 49 | TC0 |
| 50 | TC1 |
| 51 | AFC |
| 52 | prior TC0 transmission |
| 53 | CRC |
| 54 | #31 |
| 55 | TC0 |
| 56 | AFC |
| 57 | AFC transmission due |
| 58 | CRC |
| 59 | #31 |
| 60 | TC0 |
| 61 | SOF |
| 62 | AFC |
| 63 | to NAC reception |
| 64 | CRC |
| 65 | #15 |
| 66 | Retransmission of all |
| 67 | TC0 |
| 68 | SOF |
| 69 | Frames that have not |
| 70 | CRC |
| 71 | #16 |
| 72 | #15 |
| 73 | TC0 |
| 74 | been acknowledged |
| 75 | CRC |
| 76 | EOF |
| 77 | #16 |
| 78 | CRC |
| 79 | EOF |
| 80 | CRC |
| 81 | Timer Reset |
| 82 | Legend |
| 83 | Timer Stopped |
| 84 | Timer Running |
| 85 | Timer Expired |
| 86 | and Running |


## Figure 125 — Retransmission Due to Wrong Frame Sequence Number

- 图号: Figure 125
- 类型: 时序图
- 所属章节: B.1.2
- 图片: images/fig-125.png
- PDF 页: 346
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Local TX |
| 2 | Remote RX |
| 3 | Remote TX |
| 4 | Local RX |
| 5 | TC0_REPLAY_TIMER |
| 6 | AFC |
| 7 | TC0 |
| 8 | AFC |
| 9 | #15 |
| 10 | TC0 |
| 11 | CRC |
| 12 | #15 |
| 13 | CRC |
| 14 | SOF |
| 15 | TC0 |
| 16 | SOF |
| 17 | #16 |
| 18 | TC0 |
| 19 | EOF |
| 20 | #16 |
| 21 | CRC |
| 22 | SOF and/or EOF |
| 23 | SOF |
| 24 | EOF |
| 25 | CRC |
| 26 | not detected |
| 27 | TC0 |
| 28 | XXX |
| 29 | #17 |
| 30 | TC0 |
| 31 | Frame with |
| 32 | EOF |
| 33 | #XX |
| 34 | unexpected Frame |
| 35 | CRC |
| 36 | number is received. |
| 37 | SOF |
| 38 | XXX |
| 39 | CRC |
| 40 | This Frame and all |
| 41 | TC0 |
| 42 | SOF |
| 43 | following Frames |
| 44 | #18 |
| 45 | are discarded until a |
| 46 | TC0 |
| 47 | EOF |
| 48 | Frame with the |
| 49 | #18 |
| 50 | CRC |
| 51 | expected Frame |
| 52 | SOF |
| 53 | EOF |
| 54 | number is received. |
| 55 | CRC |
| 56 | TC0 |
| 57 | AFC |
| 58 | SOF |
| 59 | For indication to |
| 60 | #19 |
| 61 | Local a NAC Frame |
| 62 | TC0 |
| 63 | AFC |
| 64 | TC0 |
| 65 | transmission is |
| 66 | EOF |
| 67 | #19 |
| 68 | #16 |
| 69 | triggered. |
| 70 | TC0 |
| 71 | CRC |
| 72 | CRC |
| 73 | EOF |
| 74 | #16 |
| 75 | NAC |
| 76 | CRC |
| 77 | CRC |
| 78 | NAC |
| 79 | CRC |
| 80 | CRC |
| 81 | AFC |
| 82 | TC1 |
| 83 | AFC |
| 84 | #31 |
| 85 | TC1 |
| 86 | CRC |
| 87 | #31 |
| 88 | AFC |
| 89 | CRC |
| 90 | TC0 |
| 91 | AFC |
| 92 | #31 |
| 93 | TC0 |
| 94 | CRC |
| 95 | #31 |
| 96 | SOF |
| 97 | CRC |
| 98 | TC0 |
| 99 | SOF |
| 100 | #17 |
| 101 | TC0 |
| 102 | EOF |
| 103 | #17 |
| 104 | CRC |
| 105 | EOF |
| 106 | CRC |
| 107 | Timer Reset |
| 108 | Legend |
| 109 | Timer Stopped |
| 110 | Timer Running |
| 111 | Timer Expired |
| 112 | and Running |


## Figure 126 — No Retransmission Due to Error in AFC Reception

- 图号: Figure 126
- 类型: 状态机
- 所属章节: B.1.2
- 图片: images/fig-126.png
- PDF 页: 348
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Replay Timers |
| 2 | Local TX |
| 3 | Remote RX |
| 4 | Remote TX |
| 5 | Local RX |
| 6 | TC0 |
| 7 | TC1 |
| 8 | SOF |
| 9 | TC0 |
| 10 | SOF |
| 11 | #1 |
| 12 | TC0 |
| 13 | SOF |
| 14 | #1 |
| 15 | TC1 |
| 16 | SOF |
| 17 | #0 |
| 18 | TC1 |
| 19 | EOF |
| 20 | #0 |
| 21 | CRC |
| 22 | COF |
| 23 | EOF |
| 24 | CRC |
| 25 | TC0 |
| 26 | COF |
| 27 | #1 |
| 28 | TC0 |
| 29 | AFC |
| 30 | EOF |
| 31 | #1 |
| 32 | TC1 |
| 33 | CRC |
| 34 | AFC |
| 35 | Bit error, AFC1 |
| 36 | SOF |
| 37 | EOF |
| 38 | #0 |
| 39 | TC1 |
| 40 | CRC |
| 41 | Frame is discarded |
| 42 | SOF |
| 43 | CRC |
| 44 | #0 |
| 45 | TC0 |
| 46 | CRC |
| 47 | TC0 |
| 48 | NAC |
| 49 | NAC |
| 50 | CRC |
| 51 | COF |
| 52 | CRC |
| 53 | TC0 |
| 54 | COF |
| 55 | AFC |
| 56 | #2 |
| 57 | TC0 |
| 58 | TC1 |
| 59 | EOF |
| 60 | AFC |
| 61 | #2 |
| 62 | CRC |
| 63 | #0 |
| 64 | TC1 |
| 65 | SOF |
| 66 | EOF |
| 67 | CRC |
| 68 | #0 |
| 69 | TC0 |
| 70 | SOF |
| 71 | AFC |
| 72 | CRC |
| 73 | #3 |
| 74 | TC0 |
| 75 | AFC |
| 76 | EOF |
| 77 | #3 |
| 78 | #1 |
| 79 | TC0 |
| 80 | CRC |
| 81 | EOF |
| 82 | CRC |
| 83 | #1 |
| 84 | CRC |
| 85 | CRC |
| 86 | No unacknowledged Frames |
| 87 | in the TC1 TX buffer so the |
| 88 | TC1_REPLAY_TIMER is |
| 89 | stopped. |
| 90 | AFC |
| 91 | TC0 |
| 92 | AFC |
| 93 | #3 |
| 94 | TC0 |
| 95 | CRC |
| 96 | #3 |
| 97 | CRC |
| 98 | TC0_REPLAY_TIMER is |
| 99 | stopped on the receipt of |
| 100 | the AFC Frame. |
| 101 | Timer Reset |
| 102 | Legend |
| 103 | Timer Stopped |
| 104 | Timer Running |
| 105 | Timer Expired |
| 106 | and Running |


## Figure 127 — Forward Link Use-Case

- 图号: Figure 127
- 类型: 框图
- 所属章节: B.2.1
- 图片: images/fig-127.png
- PDF 页: 349
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | TC0 Frame transmission is finalized. The IRQ Message is delivered faster with preemption. |
| 2 | Upper Layer |
| 3 | DL |
| 4 | Upper Layer |
| 5 | 10 Mbps Link |
| 6 | TC0: Bulky Data Transfer – DL_MTU Size |
| 7 | TC1: IRQ – Small Size |


## Figure 128 — Forward Link Use-Case Without Preemption

- 图号: Figure 128
- 类型: 框图
- 所属章节: B.2.1
- 图片: images/fig-128.png
- PDF 页: 349
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | TC0 Frame transmission is finalized. The IRQ Message is delivered faster with preemption. |
| 2 | Upper Layer |
| 3 | DL |
| 4 | Upper Layer |
| 5 | 10 Mbps Link |
| 6 | TC0: Bulky Data Transfer – DL_MTU Size |
| 7 | TC1: IRQ – Small Size |
| 8 | Figure 127 Forward Link Use-Case |
| 9 | Upper Layer |
| 10 | DL |
| 11 | Upper Layer |
| 12 | 10 Mbps Link |
| 13 | TC0: Bulky Data Transfer – DL_MTU Size |
| 14 | TC1: IRQ – Small Size |


## Figure 129 — Forward Link Use-Case with Preemption – Start of Preemption

- 图号: Figure 129
- 类型: 框图
- 所属章节: B.2.1
- 图片: images/fig-129.png
- PDF 页: 349
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | TC0 Frame transmission is finalized. The IRQ Message is delivered faster with preemption. |
| 2 | Upper Layer |
| 3 | DL |
| 4 | Upper Layer |
| 5 | 10 Mbps Link |
| 6 | TC0: Bulky Data Transfer – DL_MTU Size |
| 7 | TC1: IRQ – Small Size |
| 8 | Figure 127 Forward Link Use-Case |
| 9 | Upper Layer |
| 10 | DL |
| 11 | Upper Layer |
| 12 | 10 Mbps Link |
| 13 | TC0: Bulky Data Transfer – DL_MTU Size |
| 14 | TC1: IRQ – Small Size |
| 15 | Figure 128 Forward Link Use-Case Without Preemption |
| 16 | Upper Layer |
| 17 | DL |
| 18 | Upper Layer |
| 19 | 10 Mbps Link |
| 20 | TC0: Bulky Data Transfer – DL_MTU Size |
| 21 | TC1: IRQ – Small Size |


## Figure 130 — Forward Link Use-Case with Preemption – End of Preemption

- 图号: Figure 130
- 类型: 框图
- 所属章节: B.2.1
- 图片: images/fig-130.png
- PDF 页: 350
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Upper Layer |
| 2 | DL |
| 3 | Upper Layer |
| 4 | 10 Mbps Link |
| 5 | TC0: Bulky Data Transfer – DL_MTU Size |
| 6 | TC1: IRQ – Small Size |


## Figure 131 — Reverse Link Use-Case

- 图号: Figure 131
- 类型: 状态机
- 所属章节: B.2.2
- 图片: images/fig-131.png
- PDF 页: 350
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | reverse Link. |
| 2 | Upper Layer |
| 3 | DL |
| 4 | Upper Layer |
| 5 | 1 Gbps Link |
| 6 | Ack and |
| 7 | AFC |
| 8 | Credits |
| 9 | FSM |
| 10 | 10 Mbps Link |
| 11 | TC0 |
| 12 | TC1 |
| 13 | AFC ready to send, Ack and credits received |
| 14 | Transmission blocked |


## Figure 132 — Reverse Link Use-Case Without Preemption – AFC1 is Blocked

- 图号: Figure 132
- 类型: 状态机
- 所属章节: B.2.2
- 图片: images/fig-132.png
- PDF 页: 351
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Upper Layer |
| 2 | DL |
| 3 | Upper Layer |
| 4 | 1 Gbps Link |
| 5 | Ack and |
| 6 | AFC |
| 7 | Credits |
| 8 | FSM |
| 9 | 10 Mbps Link |
| 10 | TC0 |
| 11 | TC1 |
| 12 | AFC ready to send, Ack and credits received |
| 13 | Transmission blocked |


## Figure 133 — Reverse Link Use-Case Without Preemption – TC1 Data is Blocked

- 图号: Figure 133
- 类型: 状态机
- 所属章节: B.2.2
- 图片: images/fig-133.png
- PDF 页: 351
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Transmission blocked |
| 2 | Figure 132 Reverse Link Use-Case Without Preemption – AFC1 is Blocked |
| 3 | Upper Layer |
| 4 | DL |
| 5 | Upper Layer |
| 6 | 1 Gbps Link |
| 7 | Ack and |
| 8 | AFC |
| 9 | Credits |
| 10 | FSM |
| 11 | 10 Mbps Link |
| 12 | TC0 |
| 13 | TC1 |
| 14 | AFC ready to send, Ack and credits received |
| 15 | Transmission blocked |


## Figure 134 — Reverse Link Use-Case Without Preemption – AFC1 Transmission

- 图号: Figure 134
- 类型: 状态机
- 所属章节: B.2.2
- 图片: images/fig-134.png
- PDF 页: 352
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Upper Layer |
| 2 | DL |
| 3 | Upper Layer |
| 4 | 1 Gbps Link |
| 5 | Ack and |
| 6 | AFC |
| 7 | Credits |
| 8 | FSM |
| 9 | 10 Mbps Link |
| 10 | TC0 |
| 11 | TC1 |
| 12 | AFC ready to send, Ack and credits received |
| 13 | Transmission blocked |


## Figure 135 — Reverse Link Use-Case With Preemption – AFC1 Transmission

- 图号: Figure 135
- 类型: 状态机
- 所属章节: B.2.2
- 图片: images/fig-135.png
- PDF 页: 352
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Upper Layer |
| 2 | DL |
| 3 | Upper Layer |
| 4 | 1 Gbps Link |
| 5 | Ack and |
| 6 | AFC |
| 7 | Credits |
| 8 | FSM |
| 9 | 10 Mbps Link |
| 10 | TC0 |
| 11 | TC1 |
| 12 | AFC ready to send, Ack and credits received |
| 13 | Transmission pre-empted |


## Figure 136 — Reverse Link Use-Case With Preemption – AFC1 Reception

- 图号: Figure 136
- 类型: 状态机
- 所属章节: B.2.2
- 图片: images/fig-136.png
- PDF 页: 353
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Upper Layer |
| 2 | DL |
| 3 | Upper Layer |
| 4 | 1 Gbps Link |
| 5 | Ack and |
| 6 | AFC |
| 7 | Credits |
| 8 | FSM |
| 9 | 10 Mbps Link |
| 10 | TC0 |
| 11 | TC1 |
| 12 | AFC ready to send, Ack and credits received |
| 13 | Transmission pre-empted |


## Figure 137 — Reverse Link Use-Case with Preemption – End of Preemption

- 图号: Figure 137
- 类型: 状态机
- 所属章节: B.2.2
- 图片: images/fig-137.png
- PDF 页: 353
- 人工校对: 未校对

### 内容

转换关系: **未从图中提取**（箭头方向与触发条件需人工核对）。
有正文状态转换表时以表为准；无表时本图的转换语义标【待确认】。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Upper Layer |
| 2 | DL |
| 3 | Upper Layer |
| 4 | 1 Gbps Link |
| 5 | Ack and |
| 6 | AFC |
| 7 | Credits |
| 8 | FSM |
| 9 | 10 Mbps Link |
| 10 | TC0 |
| 11 | TC1 |
| 12 | AFC ready to send, Ack and credits received |
| 13 | Transmission pre-empted |
| 14 | Figure 136 Reverse Link Use-Case With Preemption – AFC1 Reception |
| 15 | Upper Layer |
| 16 | DL |
| 17 | Upper Layer |
| 18 | 1 Gbps Link |
| 19 | Ack and |
| 20 | AFC |
| 21 | Credits |
| 22 | FSM |
| 23 | 10 Mbps Link |
| 24 | TC0 |
| 25 | TC1 |
| 26 | AFC ready to send, Ack and credits received |
| 27 | Transmission pre-empted |


## Figure 138 — CCITT CRC Example

- 图号: Figure 138
- 类型: 结构图
- 所属章节: B.3
- 图片: images/fig-138.png
- PDF 页: 354
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | CRC |
| 2 | Register |
| 3 | (X15 .. X0) |
| 4 | Initial Value |
| 5 | 0xFFFF |
| 6 | HEX value |
| 7 | ESC_DL |
| 8 | SOF |
| 9 | TC=TC0 |
| 10 | Reserved |
| 11 | 0x10107 |
| 12 | 0x4EF8 |
| 13 | DestDeviceID_Enc = 2 |
| 14 | DestCPortID_Enc = 1 |
| 15 | 0x08284 |
| 16 | 0x2D5E |
| 17 | L3s=1 |
| 18 | L4s=1 |
| 19 | FCT=0 |
| 20 | ECM=0 |
| 21 | ‘1’ (0x31) |
| 22 | ‘2’ (0x32) |
| 23 | 0x03132 |
| 24 | 0xA796 |
| 25 | ‘3’ (0x33) |
| 26 | ‘4’ (0x34) |
| 27 | 0x03334 |
| 28 | 0xE93D |
| 29 | ‘5’ (0x35) |
| 30 | ‘6’ (0x36) |
| 31 | 0x03536 |
| 32 | 0x375D |
| 33 | ‘7’ (0x37) |
| 34 | ‘8’ (0x38) |
| 35 | 0x03738 |
| 36 | 0x05ED |
| 37 | ‘9’ (0x39) |
| 38 | ‘A’ (0x41) |
| 39 | 0x03941 |
| 40 | 0x5125 |
| 41 | ‘B’ (0x42) |
| 42 | ‘C’ (0x43) |
| 43 | 0x04243 |
| 44 | 0x819B |
| 45 | ESC_DL |
| 46 | EOF_EVEN |
| 47 | Frame Seq. Number=0x0A |
| 48 | 0x1012A |
| 49 | 0xB5DF |
| 50 | CCITT CRC-16 = 0x4A20 |
| 51 | 0x04A20 |
| 52 | 1's Complement |


## Figure 139 — Common Usage of SAP Primitives

- 图号: Figure 139
- 类型: 框图
- 所属章节: Annex C
- 图片: images/fig-139.png
- PDF 页: 355
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Layer n+1 |
| 2 | Layer n |
| 3 | Layer n+1 |
| 4 | .req |
| 5 | .ind |
| 6 | .rsp |
| 7 | .cnf |


## Figure 140 — Ambiguous Usage of SAP Primitives

- 图号: Figure 140
- 类型: 框图
- 所属章节: C.1
- 图片: images/fig-140.png
- PDF 页: 356
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Layer n+1 |
| 2 | Layer n |
| 3 | Layer n+1 |
| 4 | .req |
| 5 | .cnf |
| 6 | .ind |
| 7 | .rsp |
| 8 | .rsp |
| 9 | .cnf |


## Figure 141 — Usage of the Local SAP Primitives

- 图号: Figure 141
- 类型: 框图
- 所属章节: C.1
- 图片: images/fig-141.png
- PDF 页: 357
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Layer n+1 |
| 2 | Layer n |
| 3 | Layer n+1 |
| 4 | .req |
| 5 | .cnf_L |
| 6 | .ind |
| 7 | .rsp_L |
| 8 | .rsp |
| 9 | .cnf |


## Figure 142 — Top Level Multiplexed CPort Signal Interface Diagram

- 图号: Figure 142
- 类型: 结构图
- 所属章节: D.1
- 图片: images/fig-142.png
- PDF 页: 360
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Application Layer |
| 2 | Cport Stream |
| 3 | Arbitration Control |
| 4 | (Proprietary Interface) |
| 5 | Arbiter |
| 6 | Multiplexer |
| 7 | (Round Robin) |
| 8 | (Proprietory) |
| 9 | Mux’d |
| 10 | Transport Layer (L4) |
| 11 | UniPro |
| 12 | Multiplexed CPort Signal |
| 13 | Mux’d |
| 14 | Interface |


## Figure 143 — Multiplexed CPort Signal Interface Example

- 图号: Figure 143
- 类型: 结构图
- 所属章节: D.1.1
- 图片: images/fig-143.png
- PDF 页: 361
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | L4 |
| 2 | Global |
| 3 | t_clk |
| 4 | t_tx_valid |
| 5 | t_tx_accept |
| 6 | t_tx_cportid[C:0] |
| 7 | t_tx_data[(8*N-1):0] |
| 8 | T_CO_DATA.req |
| 9 | t_tx_byte_en[(N-1):0] |
| 10 | t_tx_result[2:0] |
| 11 | t_tx_eof |
| 12 | t_tx_eom |
| 13 | t_rx_valid |
| 14 | t_rx_accept |
| 15 | t_rx_cportid[C:0] |
| 16 | t_rx_data[(8*N-1):0] |
| 17 | T_CO_DATA.ind |
| 18 | t_rx_byte_en[(N-1):0] |
| 19 | Application |
| 20 | t_rx_fragment_status[2:0] |
| 21 | t_rx_som |
| 22 | t_rx_eom |
| 23 | t_rx_eof |
| 24 | t_fc_valid |
| 25 | t_fc_accept |
| 26 | t_fc_cportid[C:0] |
| 27 | T_CO_FLOWCONTROL.req |
| 28 | t_fc_credits[F:0] |
| 29 | t_fc_credits_accepted[F:0] |
| 30 | t_fc_req_result[2:0] |
| 31 | t_txsa_cport_status[(2*P-1):0] |
| 32 | TX Status and Arbitration |
| 33 | t_txsa_fc_for_maxsegment[(P-1):0] |
| 34 | t_txsa_end_segment[(P-1):0] |


## Figure 144 — Transmitter Data Transfer Example for Multiplexed CPort Signal Interface

- 图号: Figure 144
- 类型: 结构图
- 所属章节: D.1.2
- 图片: images/fig-144.png
- PDF 页: 368
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_tx_valid |
| 3 | t_tx_accept |
| 4 | t_tx_cportid[C:0] |
| 5 | t_tx_data[31:24] |
| 6 | D0 |
| 7 | D4 |
| 8 | D8 |
| 9 | ... |
| 10 | Dn-6 |
| 11 | Dn-2 |
| 12 | D0 |
| 13 | D4 |
| 14 | D8 |
| 15 | t_tx_data[23:16] |
| 16 | D1 |
| 17 | D5 |
| 18 | D9 |
| 19 | ... |
| 20 | Dn-5 |
| 21 | Dn-1 |
| 22 | D1 |
| 23 | D5 |
| 24 | D9 |
| 25 | t_tx_data[15:8] |
| 26 | D2 |
| 27 | D6 |
| 28 | D10 |
| 29 | ... |
| 30 | Dn-4 |
| 31 | Dn |
| 32 | D2 |
| 33 | D6 |
| 34 | D10 |
| 35 | t_tx_data[7:0] |
| 36 | D3 |
| 37 | D7 |
| 38 | D11 |
| 39 | ... |
| 40 | Dn-3 |
| 41 | X |
| 42 | D3 |
| 43 | D7 |
| 44 | D11 |
| 45 | t_tx_byte_en[3:0] |
| 46 | 0b1111 |
| 47 | 0b1110 |
| 48 | 0b1111 |
| 49 | t_tx_result[2:0] |
| 50 | SUCCESS |
| 51 | t_tx_eof |
| 52 | t_tx_eom |
| 53 | Cycle |
| 54 | ... |
| 55 | Cycle 1 |
| 56 | Cycle 2 |
| 57 | Cycle 3 |
| 58 | N-1 |
| 59 | N |
| 60 | N+1 |
| 61 | N+2 |
| 62 | N+3 |
| 63 | N+4 |


## Figure 145 — Transmission of a Message as Multiple Fragments

- 图号: Figure 145
- 类型: 时序图
- 所属章节: D.1.2
- 图片: images/fig-145.png
- PDF 页: 369
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_tx_valid |
| 3 | t_tx_accept |
| 4 | t_tx_cportid[C:0] |
| 5 | t_tx_data[31:24] |
| 6 | D0 |
| 7 | D4 |
| 8 | D8 |
| 9 | ... |
| 10 | Dfn-7 |
| 11 | Dfn-3 |
| 12 | Dfn+D0 |
| 13 | Dfn+D4 |
| 14 | Dfn+D8 |
| 15 | ... |
| 16 | Dmn-6 |
| 17 | Dmn-2 |
| 18 | t_tx_data[23:16] |
| 19 | D1 |
| 20 | D5 |
| 21 | D9 |
| 22 | ... |
| 23 | Dfn-6 |
| 24 | Dfn-2 |
| 25 | Dfn+D1 |
| 26 | Dfn+D5 |
| 27 | Dfn+D9 |
| 28 | ... |
| 29 | Dmn-5 |
| 30 | Dmn-1 |
| 31 | t_tx_data[15:8] |
| 32 | D2 |
| 33 | D6 |
| 34 | D10 |
| 35 | ... |
| 36 | Dfn-5 |
| 37 | Dfn-1 |
| 38 | Dfn+D2 |
| 39 | Dfn+D6 |
| 40 | Dfn+D10 |
| 41 | ... |
| 42 | Dmn-4 |
| 43 | Dmn |
| 44 | t_tx_data[7:0] |
| 45 | D3 |
| 46 | D7 |
| 47 | D11 |
| 48 | ... |
| 49 | X |
| 50 | Dfn-4 |
| 51 | Dfn |
| 52 | Dfn+D3 |
| 53 | Dfn+D7 |
| 54 | Dfn+D11 |
| 55 | ... |
| 56 | Dmn-3 |
| 57 | t_tx_byte_en[3:0] |
| 58 | 0b1111 |
| 59 | 0b1110 |
| 60 | t_tx_result[2:0] |
| 61 | SUCCESS |
| 62 | t_tx_eof |
| 63 | t_tx_eom |
| 64 | Cycle |
| 65 | ... |
| 66 | Cycle 1 |
| 67 | Cycle 2 |
| 68 | Cycle 3 |
| 69 | f(last) |
| 70 | f(last+1) |
| 71 | m(last) |
| 72 | Message Fragment 1 |
| 73 | Message Fragment 2 |


## Figure 146 — Receiver Data Transfer Example

- 图号: Figure 146
- 类型: 结构图
- 所属章节: D.1.2
- 图片: images/fig-146.png
- PDF 页: 370
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_rx_valid |
| 3 | t_rx_accept |
| 4 | t_rx_cportid[C:0] |
| 5 | t_rx_data[31:24] |
| 6 | D0 |
| 7 | D4 |
| 8 | D8 |
| 9 | ... |
| 10 | Dn-5 |
| 11 | Dn-1 |
| 12 | D0 |
| 13 | D4 |
| 14 | ... |
| 15 | t_rx_data[23:16] |
| 16 | D1 |
| 17 | D5 |
| 18 | D9 |
| 19 | ... |
| 20 | Dn-4 |
| 21 | Dn |
| 22 | D1 |
| 23 | D5 |
| 24 | ... |
| 25 | t_rx_data[15:8] |
| 26 | D2 |
| 27 | D6 |
| 28 | D10 |
| 29 | ... |
| 30 | Dn-3 |
| 31 | X |
| 32 | D2 |
| 33 | D6 |
| 34 | ... |
| 35 | t_rx_data[7:0] |
| 36 | D3 |
| 37 | D7 |
| 38 | D11 |
| 39 | ... |
| 40 | Dn-2 |
| 41 | X |
| 42 | D3 |
| 43 | D7 |
| 44 | ... |
| 45 | t_rx_byte_en[3:0] |
| 46 | 0b1111 |
| 47 | 0b1100 |
| 48 | t_rx_fragment_status |
| 49 | FRAGMENT_CORRECT |
| 50 | FRAGMENT_CORRUPT |
| 51 | t_rx_eof |
| 52 | t_rx_eom |
| 53 | t_rx_som |
| 54 | Cycle |
| 55 | ... |
| 56 | Cycle 1 |
| 57 | Cycle 2 |
| 58 | Cycle 3 |
| 59 | Cycle 4 |
| 60 | N-1 |
| 61 | N |
| 62 | N+1 |
| 63 | N+2 |
| 64 | N+3 |


## Figure 147 — Flow Control Credit Transfer Example

- 图号: Figure 147
- 类型: 流程图
- 所属章节: D.1.2
- 图片: images/fig-147.png
- PDF 页: 371
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_fc_valid |
| 3 | t_fc_accept |
| 4 | t_fc_cportid[C:0] |
| 5 | X |
| 6 | t_fc_credits[F:0] |
| 7 | C0 |
| 8 | X |
| 9 | C1 |
| 10 | C2 |
| 11 | X |
| 12 | t_fc_credits_accepted[F:0] |
| 13 | X |
| 14 | C0 |
| 15 | X |
| 16 | C1 |
| 17 | C2 |
| 18 | X |
| 19 | t_fc_result |
| 20 | X |
| 21 | SUCCESS |
| 22 | SUCCESS SUCCESS |
| 23 | Cycle 1 |
| 24 | Cycle 2 |
| 25 | Cycle 3 |
| 26 | Cycle 4 |
| 27 | Cycle 5 |
| 28 | Cycle 6 Cycle 7 Cycle 8 |


## Figure 148 — Top Level Non-multiplexed CPort Signal Interface Diagram

- 图号: Figure 148
- 类型: 结构图
- 所属章节: D.2
- 图片: images/fig-148.png
- PDF 页: 372
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Application Layer |
| 2 | Application |
| 3 | Transport Layer (L4) |
| 4 | CPort Signal Interface |


## Figure 149 — Non-Multiplexed CPort Signal Interface Example

- 图号: Figure 149
- 类型: 结构图
- 所属章节: D.2.1
- 图片: images/fig-149.png
- PDF 页: 373
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | L4 |
| 2 | Global |
| 3 | t_clk |
| 4 | t_tx_valid |
| 5 | t_tx_accept |
| 6 | t_tx_data[(8*N-1):0] |
| 7 | T_CO_DATA.req |
| 8 | t_tx_byte_en[(N-1):0] |
| 9 | t_tx_result[2:0] |
| 10 | t_tx_eof |
| 11 | t_tx_eom |
| 12 | t_rx_valid |
| 13 | t_rx_accept |
| 14 | Application |
| 15 | t_rx_data[(8*N-1):0] |
| 16 | t_rx_byte_en[(N-1):0] |
| 17 | T_CO_DATA.ind |
| 18 | t_rx_fragment_status[2:0] |
| 19 | t_rx_som |
| 20 | t_rx_eom |
| 21 | t_rx_eof |
| 22 | t_fc_valid |
| 23 | t_fc_accept |
| 24 | T_CO_FLOWCONTROL.req |
| 25 | t_fc_credits[F:0] |
| 26 | t_fc_credits_accepted[F:0] |
| 27 | t_fc_req_result[2:0] |


## Figure 150 — Example of Data Transmitted Simultaneously From Two CPorts

- 图号: Figure 150
- 类型: 结构图
- 所属章节: D.2.2
- 图片: images/fig-150.png
- PDF 页: 378
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_tx_valid(1) |
| 3 | t_tx_accept(1) |
| 4 | t_tx_data[31:24](1) |
| 5 | A0 |
| 6 | A4 |
| 7 | A8 |
| 8 | A12 |
| 9 | A16 |
| 10 | A20 |
| 11 | A24 |
| 12 | t_tx_data[7:0](1) |
| 13 | A3 |
| 14 | A7 |
| 15 | A11 |
| 16 | A15 |
| 17 | A19 |
| 18 | A23 |
| 19 | A27 |
| 20 | t_tx_result[2:0](1) |
| 21 | SUCCESS |
| 22 | t_tx_eof(1) |
| 23 | t_tx_valid(2) |
| 24 | t_tx_accept(2) |
| 25 | t_tx_data[31:24](2) |
| 26 | B0 |
| 27 | B4 |
| 28 | B8 |
| 29 | B12 |
| 30 | B3 |
| 31 | B7 |
| 32 | B11 |
| 33 | B15 |
| 34 | t_tx_data[7:0](2) |
| 35 | t_tx_result[2:0](2) |
| 36 | SUCCESS |
| 37 | t_tx_eof(2) |


## Figure 151 — Example of Data Transmitted from One CPort at a Time

- 图号: Figure 151
- 类型: 结构图
- 所属章节: D.2.2
- 图片: images/fig-151.png
- PDF 页: 379
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | t_clk |
| 2 | t_tx_valid(1) |
| 3 | t_tx_accept(1) |
| 4 | t_tx_data[31:24](1) |
| 5 | A0 |
| 6 | A4 |
| 7 | A8 |
| 8 | A12 |
| 9 | t_tx_data[7:0](1) |
| 10 | A3 |
| 11 | A7 |
| 12 | A11 |
| 13 | A15 |
| 14 | t_tx_result[2:0](1) |
| 15 | SUCCESS |
| 16 | t_tx_eof(1) |
| 17 | t_tx_valid(2) |
| 18 | t_tx_accept(2) |
| 19 | t_tx_data[31:24](2) |
| 20 | B0 |
| 21 | B4 |
| 22 | B8 |
| 23 | B12 |
| 24 | t_tx_data[7:0](2) |
| 25 | B3 |
| 26 | B7 |
| 27 | B11 |
| 28 | B15 |
| 29 | t_tx_result[2:0](2) |
| 30 | SUCCESS |
| 31 | t_tx_eof(2) |


---

## 说明

- 「图内印刷文字」来自 PDF 文本层中落在该图框内的文字行，按 (y, x) 阅读顺序排列，
  未做任何改写；重复出现且位置极近的标注只保留一次。
- 「类型」由图题关键词与图内标注形态推断，可能把结构图判成框图一类的近邻类别，
  仅作检索过滤用，不作为内容依据。
- 本文件在重新转换时**保留已有条目原文**，只追加新图；人工校对结果不会被覆盖。

---

## 说明

- 「图内印刷文字」来自 PDF 文本层中落在该图框内的文字行，按 (y, x) 阅读顺序排列，
  未做任何改写；重复出现且位置极近的标注只保留一次。
- 「类型」由图题关键词与图内标注形态推断，可能把结构图判成框图一类的近邻类别，
  仅作检索过滤用，不作为内容依据。
- 本文件在重新转换时**保留已有条目原文**，只追加新图；人工校对结果不会被覆盖。
