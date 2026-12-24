# JESD223F — 图表结构化描述（分片 1/1：ufs-spec-jesd223f）

> 拆分说明：本文件仅包含本分片所含图片对应的图表描述（31/31 张）；其他图表位于同规范的其他分片 Skill。

本文件把 PDF 中的图（矢量图/位图）转成可检索的结构化文本。图片本身对文本检索不可见，
状态机、时序图、流程图里的知识只有落到这里才进入语料。

**生成方式**：每条描述由「图题 + 图框内的印刷文字（PDF 文本层按阅读顺序提取）+ 所属章节」
程序化合成。图内文字是逐字转录、无损的；但**箭头方向、分支条件、时序先后无法从文本层
取得**，因此每条都标注 `未校对`，其转换/流向语义在 `ufs-support-expert` 中只会作为
【推断】/【待确认】输出，除非正文有对应的状态转换表或时序表印证（有表以表为准）。


## Figure 1 — UFS Architecture Overview

- 图号: Figure 1
- 类型: 结构图
- 所属章节: 4
- 图片: images/fig-1.png
- PDF 页: 15
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Application Software |
| 2 | OS/Common UFS Host Controller Driver |
| 3 | UFS Host Controller Interface |
| 4 | UTP Protocol Engine |
| 5 | UFS InterConnect |
| 6 | Tx+ |
| 7 | Tx- |
| 8 | Rx- |
| 9 | Rx+ |
| 10 | UFS InterConnect |
| 11 | UTP Protocol Engine |
| 12 | UFS Mass Storage Device Interface |
| 13 | NVM Core |



## Figure 2 — General Architecture of UFS Host Controller Interface.

- 图号: Figure 2
- 类型: 结构图
- 所属章节: 4.1-4.3
- 图片: images/fig-2.png
- PDF 页: 16
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host Memory Space |
| 2 | IO Memory/Register Space |
| 3 | UTP Transfer Request List |
| 4 | UTP Transfer Request |
| 5 | Command UPIU |
| 6 | Descriptor |
| 7 | Response UPIU |
| 8 | UTP Transfer Request |
| 9 | PRDT |
| 10 | Data buffer |
| 11 | Descriptor |
| 12 | Host Controller Capabilities |
| 13 | Data buffer |
| 14 | Data buffer |
| 15 | Interrupt and host status |
| 16 | Data buffer |
| 17 | Command UPIU |
| 18 | UTP Transfer Request |
| 19 | Response UPIU |
| 20 | UTP Task Management Request |
| 21 | UTP Transfer Request |
| 22 | Descriptor |
| 23 | UIC Command |
| 24 | Command UPIU |
| 25 | Vendor Specific |
| 26 | Response UPIU |
| 27 | UTP Task Management |
| 28 | PRDT |
| 29 | Data buffer |
| 30 | Request List |
| 31 | Data buffer |
| 32 | Task Management |
| 33 | Data buffer |
| 34 | Request UPIU |
| 35 | Data buffer |
| 36 | Task Management |
| 37 | Response UPIU |
| 38 | Task Management |
| 39 | Request UPIU |
| 40 | Task Management |
| 41 | Response UPIU |
| 42 | Task Management |
| 43 | Request UPIU |
| 44 | Task Management |
| 45 | Response UPIU |



## Figure 3 — A Conceptual Block Diagram of UFS Host System

- 图号: Figure 3
- 类型: 结构图
- 所属章节: 4.1-4.3
- 图片: images/fig-3.png
- PDF 页: 18
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Application Layer |
| 2 | UFS Command Set Layer |
| 3 | Device Manager |
| 4 | Task |
| 5 | Management |
| 6 | UFS Native Command Set |
| 7 | UFS Adopted SCSI Command Set |
| 8 | Future Extension |
| 9 | UIO_SAP |
| 10 | UDM_SAP |
| 11 | UTP_CMD_SAP |
| 12 | UTP_TM_SAP |
| 13 | UFS Transport Protocol Layer (UTP) |
| 14 | UFS InterConnect Layer (UIC) |
| 15 | MIPI UniPro |
| 16 | MIPI M-PHY |



## Figure 4 — Host Controller Multi-Circular Queue Example

- 图号: Figure 4
- 类型: 结构图
- 所属章节: 4.4
- 图片: images/fig-4.png
- PDF 页: 20
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-4.png` 后补写。



## Figure 5 — Multi-Circular Queue Flow

- 图号: Figure 5
- 类型: 流程图
- 所属章节: 4.4.1-4.4.6
- 图片: images/fig-5.png
- PDF 页: 23
- 人工校对: 已校对（Trae 依图片核对 2026-09-24）
- 备注: 原文 PDF 中 Figure 5 与 Figure 6 的标题完全相同（均为 Multi-Circular Queue Flow），但为两张不同子图。本图（Figure 5，PDF 第 13 页 / 印刷页 13）为多核数据流视图：Core A 的 SQ-P → HW CONTROLLER 的 UTRD → Core B 的 CQ-M，含 Inter-Core Event Messaging；图内自带 ①–⑧ 红圈编号。另一张 Figure 6（PDF 第 14 页）为单核通用命令处理流程（SQ / CQ + Arbitrator），图内自带 1–7 编号，其正文说明为 §4.4.5 中「Figure 6 describes how the multiple circular queue mode is working ...」段落。注意：本图 ①–⑧ 编号与 §4.4.5 正文的 9 步编号并非一一对应。

### 内容

依据说明：§4.4.5 正文无状态转换表；下表 A 的红圈编号、箭头方向与字段归属均逐项核对自 `images/fig-5.png`，下表 B 为同节正文的编号步骤，用于交叉对照。

**A. 图内红圈编号 ①–⑧（逐号核对）**

| # | 图上位置 | 参与方 | 方向 / 内容（已核对） | 依据 |
|---|---|---|---|---|
| ① | `Arbitration` 块（HW CONTROLLER 内） | HW CONTROLLER | SQ0 … SQ-N 的 Head/Tail doorbell 全部汇入 `Arbitration`；HW 依 SQ 优先级从多个 SQ 中仲裁选出 SQ entry | §4.4.5（Figure 6 段落） |
| ② | `Arbitration` 输出处的 `P`，即 `SQID=P` | HW CONTROLLER | 仲裁结果以 `P` 标识该 entry 所属的 SQ，写入 UTRD 的 `SQID=P` 字段 | §4.4.2、§4.4.3 |
| ③ | UTRD 的 `CMD PTR` / `RESP Offset + Length` / `PRDT Offset + Length` | HW CONTROLLER | HW 依 UTRD 中这三个字段定位 Command、Response UPIU 与 PRDT | §4.4.5 步骤 4 |
| ④ | UTRD 的 `Overall Status` | HW CONTROLLER | HW 回写 UTRD 的 `Overall Status`（该行右侧另有一个红色 ⊗ 标记，非步骤编号） | §4.4.5 步骤 6 |
| ⑤ | HW CONTROLLER → Core B 的红色向上箭头 | HW CONTROLLER → Core B | 方向为 HW CONTROLLER → Core B：完成信息由 HW 投递到目标 CQ 所在核 | §4.4.5 步骤 7 |
| ⑥ | `CQ-M` 环形队列 → Core B 内存中的 CQ entry 字段块 | Core B | CQ entry 布局：`CMD PTR` / `RESP Offset+Len` / `PRDT Offset+Len` / `SQ Entry Offset` / `SQ Entry Size` / `SQID=P` / `Overall Status` | §4.4.3、§4.4.5 步骤 6 |
| ⑦ | `Inter-Core Event Messaging` 蓝色连线（虚线红圈） | Core B → Core A | 起点在 Core B 的 CQ entry 字段块，终点在 Core A 的 SQ entry 字段块 `SQ Entry Offset` 行；箭头指向 Core A，即方向为 Core B → Core A | §4.4.5（正文未描述 Inter-Core Event Messaging，方向依图片核对） |
| ⑧ | Core A 内存中的 SQ entry 字段块 | Core A | SQ entry 布局与 CQ entry 同构，含 `SQ Entry Offset` / `SQ Entry Size` / `SQID=P` / `Overall Status` | §4.4.1、§4.4.5 步骤 1 |

**B. 正文 §4.4.5 编号步骤（Basic MCQ processing flow）**

| # | 阶段 | 步骤 | 执行方 | 图内对应 | 依据 |
|---|---|---|---|---|---|
| 1 | Command Submission | Host SW writes an Entry to SQ | Host SW | ⑧ | §4.4.5 |
| 2 | Command Submission | Host SW updates SQ doorbell tail pointer | Host SW | SQ0 / SQ-N Tail | §4.4.5 |
| 3 | Command Processing | After fetching the Entry, Host Controller updates SQ doorbell head pointer | Host Controller | ①② | §4.4.5 |
| 4 | Command Processing | Host controller sends COMMAND UPIU to UFS device | Host Controller | ③ | §4.4.5 |
| 5 | Command Completion | Host controller receives RESPONSE UPIU | UFS Device → Host Controller | — | §4.4.5 |
| 6 | Command Completion | Host controller updates CQ Entry to include RESPONSE UPIU, Status, and Submission Queue ID | Host Controller | ④⑥ | §4.4.5 |
| 7 | Command Completion | Host controller updates CQ doorbell tail pointer. Interrupt & status generated | Host Controller | ⑤ | §4.4.5 |
| 8 | Command Completion | Host SW processes Completion Queue Entry | Host SW | — | §4.4.5 |
| 9 | Command Completion | Host SW updates CQ doorbell head pointer | Host SW | — | §4.4.5 |



## Figure 6 — Multi-Circular Queue Flow

- 图号: Figure 6
- 类型: 流程图
- 所属章节: 4.4.1-4.4.6
- 图片: images/fig-6.png
- PDF 页: 24
- 人工校对: 已校对（Trae 依正文 §4.4.5 编号步骤核对 2026-09-24）
- 备注: 原文 PDF 中 Figure 6 与 Figure 5 的标题完全相同（均为 Multi-Circular Queue Flow），但为两张不同子图。本图（Figure 6，PDF 第 14 页 / 印刷页 14）为单核通用命令处理流程：Host System（SQ / CQ + SQ Tail / SQ Head / CQ Head / CQ Tail + Arbitrator）与 UFS Device，图内自带 1–7 编号，正文说明见 §4.4.5 中「Figure 6 describes how the multiple circular queue mode is working ...」段落（逐条对应）。另一张 Figure 5（PDF 第 13 页）为多核（Core A / Core B）数据流视图。

### 内容

依据说明：图内自带 7 步编号，与 §4.4.5 中「Figure 6 describes how ...」段落逐条对应（该段落本身无编号，编号取自图内）；指针归属依图内图例（红虚线框 = Managed by Host S/W，黄虚线框 = Managed by HCI）。

**参与方**

| # | 参与方 | 角色 | 依据 |
|---|---|---|---|
| 1 | Host System | 含 Host S/W、SQ、CQ、SQ Tail / SQ Head、CQ Head / CQ Tail、Arbitrator | §4.4.2、§4.4.3 |
| 2 | UFS Device | 执行命令并返回响应 | §4.4.5 |

**流程步骤（图内编号 1–7，箭头方向已核对）**

| # | 步骤（图内印刷文字） | 执行方 | 方向 / 说明 | 依据 |
|---|---|---|---|---|
| 1 | Host S/W checks SQ availability, puts a command to SQ Tail position, and updates SQ Tail. | Host S/W | Host S/W → SQ（在 SQ Tail 位置写入 entry），随后更新 SQ Tail | §4.4.5 |
| 2 | HCI arbitrates SQs to extract an SQ entry from SQs, and updates SQ Head. | HCI | SQ Head → Arbitrator；HCI 取走 entry 后更新 SQ Head | §4.4.5 |
| 3 | HCI sends Command | HCI → UFS Device | 箭头方向 Host System → UFS Device（向下） | §4.4.5 |
| 4 | UFS Executes Command | UFS Device | 在 UFS Device 内执行 | §4.4.5 |
| 5 | UFS sends Response | UFS Device → Arbitrator | 箭头方向 UFS Device → Host System（向上） | §4.4.5 |
| 6 | HCI checks CQ availability, send a response to target CQ, updates CQ Tail, and generate interrupt to Host SW. | HCI | Arbitrator → CQ（在 CQ Tail 位置写入 CQ entry），更新 CQ Tail，并产生中断通知 Host S/W | §4.4.5 |
| 7 | Host S/W reads CQ Tail to identify the number of CQ entries to be processed, processes CQ Entries, and updates CQ Head. | Host S/W | Host S/W → CQ Head；依 CQ Head 与 CQ Tail 之差确定待处理 entry 数，处理后更新 CQ Head | §4.4.5 |

**指针归属（图内图例：红虚线框 = Managed by Host S/W；黄虚线框 = Managed by HCI）**

| 指针 | 归属（图内图例） | 生产 / 消费角色 | 依据 |
|---|---|---|---|
| SQ Tail | Managed by Host S/W | Host SW 为 SQ 的 producer | §4.4.2 |
| SQ Head | Managed by HCI | Host Controller 为 SQ 的 consumer | §4.4.2 |
| CQ Head | Managed by Host S/W | Host SW 为 CQ 的 consumer | §4.4.3 |
| CQ Tail | Managed by HCI | Host Controller 为 CQ 的 producer | §4.4.3 |



## Figure 7 — Three Possible Command Cases when an Abort Request is Issued

- 图号: Figure 7
- 类型: 框图
- 所属章节: 4.4.1-4.4.6
- 图片: images/fig-7.png
- PDF 页: 25
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | When host software issues an abort request, the command may be in one of following three cases. |



## Figure 8 — Command Abort Flow in MCQ Mode

- 图号: Figure 8
- 类型: 流程图
- 所属章节: 4.4.1-4.4.6
- 图片: images/fig-8.png
- PDF 页: 26
- 人工校对: 已校对（Trae 依正文 §4.4.6 编号步骤核对 2026-09-24）

### 内容

依据说明：节点、判定框与分支箭头方向核对自 `images/fig-8.png`，并与 §4.4.6 正文编号步骤（1、2.A / 2.B / 2.C、3）逐条核对。

**流程节点与分支（自 Driver to Abort Command 起，至恢复取命令止）**

| # | 节点 / 判定（图内印刷文字） | 分支条件 | 动作与流向 | 依据 |
|---|---|---|---|---|
| 1 | `Driver to Abort Command`（起点） | — | 主机驱动发起 abort，流向节点 2 | §4.4.6 |
| 2 | `Driver Requests HW to Stop`（图例 A） | — | 1. SW sets `SQRTCy.STOP` = 1；2. Wait `SQRTSy.STS` = 1（图内印刷为 `SQTRSy.STS`，正文写作 `SQRTSy.STS`）→ HC 停止从 SQ 取命令并置 SQRTSy.STS = 1；流向判定 1 | §4.4.6 步骤 1 |
| 3 | 判定 1：`Command Completed?` | `Yes (Case 1: already completed)` | 跳过 `Done`，直接流向节点 11（恢复） | §4.4.6 步骤 2.A |
| 4 | 判定 1：`Command Completed?` | `No` | 流向判定 2（节点 5） | §4.4.6 步骤 2 |
| 5 | 判定 2：`Command between SQ.Head and Tail?` | `Yes (Case 2: deeply queued)` | `Mark SQE to be skipped`（图例 C）→ `Done`（节点 10） | §4.4.6 步骤 2.B |
| 6 | 判定 2：`Command between SQ.Head and Tail?` | `No (Case 3: currently in execution)` | 流向节点 7 | §4.4.6 步骤 2.C |
| 7 | `QUERY_TASK` / `ABORT_TASK` `To manage command @ device` | 命令已下发设备但尚无响应 | 驱动针对该命令向设备发 Abort task management function；流向节点 8 | §4.4.6 步骤 2.C |
| 8 | `1. HW Clean Up Command @ host` `2. HW posts CQE w/ OCS = ABORTED`（图例 B） | 收到 TM 响应（非 `task not found`） | 驱动置 `SQRTCy.ICU` = 1 清理 HW 资源，HC 向 CQ 投递 OCS = ABORTED；→ `Done`（节点 10） | §4.4.6 步骤 2.C |
| 9 | 分支：`Task not found` | 驱动收到 TM 响应为 `task not found` | 旁路 `Done`，直接流向节点 11（恢复） | §4.4.6 步骤 2.C |
| 10 | `Done` | Case 2 / Case 3 的清理完成 | 流向节点 11（恢复） | §4.4.6 步骤 2 |
| 11 | 恢复：`1. SW sets SQRTCy.STOP = 0`、`2. Wait SQRTSy.STS = 0`、`HW processes SQx and skips marked SQE`（图例 A） | Case 1 直达 / 经 `Done` 汇合 / 经 `Task not found` 返回 | 终点：SW 置 SQRTCy.STOP = 0，HC 置 SQRTSy.STS = 0 后恢复从 SQ 取命令 | §4.4.6 步骤 3 |

图例（依 Figure 8 图内标注）：A) `SQRTCy.STOP` & `SQRTSy.STS`（节点 2 与节点 11 的 STOP / STS 握手）；B) HW Clean Up interface for case 3, entry N, N+1（节点 8）；C) Nullify SQ Entry for case 2, Entry N+2（节点 5）。



## Figure 9 — – x-CRYPTOCFG Array Entry Layout

- 图号: Figure 9
- 类型: 结构图
- 所属章节: 5.8.1-5.8.3
- 图片: images/fig-9.png
- PDF 页: 61
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 5.8.3 |
| 2 | x-CRYPTOCFG – Crypto Configuration X (cont’d) |
| 3 | 8 7 |
| 4 | DW0 |
| 5 | DW1 |
| 6 | DW2 |
| 7 | CRYPTOKEY [511:0] |
| 8 | … |
| 9 | DW15 |
| 10 | CFG |
| 11 | Reserved |
| 12 | CAPIDX |
| 13 | DUSIZE |
| 14 | DW16 |
| 15 | E |
| 16 | VSB[15:0] |
| 17 | Reserved |
| 18 | DW17 |
| 19 | Reserved for MultiHost |
| 20 | DW18 |
| 21 | DW19 |
| 22 | DW20 |
| 23 | Reserved |
| 24 | … |
| 25 | DW31 |



## Figure 10 — UTP Transfer Request Descriptor

- 图号: Figure 10
- 类型: 结构图
- 所属章节: 6.1.1
- 图片: images/fig-10.png
- PDF 页: 79
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | DW |
| 2 | Command |
| 3 | C |
| 4 | R DD |
| 5 | I |
| 6 | Reserved |
| 7 | Total EHS Length |
| 8 | Crypto Config. Index (CCI) |
| 9 | Type |
| 10 | E |
| 11 | DW |
| 12 | Data Unit Number Lower 32 bits (DUNL) |
| 13 | DW |
| 14 | Last DATA Byte Count (LDBC) |
| 15 | Common Data Size (CDS) |
| 16 | Overall Command Status |
| 17 | DW |
| 18 | Data Unit Number Upper 32 bits (DUNU) |
| 19 | DW |
| 20 | UTP Command Descriptor Base Address |
| 21 | Reserved |
| 22 | DW |
| 23 | UTP Command Descriptor Base Address Upper 32 bits |
| 24 | DW |
| 25 | Response UPIU Offset |
| 26 | Response UPIU Length |
| 27 | DW |
| 28 | PRDT Offset |
| 29 | PRDT Length |



## Figure 11 — UTP Command Descriptor (UCD)

- 图号: Figure 11
- 类型: 结构图
- 所属章节: 6.1.2
- 图片: images/fig-11.png
- PDF 页: 84
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Transfer Request |
| 2 | (SCSI Command, Native UFS command and Device Management) |
| 3 | RUO |
| 4 | Transfer Response |
| 5 | PRDTO |
| 6 | Physical Region Description Table (optional) |



## Figure 12 — Data Structure for Physical Region Description Table (4DW format)

- 图号: Figure 12
- 类型: 结构图
- 所属章节: 6.1.2
- 图片: images/fig-12.png
- PDF 页: 85
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 4DW format: When 2DWPRDTEN = 0, 4DW format is used. |
| 2 | 2DW format: When 2DWPRDTEN = 1, 2DW format is used. |
| 3 | DW0 |
| 4 | Data Base Address |
| 5 | 0 0 |
| 6 | DW1 |
| 7 | Data Base Address Upper 32-bits |
| 8 | DW2 |
| 9 | Reserved |
| 10 | DW3 |
| 11 | Reserved |
| 12 | Data Byte Count |
| 13 | 1 1 |



## Figure 13 — Data Structure for Physical Region Description Table (2DW Format)

- 图号: Figure 13
- 类型: 结构图
- 所属章节: 6.1.2
- 图片: images/fig-13.png
- PDF 页: 85
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-13.png` 后补写。



## Figure 14 — Completion Queue Entry

- 图号: Figure 14
- 类型: 结构图
- 所属章节: 6.2.2
- 图片: images/fig-14.png
- PDF 页: 87
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10 |
| 2 | 9 8 7 6 5 4 3 2 1 0 |
| 3 | Submission |
| 4 | UTP Command Descriptor Base Address |
| 5 | DW0 |
| 6 | R R |
| 7 | Queue ID |
| 8 | UTP Command Descriptor Base Address Upper 32 bits |
| 9 | DW1 |
| 10 | Response UPIU Offset |
| 11 | Response UPIU Length |
| 12 | DW2 |
| 13 | PRDT Offset |
| 14 | PRDT Length |
| 15 | DW3 |
| 16 | Reserved |
| 17 | Extended Error Code |
| 18 | Overall Status |
| 19 | DW4 |
| 20 | Reserved |
| 21 | EXT_IID |
| 22 | IID |
| 23 | LUN |
| 24 | Task Tag |
| 25 | DW5 |
| 26 | Reserved |
| 27 | DW6 |
| 28 | Reserved |
| 29 | DW7 |



## Figure 15 — UTP Task Management Request Descriptor.

- 图号: Figure 15
- 类型: 结构图
- 所属章节: 6.3.1
- 图片: images/fig-15.png
- PDF 页: 89
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host controller acts as a pass through for UTP Task Management. The format of the UTMRD is defined as |
| 2 | in Figure 15. |
| 3 | DW0 |
| 4 | Reserved |
| 5 | I |
| 6 | Reserved |
| 7 | DW1 |
| 8 | Reserved |
| 9 | DW2 |
| 10 | Reserved |
| 11 | Overall Command Status |
| 12 | DW3 |
| 13 | Reserved |
| 14 | DW4 |
| 15 | DW5 |
| 16 | DW6 |
| 17 | DW7 |
| 18 | Task Management Request UPIU |
| 19 | DW8 |
| 20 | DW9 |
| 21 | DW10 |
| 22 | DW11 |
| 23 | DW12 |
| 24 | DW13 |
| 25 | DW14 |
| 26 | DW15 |
| 27 | Task Management Response UPIU |
| 28 | DW16 |
| 29 | DW17 |
| 30 | DW18 |
| 31 | DW19 |



## Figure 16 — AES128-XTS Key Layout

- 图号: Figure 16
- 类型: 结构图
- 所属章节: 6.4.1
- 图片: images/fig-16.png
- PDF 页: 91
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | in any key size mode. The key material organizations for AES128-XTS, AES192-XTS, and AES256-XTS |
| 2 | are shown in Figure 16, Figure 17, and Figure 18, respectively. |
| 3 | 8 7 |
| 4 | DW0 |
| 5 | DW1 |
| 6 | KEY1 (128b) |
| 7 | DW2 |
| 8 | DW3 |
| 9 | DW4 |
| 10 | DW5 |
| 11 | Unused (128b) |
| 12 | DW6 |
| 13 | DW7 |
| 14 | DW8 |
| 15 | DW9 |
| 16 | KEY2 (128b) |
| 17 | DW10 |
| 18 | DW11 |
| 19 | DW12 |
| 20 | DW13 |
| 21 | Unused (128b) |
| 22 | DW14 |
| 23 | DW15 |



## Figure 17 — AES192-XTS Key Layout

- 图号: Figure 17
- 类型: 结构图
- 所属章节: 6.4.1
- 图片: images/fig-17.png
- PDF 页: 92
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 6.4.1 |
| 2 | AES-XTS (cont’d) |
| 3 | DW0 |
| 4 | DW1 |
| 5 | DW2 |
| 6 | KEY1 (192b) |
| 7 | DW3 |
| 8 | DW4 |
| 9 | DW5 |
| 10 | DW6 |
| 11 | Unused (64b) |
| 12 | DW7 |
| 13 | DW8 |
| 14 | DW9 |
| 15 | DW10 |
| 16 | KEY2 (192b) |
| 17 | DW11 |
| 18 | DW12 |
| 19 | DW13 |
| 20 | DW14 |
| 21 | Unused (64b) |
| 22 | DW15 |



## Figure 18 — AES256-XTS Key Layout

- 图号: Figure 18
- 类型: 结构图
- 所属章节: 6.4.1
- 图片: images/fig-18.png
- PDF 页: 92
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Figure 17 — AES192-XTS Key Layout |
| 2 | 8 7 |
| 3 | DW0 |
| 4 | DW1 |
| 5 | DW2 |
| 6 | DW3 |
| 7 | KEY1 (256b) |
| 8 | DW4 |
| 9 | DW5 |
| 10 | DW6 |
| 11 | DW7 |
| 12 | DW8 |
| 13 | DW9 |
| 14 | DW10 |
| 15 | DW11 |
| 16 | KEY2 (256b) |
| 17 | DW12 |
| 18 | DW13 |
| 19 | DW14 |
| 20 | DW15 |



## Figure 19 — AES128-CBC Key Layout

- 图号: Figure 19
- 类型: 结构图
- 所属章节: 6.4.2-6.4.3
- 图片: images/fig-19.png
- PDF 页: 93
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 127 of key K are used as the AES key (as shown in Figure 19). For 256-bit AES-CBC, bits 0 through 255 |
| 2 | of K are used as the AES key (as shown in Figure 20). The unused bits are ignored. |
| 3 | 8 7 |
| 4 | DW0 |
| 5 | DW1 |
| 6 | AES Key (128b) |
| 7 | DW2 |
| 8 | DW3 |
| 9 | DW4 |
| 10 | DW5 |
| 11 | DW6 |
| 12 | DW7 |
| 13 | DW8 |
| 14 | DW9 |
| 15 | Unused (384b) |
| 16 | DW10 |
| 17 | DW11 |
| 18 | DW12 |
| 19 | DW13 |
| 20 | DW14 |
| 21 | DW15 |



## Figure 20 — AES256-CBC Key Layout

- 图号: Figure 20
- 类型: 结构图
- 所属章节: 6.4.2-6.4.3
- 图片: images/fig-20.png
- PDF 页: 93
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | DW11 |
| 2 | DW12 |
| 3 | DW13 |
| 4 | DW14 |
| 5 | DW15 |
| 6 | Figure 19 — AES128-CBC Key Layout |
| 7 | 8 7 |
| 8 | DW0 |
| 9 | DW1 |
| 10 | DW2 |
| 11 | DW3 |
| 12 | AES Key (256b) |
| 13 | DW4 |
| 14 | DW5 |
| 15 | DW6 |
| 16 | DW7 |
| 17 | DW8 |
| 18 | DW9 |
| 19 | DW10 |
| 20 | DW11 |
| 21 | Unused (256b) |
| 22 | DW12 |
| 23 | DW13 |
| 24 | DW14 |
| 25 | DW15 |



## Figure 21 — AES128-ECB Key Layout

- 图号: Figure 21
- 类型: 结构图
- 所属章节: 6.4.2-6.4.3
- 图片: images/fig-21.png
- PDF 页: 94
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | sizes defined for the AES block cipher. The key material organizations for AES128-ECB and AES256- |
| 2 | ECB are shown in Figure 21 and Figure 22, respectively. |
| 3 | 8 7 |
| 4 | DW0 |
| 5 | DW1 |
| 6 | AES Key (128b) |
| 7 | DW2 |
| 8 | DW3 |
| 9 | DW4 |
| 10 | DW5 |
| 11 | DW6 |
| 12 | DW7 |
| 13 | DW8 |
| 14 | DW9 |
| 15 | Unused (384b) |
| 16 | DW10 |
| 17 | DW11 |
| 18 | DW12 |
| 19 | DW13 |
| 20 | DW14 |
| 21 | DW15 |



## Figure 22 — AES256-ECB Key Layout

- 图号: Figure 22
- 类型: 结构图
- 所属章节: 6.4.2-6.4.3
- 图片: images/fig-22.png
- PDF 页: 94
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | sizes defined for the AES block cipher. The key material organizations for AES128-ECB and AES256- |
| 2 | ECB are shown in Figure 21 and Figure 22, respectively. |
| 3 | 8 7 |
| 4 | DW0 |
| 5 | DW1 |
| 6 | AES Key (128b) |
| 7 | DW2 |
| 8 | DW3 |
| 9 | DW4 |
| 10 | DW5 |
| 11 | DW6 |
| 12 | DW7 |
| 13 | DW8 |
| 14 | DW9 |
| 15 | Unused (384b) |
| 16 | DW10 |
| 17 | DW11 |
| 18 | DW12 |
| 19 | DW13 |
| 20 | DW14 |
| 21 | DW15 |
| 22 | Figure 21 — AES128-ECB Key Layout |
| 23 | 8 7 |
| 24 | DW0 |
| 25 | DW1 |
| 26 | DW2 |
| 27 | DW3 |
| 28 | AES Key (256b) |
| 29 | DW4 |
| 30 | DW5 |
| 31 | DW6 |
| 32 | DW7 |
| 33 | DW8 |
| 34 | DW9 |
| 35 | DW10 |
| 36 | DW11 |
| 37 | Unused (256b) |
| 38 | DW12 |
| 39 | DW13 |
| 40 | DW14 |
| 41 | DW15 |



## Figure 23 — Host Controller Link Startup Sequence

- 图号: Figure 23
- 类型: 时序图
- 所属章节: 7.1.1-7.1.3
- 图片: images/fig-23.png
- PDF 页: 97
- 人工校对: 已校对（Trae 依正文 §7.1.1 编号步骤核对 2026-09-24）

### 内容

依据说明：消息顺序与 §7.1.1 正文编号步骤（1)–19)）逐条核对；`opt` 分组与箭头方向核对自 `images/fig-23.png`。

**参与方（时序图 4 条 lifeline，自左至右）**

| # | 参与方 | 说明 | 依据 |
|---|---|---|---|
| 1 | `System` | 主机软件侧，发起 HCE 写入、UIC CMD 与寄存器读取 | §7.1.1 |
| 2 | `UFSHC` | UFS Host Controller | §7.1.1 |
| 3 | `UIC` | UFS InterConnect Layer | §7.1.1 |
| 4 | `UFS Device` | 挂载的 UFS 设备 | §7.1.1 |

**消息序列表（自上而下即时序先后）**

| # | 发送方 → 接收方 | 消息 / 动作 | 说明 | 依据 |
|---|---|---|---|---|
| 1 | System → UFSHC | `RST_n = 0` | 断言复位 | §7.1.1 |
| 2 | System → UFS Device | `RST_n = 0` | 复位同时送达 UFS Device（跨越 UIC lifeline 的长箭头） | §7.1.1 |
| 3 | System → UFS Device | `RST_n = 1` | 释放复位；UFS Device lifeline 上以 `hRSTW` 双向标注 RST_n=0 → 1 的间隔 | §7.1.1 |
| 4 | System → UFSHC | `Write HCE=1` | 使能 host controller，触发本地 UIC 层的自主基本初始化 | §7.1.1 步骤 2) |
| 5 | UFSHC → UIC | `DME_RESET.req` | 基本初始化序列的第一步 | §7.1.1 步骤 2) |
| 6 | UIC → UFSHC | `DME_RESET.cnf_L` | | §7.1.1 步骤 2) |
| 7 | UFSHC → UIC | `DME_ENABLE.req` | 基本初始化序列的第二步 | §7.1.1 步骤 2) |
| 8 | UIC → UFSHC | `DME_ENABLE.cnf_L` | | §7.1.1 步骤 2) |
| 9 | UFSHC → UIC | `DME_SET.req` | `opt` 分组，图内标注 `Optional (Implementation specific)` | §7.1.1 步骤 2) |
| 10 | UIC → UFSHC | `DME_SET.cnf_L` | 同 `opt` 分组 | §7.1.1 步骤 2) |
| 11 | System → UFSHC | `Read HCE=1` | 轮询直到 HCE 读为 1，表示基本初始化完成 | §7.1.1 步骤 3) |
| 12 | System → UFSHC | `UIC CMD (DME_SET)` | `opt` 分组，用于提供配置灵活性 | §7.1.1 步骤 4) |
| 13 | UFSHC → UIC | `DME_SET.req` | 同 `opt` 分组 | §7.1.1 步骤 4) |
| 14 | UIC → UFSHC | `DME_SET.cnf_L` | 图内标注 `Optional` | §7.1.1 步骤 4) |
| 15 | System → UFSHC | `Read IS.UCCS=1` | 以软件轮询方式检查 UIC 命令完成状态 | §7.1.1 步骤 5)、§7.1.2 |
| 16 | System → UFSHC | `UIC CMD (DME_LINKSTARTUP)` | 启动 link startup 流程 | §7.1.1 步骤 6) |
| 17 | UFSHC → UIC | `DME_LINKSTARTUP.req` | | §7.1.1 步骤 6) |
| 18 | UIC → UFS Device | `DME_LINKSTARTUP.req` | 经 UIC 转发至 UFS Device | §7.1.1 步骤 6) |
| 19 | UFS Device → UIC | `DME_LINKSTARTUP.cnf_L` | | §7.1.1 步骤 7) |
| 20 | UIC → UFSHC | `DME_LINKSTARTUP.cnf_L` | | §7.1.1 步骤 7) |
| 21 | System → UFSHC | `Read IS.UCCS=1` | 命令完成置 IS.UCCS，若 IE.UCCE=1 则同时产生中断 | §7.1.1 步骤 7) |
| 22 | System → UFSHC | `Read HCS.DP=1`（仅 success 情形） | 仅当 GenericErrorCode = SUCCESS；图内标注 only in case of success | §7.1.1 步骤 8) |



## Figure 24 — UIC Power Mode Change

- 图号: Figure 24
- 类型: 框图
- 所属章节: 7.4
- 图片: images/fig-24.png
- PDF 页: 107
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-24.png` 后补写。



## Figure 25 — Command Processing Order

- 图号: Figure 25
- 类型: 框图
- 所属章节: 7.5.1-7.5.3
- 图片: images/fig-25.png
- PDF 页: 109
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | UIC Command, TM Request, |
| 2 | or Transfer Request pending |
| 3 | Yes |
| 4 | UIC Command |
| 5 | No |
| 6 | Dispatch |
| 7 | UIC Command |
| 8 | Yes |
| 9 | Select TM Request(s) |
| 10 | TM Request UPIU |
| 11 | with oldest timestamp |
| 12 | No => |
| 13 | Transfer Request |
| 14 | No |
| 15 | More than one TM Request? |
| 16 | Yes |
| 17 | Select TM Request |
| 18 | with lowest list index |
| 19 | Select Transfer Request(s) |
| 20 | with oldest timestamp |
| 21 | No |
| 22 | More than one Request? |
| 23 | Yes |
| 24 | Select Transfer Request |
| 25 | with lowest list index |
| 26 | Dispatch |
| 27 | Request UPIU |



## Figure 26 — Byte Order for Data Unit Processing in Cryptographic Operations

- 图号: Figure 26
- 类型: 框图
- 所属章节: 7.5.1-7.5.3
- 图片: images/fig-26.png
- PDF 页: 109
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-26.png` 后补写。



## Figure 27 — AES-XTS Encryption

- 图号: Figure 27
- 类型: 框图
- 所属章节: 9.1.1-9.1.3
- 图片: images/fig-27.png
- PDF 页: 115
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Pj |
| 2 | aj |
| 3 | Key2 |
| 4 | AES-Enc |
| 5 | i |
| 6 | Key1 |
| 7 | AES-Enc/ |
| 8 | AES-Dec |
| 9 | Cj |



## Figure 28 — Microsoft BitlockerTM AES-CBC Encryption

- 图号: Figure 28
- 类型: 框图
- 所属章节: 9.2.1-9.2.6
- 图片: images/fig-28.png
- PDF 页: 117
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Plaintext |
| 2 | K |
| 3 | K |
| 4 | AES-CBC |
| 5 | IV |
| 6 | O |
| 7 | Derivation |
| 8 | Cyphertext |



## Figure 29 — IV Derivation from Sector Offset

- 图号: Figure 29
- 类型: 框图
- 所属章节: 9.2.1-9.2.6
- 图片: images/fig-29.png
- PDF 页: 118
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | result of this encryption is the IV for the sector. |
| 2 | 64 63 |
| 3 | 0000h |
| 4 | Sector Offset |



## Figure 30 — AES-ECB Encryption

- 图号: Figure 30
- 类型: 框图
- 所属章节: 9.3.1
- 图片: images/fig-30.png
- PDF 页: 118
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Key |
| 2 | AES-ENC / |
| 3 | Cipher |
| 4 | AES-DEC |



## Figure 31 — ESSIV-AES-CBC Encryption

- 图号: Figure 31
- 类型: 框图
- 所属章节: 9.4.5
- 图片: images/fig-31.png
- PDF 页: 119
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | AES-CBC and the computed IV. |
| 2 | Plaintext |
| 3 | K |
| 4 | K |
| 5 | SHA256 |
| 6 | AES-CBC |
| 7 | IV |
| 8 | SN |
| 9 | AES |
| 10 | Cyphertext |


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
