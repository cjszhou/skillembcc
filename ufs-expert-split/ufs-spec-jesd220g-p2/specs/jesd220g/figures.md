# JESD220G — 图表结构化描述（分片 2/3：ufs-spec-jesd220g-p2）

> 拆分说明：本文件仅包含本分片所含图片对应的图表描述（20/100 张）；其他图表位于同规范的其他分片 Skill。

本文件把 PDF 中的图（矢量图/位图）转成可检索的结构化文本。图片本身对文本检索不可见，
状态机、时序图、流程图里的知识只有落到这里才进入语料。

**生成方式**：每条描述由「图题 + 图框内的印刷文字（PDF 文本层按阅读顺序提取）+ 所属章节」
程序化合成。图内文字是逐字转录、无损的；但**箭头方向、分支条件、时序先后无法从文本层
取得**，因此每条都标注 `未校对`，其转换/流向语义在 `ufs-support-expert` 中只会作为
【推断】/【待确认】输出，除非正文有对应的状态转换表或时序表印证（有表以表为准）。


## Figure 12.5 — Authentication Key Programming Flow

- 图号: Figure 12.5
- 类型: 流程图
- 所属章节: 12.4.7.3
- 图片: images/fig-12-5.png
- PDF 页: 326
- 人工校对: 已校对（Trae 依正文 §12.4.7.3.1 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host - UCS` | `Host - UTP` | `Device`

消息序列（已依正文校正，2026-09-24）: 见下表。本流程由三个阶段组成：Authentication key programming request（Req./Resp. = 0001h）→ Result read request（0005h）→ Result read response（0100h）；箭头方向已视读确认（COMMAND UPIU / DATA OUT UPIU 右向，READY TO TRANSFER UPIU / DATA IN UPIU / RESPONSE UPIU 左向，`RESPONSE` 为虚线）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 阶段1-1 | Host - UCS → Host - UTP | `Authentication key programming request`（`SECURITY PROTOCOL OUT`；SECURITY PROTOCOL = ECh，SECURITY PROTOCOL SPECIFIC = RPMB region） | §12.4.7.3.1 |
| 2 | 阶段1-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h；Expected Data Transfer Length = 512，INC_512 = 0b） | §12.4.7.3.1、Table 12.21 |
| 3 | 阶段1-3 | Device → Host - UTP | `READY TO TRANSFER UPIU`（Expected Data Transfer Length = 512 时 Data Buffer Offset = 0、Data Transfer Count = 512） | §12.4.7.1 |
| 4 | 阶段1-4 | Host - UTP → Device | `DATA OUT UPIU`（RPMB data frame：Req./Resp. = 0001h、`MAC / Key` = Key、Data = Key，其余字段 0） | §12.4.7.3.1 |
| 5 | 阶段1-5 | Device → Host - UTP | `RESPONSE UPIU`（编程完成时返回 GOOD status） | §12.4.7.3.1 |
| 6 | 阶段1-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线，回送 SCSI 状态） | §12.4.7.3.1 |
| 7 | 阶段2-1 | Host - UCS → Host - UTP | `Result read request`（`SECURITY PROTOCOL OUT`） | §12.4.7.3.1 |
| 8 | 阶段2-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h） | §12.4.7.3.1 |
| 9 | 阶段2-3 | Device → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 10 | 阶段2-4 | Host - UTP → Device | `DATA OUT UPIU`（RPMB data frame：Req./Resp. = 0005h，其余字段全 0） | §12.4.7.3.1 |
| 11 | 阶段2-5 | Device → Host - UTP | `RESPONSE UPIU`（操作结果可读取时返回 GOOD status） | §12.4.7.3.1 |
| 12 | 阶段2-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.1 |
| 13 | 阶段3-1 | Host - UCS → Host - UTP | `Result read response`（`SECURITY PROTOCOL IN`） | §12.4.7.3.1 |
| 14 | 阶段3-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = A2h） | §12.4.7.3.1、Table 12.22 |
| 15 | 阶段3-3 | Device → Host - UTP | `DATA IN UPIU`（RPMB data frame：Req./Resp. = 0100h、Write counter = 0000 0000h、Result = Result code、MAC / Key = 0...00h） | §12.4.7.3.1 |
| 16 | 阶段3-4 | Device → Host - UTP | `RESPONSE UPIU` | §12.4.7.3.1 |
| 17 | 阶段3-5 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.1 |

结果码: 编程失败 → `Write failure`（0005h）；其它错误 → `General failure`（0001h）；未编程前访问 RPMB data area → Result = `Authentication Key not yet programmed`（0007h）（§12.4.7.3.1）

备注:
- 图中阶段 1、2 只有一次 READY TO TRANSFER / DATA OUT UPIU（无 `Loop`），因 Authentication Key programming request 与 Result read request 均为单帧 512 字节消息（Table 12.21）。
- 与配对图 Figure 12.15（Advanced RPMB Mode）的差异：Advanced 模式下 Request/Response Message Type、Nonce、Write Counter、Address/LUN、Block Count、Result、Key 全部封装在 COMMAND UPIU / RESPONSE UPIU 的 EHS field 中，整条流程只有一条 CMD UPIU（SPO，TRANSFER LENGTH = 0）与一条 Response UPIU，没有 READY TO TRANSFER / DATA OUT / DATA IN UPIU，也没有独立的 Result read request 阶段。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图（UPIU 交换），依约束未改类型字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host - UCS |
| 2 | Host - UTP |
| 3 | Device |
| 4 | Authentication Key |
| 5 | Programming Request |
| 6 | Authentication key |
| 7 | programming request |
| 8 | Offset |
| 9 | Field Name |
| 10 | Value |
| 11 | 0 :195 |
| 12 | Stuff bytes |
| 13 | 0...00h |
| 14 | SECURITY PROTOCOL OUT |
| 15 | COMMAND UPIU |
| 16 | 196:227 |
| 17 | MAC / Key |
| 18 | Key |
| 19 | 228:483 |
| 20 | Data |
| 21 | 0...00h |
| 22 | READY TO TRANSFER UPIU |
| 23 | 484:499 |
| 24 | Nonce |
| 25 | 0...00h |
| 26 | DATA OUT UPIU |
| 27 | 500:503 |
| 28 | Write counter |
| 29 | 0...00h |
| 30 | 504:505 |
| 31 | Address |
| 32 | 0000h |
| 33 | 506:507 |
| 34 | Block Count |
| 35 | 0000h |
| 36 | RESPONSE |
| 37 | 508:509 |
| 38 | Result |
| 39 | 0000h |
| 40 | RESPONSE UPIU |
| 41 | 510:511 |
| 42 | Req./Resp. |
| 43 | 0001h |
| 44 | Result Read Request |
| 45 | Result read request |
| 46 | Offset |
| 47 | Field Name |
| 48 | Value |
| 49 | SECURITY PROTOCOL OUT |
| 50 | COMMAND UPIU |
| 51 | 0 :195 |
| 52 | Stuff bytes |
| 53 | 0...00h |
| 54 | 196:227 |
| 55 | MAC / Key |
| 56 | 0...00h |
| 57 | READY TO TRANSFER UPIU |
| 58 | 228:483 |
| 59 | Data |
| 60 | 0...00h |
| 61 | 484:499 |
| 62 | Nonce |
| 63 | 0...00h |
| 64 | DATA OUT UPIU |
| 65 | 500:503 |
| 66 | Write counter |
| 67 | 0...00h |
| 68 | 504:505 |
| 69 | Address |
| 70 | 0000h |
| 71 | 506:507 |
| 72 | Block Count |
| 73 | 0000h |
| 74 | RESPONSE |
| 75 | RESPONSE UPIU |
| 76 | 508:509 |
| 77 | Result |
| 78 | 0000h |
| 79 | 510:511 |
| 80 | Req./Resp. |
| 81 | 0005h |
| 82 | Result read response |
| 83 | Result Read Response |
| 84 | SECURITY PROTOCOL IN |
| 85 | COMMAND UPIU |
| 86 | Offset |
| 87 | Field Name |
| 88 | Value |
| 89 | 0 :195 |
| 90 | Stuff bytes |
| 91 | 0...00h |
| 92 | DATA IN UPIU |
| 93 | 196:227 |
| 94 | MAC / Key |
| 95 | 0...00h |
| 96 | 228:483 |
| 97 | Data |
| 98 | 0...00h |
| 99 | 484:499 |
| 100 | Nonce |
| 101 | 0...00h |
| 102 | RESPONSE |
| 103 | RESPONSE UPIU |
| 104 | 500:503 |
| 105 | Write counter |
| 106 | 0000 0000h |
| 107 | 504:505 |
| 108 | Address |
| 109 | 0000h |
| 110 | 506:507 |
| 111 | Block Count |
| 112 | 0000h |
| 113 | 508:509 |
| 114 | Result |
| 115 | Result code |
| 116 | 510:511 |
| 117 | Req./Resp. |
| 118 | 0100h |



## Figure 12.6 — Read Counter Value Flow

- 图号: Figure 12.6
- 类型: 流程图
- 所属章节: 12.4.7.3
- 图片: images/fig-12-6.png
- PDF 页: 327
- 人工校对: 已校对（Trae 依正文 §12.4.7.3.2 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host - UCS` | `Host - UTP` | `Device`

消息序列（已依正文校正，2026-09-24）: 见下表。本流程由两个阶段组成：Write Counter read request（Req./Resp. = 0002h）→ Write Counter read response（0200h）；箭头方向已视读确认。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 阶段1-1 | Host - UCS → Host - UTP | `Write Counter read request`（`SECURITY PROTOCOL OUT`；SECURITY PROTOCOL = ECh，SECURITY PROTOCOL SPECIFIC = RPMB region） | §12.4.7.3.2 |
| 2 | 阶段1-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h；Expected Data Transfer Length = 512） | §12.4.7.3.2、Table 12.21 |
| 3 | 阶段1-3 | Device → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 4 | 阶段1-4 | Host - UTP → Device | `DATA OUT UPIU`（RPMB data frame：Req./Resp. = 0002h、Nonce = `Nonce from the host`，MAC / Key、Data、Write counter、Address、Block Count、Result 均为 0） | §12.4.7.3.2 |
| 5 | 阶段1-5 | Device → Host - UTP | `RESPONSE UPIU`（收到 GOOD status 后才进入阶段 2） | §12.4.7.3.2 |
| 6 | 阶段1-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.2 |
| 7 | 阶段2-1 | Host - UCS → Host - UTP | `Write Counter read response`（`SECURITY PROTOCOL IN`） | §12.4.7.3.2 |
| 8 | 阶段2-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = A2h；Expected Data Transfer Length = 512） | §12.4.7.3.2、Table 12.22 |
| 9 | 阶段2-3 | Device → Host - UTP | `DATA IN UPIU`（RPMB data frame：Req./Resp. = 0200h、MAC / Key = `MAC from the device`、Nonce = `Copy of the Nonce`、Write counter = `Counter Value`、Result = Result code） | §12.4.7.3.2 |
| 10 | 阶段2-4 | Device → Host - UTP | `RESPONSE UPIU` | §12.4.7.3.2 |
| 11 | 阶段2-5 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.2 |

结果码: 读计数失败 → `Read failure`（0006h/0086h）；其它错误 → `General failure`（0001h/0081h）；counter 已过期时返回 Result 的 bit 7 置 1（§12.4.7.3.2）

备注:
- 图中两个阶段均无 `Loop`（单帧 512 字节消息，Table 12.21/12.22）。
- 与配对图 Figure 12.16（Advanced RPMB Mode）的差异：Advanced 模式下 Write Counter 读只用一条 SECURITY PROTOCOL IN（A2h，ALLOCATION LENGTH = 0），Request（0002h，含 Nonce from the host）与 Response（0200h，含 Copy of the Nonce、Counter Value、MAC from the Device、Result Code）都在 EHS field 中传递，没有 READY TO TRANSFER / DATA OUT / DATA IN UPIU，也没有独立的 SPO 请求阶段（Table 12.22：Write Counter read response 的 Adv. RPMB 值为 0）。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host - UCS |
| 2 | Host - UTP |
| 3 | Device |
| 4 | Write Counter |
| 5 | read request |
| 6 | Write Counter Read Request |
| 7 | Offset |
| 8 | Field Name |
| 9 | Value |
| 10 | SECURITY PROTOCOL OUT |
| 11 | COMMAND UPIU |
| 12 | 0 :195 |
| 13 | Stuff bytes |
| 14 | 0...00h |
| 15 | 196:227 |
| 16 | MAC / Key |
| 17 | 0...00h |
| 18 | READY TO TRANSFER UPIU |
| 19 | 228:483 |
| 20 | Data |
| 21 | 0...00h |
| 22 | DATA OUT UPIU |
| 23 | Nonce from |
| 24 | 484:499 |
| 25 | Nonce |
| 26 | the host |
| 27 | 500:503 |
| 28 | Write counter |
| 29 | 0...00h |
| 30 | 504:505 |
| 31 | Address |
| 32 | 0000h |
| 33 | RESPONSE |
| 34 | RESPONSE UPIU |
| 35 | 506:507 |
| 36 | Block Count |
| 37 | 0000h |
| 38 | 508:509 |
| 39 | Result |
| 40 | 0000h |
| 41 | 510:511 |
| 42 | Req./Resp. |
| 43 | 0002h |
| 44 | Write Counter |
| 45 | Write Counter Read Response |
| 46 | read response |
| 47 | Offset |
| 48 | Field Name |
| 49 | Value |
| 50 | 0...00h |
| 51 | 0 :195 |
| 52 | Stuff bytes |
| 53 | SECURITY PROTOCOL IN |
| 54 | COMMAND UPIU |
| 55 | MAC from |
| 56 | 196:227 |
| 57 | MAC / Key |
| 58 | the device |
| 59 | DATA IN UPIU |
| 60 | 228:483 |
| 61 | Data |
| 62 | 0...00h |
| 63 | Copy of the |
| 64 | 484:499 |
| 65 | Nonce |
| 66 | Nonce |
| 67 | Counter |
| 68 | RESPONSE |
| 69 | RESPONSE UPIU |
| 70 | 500:503 |
| 71 | Write counter |
| 72 | Value |
| 73 | 504:505 |
| 74 | Address |
| 75 | 0000h |
| 76 | 506:507 |
| 77 | Block Count |
| 78 | 0000h |
| 79 | 508:509 |
| 80 | Result |
| 81 | Result code |
| 82 | 510:511 |
| 83 | Req./Resp. |
| 84 | 0200h |



## Figure 12.7 — Authenticated Data Write Flow

- 图号: Figure 12.7
- 类型: 流程图
- 所属章节: 12.4.7.3
- 图片: images/fig-12-7.png
- PDF 页: 330
- 人工校对: 已校对（Trae 依正文 §12.4.7.3.3 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host - UCS` | `Host - UTP` | `Device`

消息序列（已依正文校正，2026-09-24）: 见下表。本流程由三个阶段组成：Authenticated Data Write Request（Req./Resp. = 0003h，请求阶段带 `Loop`）→ Result read request（0005h）→ Result read response（0300h）；箭头方向已视读确认。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 阶段1-1 | Host - UCS → Host - UTP | `Authenticated data write request`（`SECURITY PROTOCOL OUT`；SECURITY PROTOCOL = ECh，SECURITY PROTOCOL SPECIFIC = RPMB region） | §12.4.7.3.3 |
| 2 | 阶段1-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h；Expected Data Transfer Length = 512 × Block Count） | §12.4.7.3.3、Table 12.21 |
| 3 | 阶段1-3 | Device → Host - UTP | `READY TO TRANSFER UPIU`（`Loop`：一次或多次，单次请求字节数不超过 bMaxDataOutSize） | §12.4.7.1 |
| 4 | 阶段1-4 | Host - UTP → Device | `DATA OUT UPIU`（每个 RPMB message data frame：Req./Resp. = 0003h、MAC / Key = `MAC from the host`、Data = Data、Nonce = `Nonce from the Host`、Write counter = `Current Counter value`、Address = Address、Block Count = `Number of 256B blocks`、Result = 0000h） | §12.4.7.3.3 |
| 5 | 阶段1-5 | Device → Host - UTP | `RESPONSE UPIU`（GOOD status；无论写成功与否都可返回 GOOD） | §12.4.7.3.3 |
| 6 | 阶段1-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.3 |
| 7 | 阶段2-1 | Host - UCS → Host - UTP | `Result read request`（`SECURITY PROTOCOL OUT`；RPMB data frame 仅 Req./Resp. = 0005h，其余全 0） | §12.4.7.3.3 |
| 8 | 阶段2-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h） | §12.4.7.3.3 |
| 9 | 阶段2-3 | Device → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 10 | 阶段2-4 | Host - UTP → Device | `DATA OUT UPIU`（Req./Resp. = 0005h） | §12.4.7.3.3 |
| 11 | 阶段2-5 | Device → Host - UTP | `RESPONSE UPIU`（结果可读取时返回 GOOD status） | §12.4.7.3.3 |
| 12 | 阶段2-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.3 |
| 13 | 阶段3-1 | Host - UCS → Host - UTP | `Result read response`（`SECURITY PROTOCOL IN`） | §12.4.7.3.3 |
| 14 | 阶段3-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = A2h） | §12.4.7.3.3、Table 12.22 |
| 15 | 阶段3-3 | Device → Host - UTP | `DATA IN UPIU`（RPMB data frame：Req./Resp. = 0300h、MAC / Key = `MAC from the device`、Data = 0...00h、Nonce = `Copy of the Nonce`、Write counter = `New Counter value`(1)、Address = Address、Block Count = 0000h、Result = Result code） | §12.4.7.3.3 |
| 16 | 阶段3-4 | Device → Host - UTP | `RESPONSE UPIU` | §12.4.7.3.3 |
| 17 | 阶段3-5 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.3 |

设备侧校验顺序（图中未画出，依正文补注）: 1) write counter 是否过期 → 2) Address 是否 ≥ region 大小 → 3) Address + Block Count 是否越界 → 4) Block Count 是否 > bRPMB_ReadWriteSize → 5) 计算 MAC 并与请求中的 MAC 比对 → 6) 请求中的 write counter 与器件内 write counter 比对 → 7) 写入并递增 write counter（§12.4.7.3.3）

结果码: 写计数器过期 → `Write failure, write counter expired`（0085h）；地址越界 → `Address failure`（0004h）；Block Count 超限或其它错误 → `General failure`（0001h）；MAC 不符 → `Authentication failure`（0002h）；计数器不符 → `Counter failure`（0003h）；写失败 → `Write failure`（0005h）（§12.4.7.3.3）

备注:
- `Loop` 框住 READY TO TRANSFER UPIU 与 DATA OUT UPIU（即多帧传输）；Block Count > 1 时 MAC 只出现在最后一个 data frame，其余 data frame 的 MAC 字段为 0（§12.4.7.3.3）。
- 每个 data frame 的 Write counter 表示当前计数值、Address 为整段访问的起始地址、Block Count 为块总数（§12.4.7.3.3）。
- Note 1：Write Counter 仅在操作成功完成时才递增（§12.4.7.3.3）。
- 与配对图 Figure 12.17（Advanced RPMB Mode）的差异：Advanced 模式用 Advanced RPMB Block Count，RPMB data 走 DATA OUT UPIU 的 Data Segment（4KB 倍数，`Total EHS length = 00h`），且 Block Count > 1 时 MAC 放在 RESPONSE UPIU 中；请求/响应无独立的 Result read 阶段（响应类型 0300h 直接由 Response UPIU 的 EHS field 返回）。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Authenticated Data Write Request |
| 2 | Host - UCS |
| 3 | Host - UTP |
| 4 | Device |
| 5 | Offset |
| 6 | Field Name |
| 7 | Value |
| 8 | 0 :195 |
| 9 | Stuff bytes |
| 10 | 0...00h |
| 11 | Authenticated data |
| 12 | MAC from the |
| 13 | 196:227 |
| 14 | MAC / Key |
| 15 | write request |
| 16 | host |
| 17 | 228:483 |
| 18 | Data |
| 19 | SECURITY PROTOCOL OUT |
| 20 | COMMAND UPIU |
| 21 | Nonce from |
| 22 | 484:499 |
| 23 | Nonce |
| 24 | the Host |
| 25 | Current |
| 26 | 500:503 |
| 27 | Write counter |
| 28 | Loop |
| 29 | READY TO TRANSFER UPIU |
| 30 | Counter value |
| 31 | 504:505 |
| 32 | Address |
| 33 | DATA OUT UPIU |
| 34 | Number of |
| 35 | 506:507 |
| 36 | Block Count |
| 37 | 256B blocks |
| 38 | 508:509 |
| 39 | Result |
| 40 | 0000h |
| 41 | RESPONSE |
| 42 | RESPONSE UPIU |
| 43 | 510:511 |
| 44 | Req./Resp. |
| 45 | 0003h |
| 46 | Result Read Request |
| 47 | Offset |
| 48 | Field Name |
| 49 | Value |
| 50 | Result read request |
| 51 | 0 :195 |
| 52 | Stuff bytes |
| 53 | 0...00h |
| 54 | 196:227 |
| 55 | MAC / Key |
| 56 | 0...00h |
| 57 | SECURITY PROTOCOL OUT |
| 58 | COMMAND UPIU |
| 59 | 228:483 |
| 60 | Data |
| 61 | 0...00h |
| 62 | 484:499 |
| 63 | Nonce |
| 64 | 0...00h |
| 65 | READY TO TRANSFER UPIU |
| 66 | 500:503 |
| 67 | Write counter |
| 68 | 0...00h |
| 69 | DATA OUT UPIU |
| 70 | 504:505 |
| 71 | Address |
| 72 | 0000h |
| 73 | 506:507 |
| 74 | Block Count |
| 75 | 0000h |
| 76 | 508:509 |
| 77 | Result |
| 78 | 0000h |
| 79 | RESPONSE |
| 80 | 510:511 |
| 81 | Req./Resp. |
| 82 | 0005h |
| 83 | RESPONSE UPIU |
| 84 | Result Read Response |
| 85 | Offset |
| 86 | Field Name |
| 87 | Value |
| 88 | 0 :195 |
| 89 | Stuff bytes |
| 90 | 0...00h |
| 91 | Result read response |
| 92 | MAC from the |
| 93 | 196:227 |
| 94 | MAC / Key |
| 95 | device |
| 96 | SECURITY PROTOCOL IN |
| 97 | COMMAND UPIU |
| 98 | 228:483 |
| 99 | Data |
| 100 | 0...00h |
| 101 | Copy of the |
| 102 | DATA IN UPIU |
| 103 | 484:499 |
| 104 | Nonce |
| 105 | Nonce |
| 106 | New Counter |
| 107 | 500:503 |
| 108 | Write counter |
| 109 | value (1) |
| 110 | RESPONSE |
| 111 | 504:505 |
| 112 | Address |
| 113 | RESPONSE UPIU |
| 114 | 506:507 |
| 115 | Block Count |
| 116 | 0000h |
| 117 | 508:509 |
| 118 | Result |
| 119 | Result code |
| 120 | 510:511 |
| 121 | Req./Resp. |
| 122 | 0300h |



## Figure 12.8 — Authenticated Data Read Flow

- 图号: Figure 12.8
- 类型: 流程图
- 所属章节: 12.4.7.3
- 图片: images/fig-12-8.png
- PDF 页: 332
- 人工校对: 已校对（Trae 依正文 §12.4.7.3.4 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host - SCSI` | `Host - UTP` | `Device - UTP`（注意：本图泳道名为 `Host - SCSI` / `Device - UTP`，与 Figure 12.6 的 `Host - UCS` / `Device` 命名不同）

消息序列（已依正文校正，2026-09-24）: 见下表。本流程由两个阶段组成：Authenticated Data Read Request（Req./Resp. = 0004h）→ Authenticated Data Read Response（0400h，数据阶段带 `Loop`）；箭头方向已视读确认。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 阶段1-1 | Host - SCSI → Host - UTP | `Authenticated data read request`（`SECURITY PROTOCOL OUT`；SECURITY PROTOCOL = ECh，SECURITY PROTOCOL SPECIFIC = RPMB region） | §12.4.7.3.4 |
| 2 | 阶段1-2 | Host - UTP → Device - UTP | `COMMAND UPIU`（OPERATION CODE = B5h；Expected Data Transfer Length = 512） | §12.4.7.3.4、Table 12.21 |
| 3 | 阶段1-3 | Device - UTP → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 4 | 阶段1-4 | Host - UTP → Device - UTP | `DATA OUT UPIU`（RPMB data frame：Req./Resp. = 0004h、MAC / Key = 0...00h、Data = 0...00h、Nonce = `Nonce from the host`、Write counter = 0...00h、Address = Address、Block Count = `Number of 256B blocks`、Result = 0000h） | §12.4.7.3.4 |
| 5 | 阶段1-5 | Device - UTP → Host - UTP | `RESPONSE UPIU`（GOOD status） | §12.4.7.3.4 |
| 6 | 阶段1-6 | Host - UTP → Host - SCSI | `RESPONSE`（虚线） | §12.4.7.3.4 |
| 7 | 阶段2-1 | Host - SCSI → Host - UTP | `Authenticated data read response`（`SECURITY PROTOCOL IN`） | §12.4.7.3.4 |
| 8 | 阶段2-2 | Host - UTP → Device - UTP | `COMMAND UPIU`（OPERATION CODE = A2h） | §12.4.7.3.4、Table 12.22 |
| 9 | 阶段2-3 | Device - UTP → Host - UTP | `DATA IN UPIU`（`Loop`：一条或多条；RPMB data frame：Req./Resp. = 0400h、MAC / Key = `MAC from the device`、Data = Data、Nonce = `Copy of the Nonce`、Write counter = 0...00h、Address = Address、Block Count = `Number of 256B blocks`、Result = Result code） | §12.4.7.3.4 |
| 10 | 阶段2-4 | Device - UTP → Host - UTP | `RESPONSE UPIU`（无论读成功与否都可返回 GOOD） | §12.4.7.3.4 |
| 11 | 阶段2-5 | Host - UTP → Host - SCSI | `RESPONSE`（虚线） | §12.4.7.3.4 |

设备侧校验顺序（图中未画出，依正文补注）: 1) Address 是否 ≥ region 大小 → 2) Address + Block Count 是否越界 → 3) Block Count 是否 > bRPMB_ReadWriteSize → 4) 取数成功后按 response type、nonce、address、data、result 计算 MAC（§12.4.7.3.4）

结果码: 地址越界 → `Address failure`（0004h/0084h）；Block Count 超限或其它错误 → `General failure`（0001h/0081h）；MAC 计算失败 → `Authentication failure`（0002h/0082h）；取数失败 → `Read failure`（0006h/0086h）（§12.4.7.3.4）

备注:
- `Loop` 只框住响应阶段的 DATA IN UPIU（Block Count > 1 时响应由多条 DATA IN UPIU 承载）；Block Count > 1 时 MAC 只出现在最后一个 RPMB message data frame，其余为 0（§12.4.7.3.4）。
- 每个 data frame 的 Nonce 为收到 nonce 的副本、Address 为整段访问的起始地址、Block Count 为块总数（§12.4.7.3.4）。
- 与配对图 Figure 12.18（Advanced RPMB Mode）的差异：Advanced 模式请求走 SECURITY PROTOCOL IN（A2h，EHS 中 Request Message Type = 0004h、Advanced RPMB Block Count），数据经 DATA IN UPIU 的 Data Segment（4KB 倍数，`Total EHS length = 00h`）传输，响应（0400h）在 Response UPIU 的 EHS field 中返回，没有独立的 SPO 请求阶段与 READY TO TRANSFER / DATA OUT UPIU。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host - SCSI |
| 2 | Host - UTP |
| 3 | Device - UTP |
| 4 | Authenticated Data Read Request |
| 5 | Authenticated data |
| 6 | read request |
| 7 | Offset |
| 8 | Field Name |
| 9 | Value |
| 10 | 0 :195 |
| 11 | Stuff bytes |
| 12 | 0...00h |
| 13 | SECURITY PROTOCOL OUT |
| 14 | COMMAND UPIU |
| 15 | 196:227 |
| 16 | MAC / Key |
| 17 | 0...00h |
| 18 | 228:483 |
| 19 | Data |
| 20 | 0...00h |
| 21 | READY TO TRANSFER UPIU |
| 22 | Nonce from |
| 23 | 484:499 |
| 24 | Nonce |
| 25 | the host |
| 26 | DATA OUT UPIU |
| 27 | 500:503 |
| 28 | Write counter |
| 29 | 0...00h |
| 30 | 504:505 |
| 31 | Address |
| 32 | Number of |
| 33 | 506:507 |
| 34 | Block Count |
| 35 | RESPONSE |
| 36 | 256B blocks |
| 37 | RESPONSE UPIU |
| 38 | 508:509 |
| 39 | Result |
| 40 | 0000h |
| 41 | 510:511 |
| 42 | Req./Resp. |
| 43 | 0004h |
| 44 | Authenticated data |
| 45 | Authenticated Data Read Response |
| 46 | read response |
| 47 | SECURITY PROTOCOL IN |
| 48 | COMMAND UPIU |
| 49 | Offset |
| 50 | Field Name |
| 51 | Value |
| 52 | 0 :195 |
| 53 | Stuff bytes |
| 54 | 0...00h |
| 55 | MAC from the |
| 56 | 196:227 |
| 57 | MAC / Key |
| 58 | device |
| 59 | Loop |
| 60 | DATA IN UPIU |
| 61 | 228:483 |
| 62 | Data |
| 63 | Copy of the |
| 64 | 484:499 |
| 65 | Nonce |
| 66 | Nonce |
| 67 | 500:503 |
| 68 | Write counter |
| 69 | 0...00h |
| 70 | RESPONSE |
| 71 | RESPONSE UPIU |
| 72 | 504:505 |
| 73 | Address |
| 74 | Number of |
| 75 | 506:507 |
| 76 | Block Count |
| 77 | 256B blocks |
| 78 | 508:509 |
| 79 | Result |
| 80 | Result code |
| 81 | 510:511 |
| 82 | Req./Resp. |
| 83 | 0400h |



## Figure 12.9 — Authenticated Secure Write Protect Configuration Block Write Flow

- 图号: Figure 12.9
- 类型: 流程图
- 所属章节: 12.4.7.3
- 图片: images/fig-12-9.png
- PDF 页: 335
- 人工校对: 已校对（Trae 依正文 §12.4.7.3.5 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host - UCS` | `Host - UTP` | `Device`

消息序列（已依正文校正，2026-09-24）: 见下表。本流程由三个阶段组成：Secure Write Protect Configuration Block write request（Req./Resp. = 0006h）→ Result read request（0005h）→ Result read response（0600h）；箭头方向已视读确认。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 阶段1-1 | Host - UCS → Host - UTP | `Secure Write Protect Configuration Block write request`（`SECURITY PROTOCOL OUT`；SECURITY PROTOCOL = ECh，SECURITY PROTOCOL SPECIFIC = RPMB region 0） | §12.4.7.3.5 |
| 2 | 阶段1-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h；INC_512 = 0b 且 TRANSFER LENGTH = 512，否则 CHECK CONDITION / INVALID FIELD IN CDB；Expected Data Transfer Length = 512） | §12.4.7.3.5、Table 12.21 |
| 3 | 阶段1-3 | Device → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 4 | 阶段1-4 | Host - UTP → Device | `DATA OUT UPIU`（单个 RPMB message data frame：Req./Resp. = 0006h、MAC / Key = `MAC from the host`、Data = `LUN, DATA LENGTH, Secure Write Protect Entries`、Nonce = `Nonce from the host`、Write counter = `Current Counter value`、Address = 0000h、Block Count = 0001h、Result = 0000h） | §12.4.7.3.5 |
| 5 | 阶段1-5 | Device → Host - UTP | `RESPONSE UPIU`（无论写成功与否都可返回 GOOD status） | §12.4.7.3.5 |
| 6 | 阶段1-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.5 |
| 7 | 阶段2-1 | Host - UCS → Host - UTP | `Result read request`（`SECURITY PROTOCOL OUT`；RPMB data frame 仅 Req./Resp. = 0005h，其余全 0） | §12.4.7.3.5 |
| 8 | 阶段2-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h） | §12.4.7.3.5 |
| 9 | 阶段2-3 | Device → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 10 | 阶段2-4 | Host - UTP → Device | `DATA OUT UPIU`（Req./Resp. = 0005h） | §12.4.7.3.5 |
| 11 | 阶段2-5 | Device → Host - UTP | `RESPONSE UPIU`（结果可读取时返回 Good status） | §12.4.7.3.5 |
| 12 | 阶段2-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.5 |
| 13 | 阶段3-1 | Host - UCS → Host - UTP | `Result read response`（`SECURITY PROTOCOL IN`） | §12.4.7.3.5 |
| 14 | 阶段3-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = A2h） | §12.4.7.3.5、Table 12.22 |
| 15 | 阶段3-3 | Device → Host - UTP | `DATA IN UPIU`（RPMB data frame：Req./Resp. = 0600h、MAC / Key = `MAC from the device`、Data = 0...00h、Nonce = `Copy of the Nonce`、Write counter = `New Counter value`(1)、Address = 0000h、Block Count = 0000h、Result = Result code） | §12.4.7.3.5 |
| 16 | 阶段3-4 | Device → Host - UTP | `RESPONSE UPIU` | §12.4.7.3.5 |
| 17 | 阶段3-5 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.5 |

设备侧校验顺序（图中未画出，依正文补注）: 1) write counter 是否过期 → 2) 计算 MAC 并与请求 MAC 比对 → 3) 请求 write counter 与器件内 write counter 比对 → 4) LUN 对应 LU 的 bLUWriteProtect 是否为 0 → 5) LUN 有效性、DATA LENGTH ∈ {0,16,32,48,64}、entry 的 LOGICAL BLOCK ADDRESS / NUMBER OF LOGICAL BLOCKS 是否越界、entry 是否重叠、Secure Write Protect 区域总数是否超过 bNumSecureWPArea → 6) 覆盖更新配置并递增 write counter（§12.4.7.3.5）

结果码: 写计数器过期 → `Write failure, write counter expired`（0085h）；MAC 不符 → `Authentication failure`（0002h）；计数器不符 → `Counter failure`（0003h）；bLUWriteProtect ≠ 0 → `Secure Write Protection not applicable`（000Ah）；参数非法 → `Invalid Secure Write Protect Block Configuration parameter`（0009h）；其它错误 → `Secure Write Protect Configuration Block access failure`（0008h）；非 RPMB region 0 → `General failure`（0001h/0081h）（§12.4.7.3.5）

备注:
- 本操作仅支持 RPMB region 0；图中无 `Loop`（单个 data frame，Block Count = 0001h）（§12.4.7.3.5）。
- Note 1：Write Counter 仅在操作成功完成时才递增（§12.4.7.3.5）。
- 与配对图 Figure 12.19（Advanced RPMB Mode）的差异：Advanced 模式下 INC_512 = 0b 且 TRANSFER LENGTH = 4096，Advanced RPMB Block Count = 0001h、Address = LUN，Secure Write Protect Configuration Block 经 DATA OUT UPIU（4KB）传递，响应 0600h 在 Response UPIU 的 EHS field 中返回（无独立 Result read 阶段）；LUN 还须与 EHS 中 Advanced RPMB Meta Information 的 LUN 一致。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Secure Write Protect |
| 2 | Configuration Block |
| 3 | write request |
| 4 | Host - UCS |
| 5 | Host - UTP |
| 6 | Device |
| 7 | Offset |
| 8 | Field Name |
| 9 | Value |
| 10 | 0 :195 |
| 11 | Stuff bytes |
| 12 | 0...00h |
| 13 | MAC from the |
| 14 | Secure Write Protect |
| 15 | 196:227 |
| 16 | MAC / Key |
| 17 | host |
| 18 | Configuration Block |
| 19 | LUN, DATA |
| 20 | write request |
| 21 | LENGTH, |
| 22 | 228:483 |
| 23 | Data |
| 24 | Secure Write |
| 25 | Protect Entries |
| 26 | COMMAND UPIU |
| 27 | SECURITY PROTOCOL OUT |
| 28 | Nonce from the |
| 29 | 484:499 |
| 30 | Nonce |
| 31 | host |
| 32 | READY TO TRANSFER UPIU |
| 33 | Write |
| 34 | Current |
| 35 | 500:503 |
| 36 | DATA OUT UPIU |
| 37 | counter |
| 38 | Counter value |
| 39 | 504:505 |
| 40 | Address |
| 41 | 0000h |
| 42 | RESPONSE |
| 43 | RESPONSE UPIU |
| 44 | 506:507 |
| 45 | Block Count |
| 46 | 0001h |
| 47 | 508:509 |
| 48 | Result |
| 49 | 0000h |
| 50 | 510:511 |
| 51 | Req./Resp. |
| 52 | 0006h |
| 53 | Result Read Request |
| 54 | Result read request |
| 55 | Offset |
| 56 | Field Name |
| 57 | Value |
| 58 | 0 :195 |
| 59 | Stuff bytes |
| 60 | 0...00h |
| 61 | SECURITY PROTOCOL OUT |
| 62 | COMMAND UPIU |
| 63 | 196:227 |
| 64 | MAC / Key |
| 65 | 0...00h |
| 66 | 228:483 |
| 67 | Data |
| 68 | 0...00h |
| 69 | READY TO TRANSFER UPIU |
| 70 | 484:499 |
| 71 | Nonce |
| 72 | 0...00h |
| 73 | DATA OUT UPIU |
| 74 | 500:503 |
| 75 | Write counter |
| 76 | 0...00h |
| 77 | 504:505 |
| 78 | Address |
| 79 | 0000h |
| 80 | 506:507 |
| 81 | Block Count |
| 82 | 0000h |
| 83 | RESPONSE |
| 84 | 508:509 |
| 85 | Result |
| 86 | 0000h |
| 87 | RESPONSE UPIU |
| 88 | 510:511 |
| 89 | Req./Resp. |
| 90 | 0005h |
| 91 | Result Read Response |
| 92 | Offset |
| 93 | Field Name |
| 94 | Value |
| 95 | Result read response |
| 96 | 0 :195 |
| 97 | Stuff bytes |
| 98 | 0...00h |
| 99 | MAC from |
| 100 | 196:227 |
| 101 | MAC / Key |
| 102 | SECURITY PROTOCOL IN |
| 103 | COMMAND UPIU |
| 104 | the device |
| 105 | 228:483 |
| 106 | Data |
| 107 | 0...00h |
| 108 | DATA IN UPIU |
| 109 | Copy of the |
| 110 | 484:499 |
| 111 | Nonce |
| 112 | Nonce |
| 113 | New Counter |
| 114 | 500:503 |
| 115 | Write counter |
| 116 | value (1) |
| 117 | RESPONSE |
| 118 | RESPONSE UPIU |
| 119 | 504:505 |
| 120 | Address |
| 121 | 0000h |
| 122 | 506:507 |
| 123 | Block Count |
| 124 | 0000h |
| 125 | 508:509 |
| 126 | Result |
| 127 | Result code |
| 128 | 510:511 |
| 129 | Req./Resp. |
| 130 | 0600h |



## Figure 12.10 — Authenticated Secure Write Protect Configuration Block Read Flow

- 图号: Figure 12.10
- 类型: 流程图
- 所属章节: 12.4.7.3
- 图片: images/fig-12-10.png
- PDF 页: 337
- 人工校对: 已校对（Trae 依正文 §12.4.7.3.6 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host - SCSI` | `Host - UTP` | `Device - UTP`（注意：本图泳道名为 `Host - SCSI` / `Device - UTP`）

消息序列（已依正文校正，2026-09-24）: 见下表。本流程由两个阶段组成：Secure Write Protect Configuration Block Read Request（Req./Resp. = 0007h）→ Secure Write Protect Configuration Block Read Response（0700h）；箭头方向已视读确认。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 阶段1-1 | Host - SCSI → Host - UTP | `Secure Write Protect Configuration Block Read Request`（`SECURITY PROTOCOL OUT`；SECURITY PROTOCOL = ECh，SECURITY PROTOCOL SPECIFIC = RPMB region 0） | §12.4.7.3.6 |
| 2 | 阶段1-2 | Host - UTP → Device - UTP | `COMMAND UPIU`（OPERATION CODE = B5h；INC_512 = 0b 且 TRANSFER LENGTH = 512，否则 CHECK CONDITION / INVALID FIELD IN CDB；Expected Data Transfer Length = 512） | §12.4.7.3.6、Table 12.21 |
| 3 | 阶段1-3 | Device - UTP → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 4 | 阶段1-4 | Host - UTP → Device - UTP | `DATA OUT UPIU`（单个 RPMB message data frame：Req./Resp. = 0007h、MAC / Key = 0...00h、Data = `LUN, 0...00h`（仅 LUN 字节有效）、Nonce = `Nonce from the host`、Write counter = 0...00h、Address = 0...00h、Block Count = 0001h、Result = 0000h） | §12.4.7.3.6 |
| 5 | 阶段1-5 | Device - UTP → Host - UTP | `RESPONSE UPIU`（GOOD status） | §12.4.7.3.6 |
| 6 | 阶段1-6 | Host - UTP → Host - SCSI | `RESPONSE`（虚线） | §12.4.7.3.6 |
| 7 | 阶段2-1 | Host - SCSI → Host - UTP | `Secure Write Protect Configuration Block Read Response`（`SECURITY PROTOCOL IN`；INC_512 = 0b 且 ALLOCATION LENGTH = 512） | §12.4.7.3.6 |
| 8 | 阶段2-2 | Host - UTP → Device - UTP | `COMMAND UPIU`（OPERATION CODE = A2h） | §12.4.7.3.6、Table 12.22 |
| 9 | 阶段2-3 | Device - UTP → Host - UTP | `DATA IN UPIU`（RPMB data frame：Req./Resp. = 0700h、MAC / Key = `MAC from the device`、Data = `LUN, DATA LENGTH, Secure Write Protect Entries`、Nonce = `Copy of the Nonce`、Write counter = 0...00h、Address = 0...00h、Block Count = 0001h、Result = Result code） | §12.4.7.3.6 |
| 10 | 阶段2-4 | Device - UTP → Host - UTP | `RESPONSE UPIU` | §12.4.7.3.6 |
| 11 | 阶段2-5 | Host - UTP → Host - SCSI | `RESPONSE`（虚线） | §12.4.7.3.6 |

设备侧校验顺序（图中未画出，依正文补注）: 1) LUN 是否有效（≤ bMaxNumberLU 且 bLUEnable ≠ 00h）→ 2) LUN 对应 LU 的 bLUWriteProtect 是否为 0 → 3) 取回 Secure Write Protect Configuration Block 后按 response type、nonce、address、data、result 计算 MAC（§12.4.7.3.6）

结果码: LUN 非法 → `Invalid Secure Write Protect Block Configuration parameter`（0009h/0089h）；bLUWriteProtect ≠ 0 → `Secure Write Protection not applicable`（000Ah/008Ah）；MAC 计算失败 → `Authentication failure`（0002h/0082h）；取数失败或其它错误 → `Secure Write Protect Configuration Block access failure`（0008h/0088h）；非 RPMB region 0 → `General failure`（0001h/0081h）（§12.4.7.3.6）

备注:
- 本操作仅支持 RPMB region 0；图中无 `Loop`（单帧 512 字节消息）（§12.4.7.3.6）。
- 请求中 Data 字段只有 LUN 字节有效，其余为保留并须被忽略（§12.4.7.3.6）。
- 与配对图 Figure 12.20（Advanced RPMB Mode）的差异：Advanced 模式请求走 SECURITY PROTOCOL IN（A2h，EHS 中 0007h、Advanced RPMB Block Count = 0001h、Address = LUN），TRANSFER LENGTH = 4096，Secure Write Protect Configuration Block 经 DATA IN UPIU（4KB，含 `Secure Write Protect Entry 0`…`Entry 3` 与 `Reserved ("0" padding)`）传递，响应 0700h 在 Response UPIU 的 EHS field 中返回；没有 SPO 请求阶段与 READY TO TRANSFER / DATA OUT UPIU。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host - SCSI |
| 2 | Host - UTP |
| 3 | Device - UTP |
| 4 | Secure Write Protect |
| 5 | Configuration Block |
| 6 | Read Request |
| 7 | Secure Write Protect |
| 8 | Offset |
| 9 | Field Name |
| 10 | Value |
| 11 | Configuration Block |
| 12 | Read Request |
| 13 | 0 :195 |
| 14 | Stuff bytes |
| 15 | 0...00h |
| 16 | 196:227 |
| 17 | MAC / Key |
| 18 | 0...00h |
| 19 | SECURITY PROTOCOL OUT |
| 20 | COMMAND UPIU |
| 21 | 228:483 |
| 22 | Data |
| 23 | LUN, 0...00h |
| 24 | Nonce from the |
| 25 | READY TO TRANSFER UPIU |
| 26 | 484:499 |
| 27 | Nonce |
| 28 | host |
| 29 | 500:503 |
| 30 | Write counter |
| 31 | 0...00h |
| 32 | DATA OUT UPIU |
| 33 | 504:505 |
| 34 | Address |
| 35 | 0...00h |
| 36 | 506:507 |
| 37 | Block Count |
| 38 | 0001h |
| 39 | RESPONSE |
| 40 | 508:509 |
| 41 | Result |
| 42 | 0000h |
| 43 | RESPONSE UPIU |
| 44 | 510:511 |
| 45 | Req./Resp. |
| 46 | 0007h |
| 47 | Secure Write Protect Configuration |
| 48 | Block Read Response |
| 49 | Secure Write Protect |
| 50 | Offset |
| 51 | Field Name |
| 52 | Value |
| 53 | Configuration Block |
| 54 | Read Response |
| 55 | 0 :195 |
| 56 | Stuff bytes |
| 57 | 0...00h |
| 58 | MAC from the |
| 59 | SECURITY PROTOCOL IN |
| 60 | COMMAND UPIU |
| 61 | 196:227 |
| 62 | MAC / Key |
| 63 | device |
| 64 | LUN, |
| 65 | DATA LENGTH, |
| 66 | 228:483 |
| 67 | Data |
| 68 | Secure Write |
| 69 | DATA IN UPIU |
| 70 | Protect Entries |
| 71 | Copy of the |
| 72 | 484:499 |
| 73 | Nonce |
| 74 | Nonce |
| 75 | 500:503 |
| 76 | Write counter |
| 77 | 0...00h |
| 78 | RESPONSE |
| 79 | RESPONSE UPIU |
| 80 | 504:505 |
| 81 | Address |
| 82 | 0...00h |
| 83 | 506:507 |
| 84 | Block Count |
| 85 | 0001h |
| 86 | 508:509 |
| 87 | Result |
| 88 | Result code |
| 89 | 510:511 |
| 90 | Req./Resp. |
| 91 | 0700h |



## Figure 12.11 — RPMB Purge Enable Flow

- 图号: Figure 12.11
- 类型: 流程图
- 所属章节: 12.4.7.3
- 图片: images/fig-12-11.png
- PDF 页: 339
- 人工校对: 已校对（Trae 依正文 §12.4.7.3.7 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host - UCS` | `Host - UTP` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。本流程由两个阶段组成：RPMB Purge Enable Request（Req./Resp. = 0008h）→ RPMB Purge Enable Response（0800h）；箭头方向已视读确认。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 阶段1-1 | Host - UCS → Host - UTP | `RPMB Purge Enable Request`（`SECURITY PROTOCOL OUT`；SECURITY PROTOCOL = ECh，SECURITY PROTOCOL SPECIFIC = RPMB region） | §12.4.7.3.7 |
| 2 | 阶段1-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h；Expected Data Transfer Length = 512） | §12.4.7.3.7、Table 12.21 |
| 3 | 阶段1-3 | Device → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 4 | 阶段1-4 | Host - UTP → Device | `DATA OUT UPIU`（RPMB data frame：Req./Resp. = 0008h、MAC / Key = `MAC from the host`、Data = 0...00h、Nonce = Nonce、Write counter = `Current Counter value`、Address = 0000h、Block Count = 0001h、Result = 0000h） | §12.4.7.3.7 |
| 5 | 阶段1-5 | Device → Host - UTP | `RESPONSE UPIU`（器件准备好开始 purge 时返回 GOOD status，与 purge 是否成功无关） | §12.4.7.3.7 |
| 6 | 阶段1-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.7 |
| 7 | 阶段2-1 | Host - UCS → Host - UTP | `RPMB Purge Enable Response`（`SECURITY PROTOCOL IN`） | §12.4.7.3.7 |
| 8 | 阶段2-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = A2h） | §12.4.7.3.7、Table 12.22 |
| 9 | 阶段2-3 | Device → Host - UTP | `DATA IN UPIU`（RPMB data frame：Req./Resp. = 0800h、MAC / Key = `MAC from Device`、Data = 0...00h、Nonce = `Copy of the Nonce`、Write counter = `New Counter value (if purge enable successfully)`、Address = 0000h、Block Count = 0001h、Result = Result Code） | §12.4.7.3.7 |
| 10 | 阶段2-4 | Device → Host - UTP | `RESPONSE UPIU`（图中该阶段末行同时标注 `RESPONSE UPIU`，与阶段 1 的虚线 `RESPONSE` 位置对应） | §12.4.7.3.7 |
| 11 | 阶段2-5 | Host - UTP → Host - UCS | `RESPONSE`（虚线；阶段 2 末行图中标注为 `RESPONSE UPIU`） | §12.4.7.3.7 |

设备侧校验顺序（图中未画出，依正文补注）: 1) write counter 是否过期 → 2) 计算 MAC 并与请求 MAC 比对 → 3) 认证通过后在目标 RPMB Region 上发起 RPMB Purge 操作 → 4) Purge Enable Request Message 成功完成时在 RPMB Purge Enable Response 中更新 write counter（§12.4.7.3.7）

结果码: 写计数器过期 → `Write failure, write counter expired`（0085h）且不发起 purge；MAC 不符 → `Authentication failure`（0002h）且不发起 purge；未收到 GOOD status → 应报告 general failure 错误（§12.4.7.3.7）

备注:
- 本图 `### 内容` 原为「图内无可提取文字」占位（PDF 文本层无该图文字），现依 images/fig-12-11.png 视读并对照 §12.4.7.3.7 补写；图内右侧两张表为 RPMB Purge Enable Request（0008h）与 RPMB Purge Enable Response（0800h）的 RPMB data frame 字段表。
- purge 的成功与否不能由本流程得知，须由 RPMB Purge Status Read（Figure 12.12）查询（§12.4.7.3.7）。
- 与配对图 Figure 12.21（Advanced RPMB Mode）的差异：Advanced 模式 Request（0008h）与 Response（0800h）全部封装在 CMD UPIU / Response UPIU 的 EHS field（Total EHS length = 02h），只有一条 SPO 与一条 Response UPIU，没有 READY TO TRANSFER / DATA OUT / DATA IN UPIU，也没有独立的 SPO 响应读取阶段（Table 12.22：RPMB Purge Enable response 的 Adv. RPMB 值为 N/A）。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.12 — RPMB Purge Status Read Flow

- 图号: Figure 12.12
- 类型: 流程图
- 所属章节: 12.4.7.3
- 图片: images/fig-12-12.png
- PDF 页: 340
- 人工校对: 已校对（Trae 依正文 §12.4.7.3.8 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host - UCS` | `Host - UTP` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。本流程由两个阶段组成：RPMB Purge Status Read Request（Req./Resp. = 0009h）→ RPMB Purge Status Read Response（0900h）；箭头方向已视读确认（COMMAND UPIU / DATA OUT UPIU 右向，READY TO TRANSFER UPIU / DATA IN UPIU / RESPONSE UPIU 左向，`RESPONSE` 为虚线）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 阶段1-1 | Host - UCS → Host - UTP | `RPMB Purge Status Read Request`（`SECURITY PROTOCOL OUT`；SECURITY PROTOCOL = ECh，SECURITY PROTOCOL SPECIFIC = RPMB region） | §12.4.7.3.8 |
| 2 | 阶段1-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h；Expected Data Transfer Length = 512） | §12.4.7.3.8、Table 12.22 |
| 3 | 阶段1-3 | Device → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 4 | 阶段1-4 | Host - UTP → Device | `DATA OUT UPIU`（RPMB data frame：Req./Resp. = 0009h、MAC / Key = 00...00h、Data = 00...00h、Nonce = `Nonce Value`、Write Counter = 00...00h、Address = 0000h、Block Count = 0001h、Result = 0000h） | §12.4.7.3.8 |
| 5 | 阶段1-5 | Device → Host - UTP | `RESPONSE UPIU`（操作结果可读取时返回 GOOD status） | §12.4.7.3.8 |
| 6 | 阶段1-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.8 |
| 7 | 阶段2-1 | Host - UCS → Host - UTP | `RPMB Purge Status Read Response`（`SECURITY PROTOCOL IN`） | §12.4.7.3.8 |
| 8 | 阶段2-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = A2h） | §12.4.7.3.8、Table 12.22 |
| 9 | 阶段2-3 | Device → Host - UTP | `DATA IN UPIU`（RPMB data frame：Req./Resp. = 0900h、MAC / Key = `MAC From Device`、Data = `RPMB Purge Response`、Nonce = `Copy of the Nonce`、Write Counter = 00..00h、Address = 0000h、Block Count = 0001h、Result = `Result Code`） | §12.4.7.3.8 |
| 10 | 阶段2-4 | Device → Host - UTP | `RESPONSE UPIU` | §12.4.7.2 |
| 11 | 阶段2-5 | Host - UTP → Host - UCS | `RESPONSE UPIU` | §12.4.7.2 |

RPMB data frame 字段（图右侧两张表，逐字转录）:
- `RPMB Purge Status Read Request`：0:195 `Stuff bytes` = 00h；196:227 `MAC / Key` = 00..00h；228:483 `Data` = 00..00h；484:499 `Nonce` = `Nonce Value`；500:503 `Write Counter` = 00..00h；504:505 `Address` = 0000h；506:507 `Block Count` = 0001h；508:509 `Result` = 0000h；510:511 `Req./Resp.` = 0009h。
- `RPMB Purge Status Read Response`：0:195 `Stuff bytes` = 00h；196:227 `MAC / Key` = `MAC From Device`；228:483 `Data` = `RPMB Purge Response`；484:499 `Nonce` = `Copy of the Nonce`；500:503 `Write Counter` = 00..00h；504:505 `Address` = 0000h；506:507 `Block Count` = 0001h；508:509 `Result` = `Result Code`；510:511 `Req./Resp.` = 0900h。

Purge status 取值（图内文字，与 §12.4.7.3.8 一致）: `00 - RPMB Purge not initiated (reset value)`；`01 - RPMB Purge in progress`；`02 - RPMB Purge successfully completed`；`03 – RPMB Purge general failure`；`If a GOOD status is not returned, a general failure error should be reported.`

备注:
- 原转录仅含 purge status 取值列表，缺阶段与箭头；本条目已依 §12.4.7.3.8 补全消息序列，并视读 `images/fig-12-12.png` 确认箭头方向。
- 依 §12.4.7.3.8，除 RPMB Purge Status Read Request 外，任何 initiator 的任何其他请求都会覆盖该 RPMB Region 的 Result 寄存器。
- 与配对图 Figure 12.22（Advanced RPMB Mode）的差异：Advanced 模式下 RPMB Purge polling 直接由一条 SECURITY PROTOCOL IN（A2h，EHS 中 Request Message Type = 0009h、Block Count = 0001h）发起，Request 与 Response（0900h）都在 EHS field 中，purge status 经 DATA IN UPIU 返回；没有 SPO 请求阶段与 READY TO TRANSFER / DATA OUT UPIU（§12.4.7.4.8）。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.13 — Authenticated Vendor Specific Command Request Flow

- 图号: Figure 12.13
- 类型: 流程图
- 所属章节: 12.4.7.3
- 图片: images/fig-12-13.png
- PDF 页: 342
- 人工校对: 已校对（Trae 依图片核对 2026-09-24）

### 内容

参与方（泳道）: `Host - UCS` | `Host - UTP` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。`images/fig-12-13.png` 中出现了三个阶段（Request / Status Read Request / Status Response），箭头方向已视读确认（COMMAND UPIU / DATA OUT UPIU 右向，READY TO TRANSFER UPIU / DATA IN UPIU / RESPONSE UPIU 左向，`RESPONSE` 为虚线；`Loop` 框表示该组 UPIU 可重复）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 阶段1-1 | Host - UCS → Host - UTP | `Authenticated Vendor Specific Command Request`（`SECURITY PROTOCOL OUT`；SECURITY PROTOCOL = ECh，SECURITY PROTOCOL SPECIFIC = RPMB region） | §12.4.7.3.9 |
| 2 | 阶段1-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h；Expected Data Transfer Length = 512 × Block Count） | §12.4.7.3.9、Table 12.21 |
| 3 | 阶段1-3（`Loop`） | Device → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 4 | 阶段1-4（`Loop`） | Host - UTP → Device | `DATA OUT UPIU`（RPMB data frame：Req./Resp. = 0010h、MAC / Key = `Mac from the host`、Data = `Vendor Specific Command + Data`、Nonce = `Nonce from the host`、Write Counter = `Current Counter value`、Address = 0000h、Block Count = `Number of 256B blocks`、Result = 0000h） | §12.4.7.3.9 |
| 5 | 阶段1-5 | Device → Host - UTP | `RESPONSE UPIU`（GOOD status，与 vendor specific command 是否成功无关） | §12.4.7.3.9 |
| 6 | 阶段1-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.9 |
| 7 | 阶段2-1 | Host - UCS → Host - UTP | `Authenticated Vendor Specific Command Status Read Request`（`SECURITY PROTOCOL OUT`） | §12.4.7.3.10 |
| 8 | 阶段2-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h） | §12.4.7.3.10 |
| 9 | 阶段2-3 | Device → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 10 | 阶段2-4 | Host - UTP → Device | `DATA OUT UPIU`（Req./Resp. = 0011h、MAC / Key = 00..00h、Data = 00..00h、Nonce = 00..00h、Write Counter = 00..00h、Address = 0000h、Block Count = `Number of 256B blocks`、Result = 0000h） | §12.4.7.3.10 |
| 11 | 阶段2-5 | Device → Host - UTP | `RESPONSE UPIU` | §12.4.7.3.10 |
| 12 | 阶段2-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.10 |
| 13 | 阶段3-1 | Host - UCS → Host - UTP | `Authenticated Vendor Specific Command Status Response`（`SECURITY PROTOCOL IN`） | §12.4.7.3.10 |
| 14 | 阶段3-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = A2h） | §12.4.7.3.10 |
| 15 | 阶段3-3（`Loop`） | Device → Host - UTP | `DATA IN UPIU`（Req./Resp. = 1100h、MAC / Key = `Mac from the device`、Data = `Vendor Specific Response + Data`、Nonce = `Copy of the Nonce`、Write Counter = `New Counter value`、Address = 0000h、Block Count = `Number of 256B blocks`、Result = `Status`） | §12.4.7.3.10 |
| 16 | 阶段3-4 | Device → Host - UTP | `RESPONSE UPIU` | §12.4.7.2 |
| 17 | 阶段3-5 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.2 |

RPMB data frame 字段（图右侧三张表，逐字转录）:
- `Authenticated Vendor Specific Command Request`：0:195 `Stuff bytes` = 0..00h；196:227 `MAC/Key` = `Mac from the host`；228:483 `Data` = `Vendor Specific Command + Data`；484:499 `Nonce` = `Nonce from the host`；500:503 `Write counter` = `Current Counter value`；504:505 `Address` = 0000h；506:507 `Block Count` = `Number of 256B blocks`；508:509 `Result` = 0000h；510:511 `Req./Resp.` = 0010h。
- `Authenticated Vendor Specific Command Status Read Request`：0:195 `Stuff bytes` = 0..00h；196:227 `MAC/Key` = 0..00h；228:483 `Data` = 0..00h；484:499 `Nonce` = 0..00h；500:503 `Write counter` = 0..00h；504:505 `Address` = 0000h；506:507 `Block Count` = `Number of 256B blocks`；508:509 `Result` = 0000h；510:511 `Req./Resp.` = 0011h。
- `Authenticated Vendor Specific Command Status Response`：0:195 `Stuff bytes` = 0..00h；196:227 `MAC/Key` = `Mac from the device`；228:483 `Data` = `Vendor Specific Response + Data`；484:499 `Nonce` = `Copy of the Nonce`；500:503 `Write counter` = `New Counter value`；504:505 `Address` = 0000h；506:507 `Block Count` = `Number of 256B blocks`；508:509 `Result` = `Status`；510:511 `Req./Resp.` = 1100h。

设备侧校验顺序（图中未画出，依正文补注）: 1) write counter 是否过期 → 2) 计算 MAC 并与请求 MAC 比对 → 3) 认证通过后发起 Vendor Specific Command；Block Count > 1 时 MAC 只出现在最后一个 RPMB message data frame，之前各帧 MAC 字段为 0（§12.4.7.3.9）

结果码: write counter 过期 → `Write failure, write counter expired`（0085h）且不发起 vendor specific command；MAC 不符 → `Authentication failure`（0002h）且不发起操作；成功后 write counter 递增（§12.4.7.3.9）

Vendor command status 取值（§12.4.7.3.10）: `00 – Vendor Specific Command not initiated (reset value)`；`01 – Vendor Specific Command in progress`；`02 – Vendor Specific Command completed`；`03 – Vendor Specific Command general failure`

备注:
- **与 Figure 12.14 的区分**（2026-09-24 逐图复核）：两图共用同一套三阶段泳道时序（Request / Status Read Request / Status Response），差异在图右侧的 RPMB data frame 字段表——本图含 **3 张**表，比 Figure 12.14 多一张 `Authenticated Vendor Specific Command Request`（Req./Resp. = 0010h，MAC / Key = `Mac from the host`，Data = `Vendor Specific Command + Data`）。因此本图聚焦 §12.4.7.3.9 的 Request 阶段，Figure 12.14 聚焦 §12.4.7.3.10 的 Status Read Request 阶段。两图并非同一张图，图号与图片绑定正确。
- 图内文字层无可提取文字，本条目依 `images/fig-12-13.png` 视读 + §12.4.7.3.9/§12.4.7.3.10 正文补写。
- 与配对图 Figure 12.23（Advanced RPMB Mode）的差异：Advanced 模式把 Request（0010h）与 Response（0300h）全部封装在 CMD UPIU / Response UPIU 的 EHS field（Total EHS length = 02h），Block Count 为 Advanced RPMB Block Count，数据经 DATA OUT UPIU 的 Data Segment（4KB 倍数）传递，且没有独立的 SPO 状态读取阶段（§12.4.7.4.9）。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.14 — Authenticated Vendor Specific Command Read Request Flow

- 图号: Figure 12.14
- 类型: 流程图
- 所属章节: 12.4.7.3
- 图片: images/fig-12-14.png
- PDF 页: 344
- 人工校对: 已校对（Trae 依图片核对 2026-09-24）

### 内容

参与方（泳道）: `Host - UCS` | `Host - UTP` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。`images/fig-12-14.png` 中出现了三个阶段（Request / Status Read Request / Status Response），箭头方向已视读确认。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 阶段1-1 | Host - UCS → Host - UTP | `Authenticated Vendor Specific Command Request`（`SECURITY PROTOCOL OUT`） | §12.4.7.3.9 |
| 2 | 阶段1-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h；Expected Data Transfer Length = 512 × Block Count） | §12.4.7.3.9、Table 12.21 |
| 3 | 阶段1-3（`Loop`） | Device → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 4 | 阶段1-4（`Loop`） | Host - UTP → Device | `DATA OUT UPIU`（Req./Resp. = 0010h、MAC / Key = `Mac from the host`、Data = `Vendor Specific Command + Data`、Nonce = `Nonce from the host`、Write Counter = `Current Counter value`、Address = 0000h、Block Count = `Number of 256B blocks`、Result = 0000h） | §12.4.7.3.9 |
| 5 | 阶段1-5 | Device → Host - UTP | `RESPONSE UPIU` | §12.4.7.3.9 |
| 6 | 阶段1-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.9 |
| 7 | 阶段2-1 | Host - UCS → Host - UTP | `Authenticated Vendor Specific Command Status Read Request`（`SECURITY PROTOCOL OUT`） | §12.4.7.3.10 |
| 8 | 阶段2-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = B5h） | §12.4.7.3.10 |
| 9 | 阶段2-3 | Device → Host - UTP | `READY TO TRANSFER UPIU` | §12.4.7.1 |
| 10 | 阶段2-4 | Host - UTP → Device | `DATA OUT UPIU`（Req./Resp. = 0011h、MAC / Key = 00..00h、Data = 00..00h、Nonce = 00..00h、Write Counter = 00..00h、Address = 0000h、Block Count = `Number of 256B blocks`、Result = 0000h） | §12.4.7.3.10 |
| 11 | 阶段2-5 | Device → Host - UTP | `RESPONSE UPIU` | §12.4.7.3.10 |
| 12 | 阶段2-6 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.3.10 |
| 13 | 阶段3-1 | Host - UCS → Host - UTP | `Authenticated Vendor Specific Command Status Response`（`SECURITY PROTOCOL IN`） | §12.4.7.3.10 |
| 14 | 阶段3-2 | Host - UTP → Device | `COMMAND UPIU`（OPERATION CODE = A2h） | §12.4.7.3.10 |
| 15 | 阶段3-3（`Loop`） | Device → Host - UTP | `DATA IN UPIU`（Req./Resp. = 1100h、MAC / Key = `Mac from the device`、Data = `Vendor Specific Response + Data`、Nonce = `Copy of the Nonce`、Write Counter = `New Counter value`、Address = 0000h、Block Count = `Number of 256B blocks`、Result = `Status`） | §12.4.7.3.10 |
| 16 | 阶段3-4 | Device → Host - UTP | `RESPONSE UPIU` | §12.4.7.2 |
| 17 | 阶段3-5 | Host - UTP → Host - UCS | `RESPONSE`（虚线） | §12.4.7.2 |

RPMB data frame 字段（图右侧两张表，逐字转录）: 本图**不含** `Authenticated Vendor Specific Command Request`（0010h）字段表（该表见 Figure 12.13），只有下面两张：
- `Authenticated Vendor Specific Command Status Read Request`：0:195 `Stuff bytes` = 0..00h；196:227 `MAC/Key` = 0..00h；228:483 `Data` = 0..00h；484:499 `Nonce` = 0..00h；500:503 `Write counter` = 0..00h；504:505 `Address` = 0000h；506:507 `Block Count` = `Number of 256B blocks`；508:509 `Result` = 0000h；510:511 `Req./Resp.` = 0011h。
- `Authenticated Vendor Specific Command Status Response`：0:195 `Stuff bytes` = 0..00h；196:227 `MAC/Key` = `Mac from the device`；228:483 `Data` = `Vendor Specific Response + Data`；484:499 `Nonce` = `Copy of the Nonce`；500:503 `Write counter` = `New Counter value`；504:505 `Address` = 0000h；506:507 `Block Count` = `Number of 256B blocks`；508:509 `Result` = `Status`；510:511 `Req./Resp.` = 1100h。

结果码（§12.4.7.3.10）: 该状态读取请求的结果在 Authenticated Vendor Specific Command Status Response 的 Result 字段返回；`00` not initiated (reset value)、`01` in progress、`02` completed、`03` general failure。除本请求外，任何 initiator 的其他请求都会覆盖该 RPMB Region 的 Result 寄存器；若未收到 GOOD status 应报告 general failure 错误。

备注:
- **与 Figure 12.13 的区分**（2026-09-24 逐图复核）：两图共用同一套三阶段泳道时序，差异在图右侧的 RPMB data frame 字段表——本图只有 **2 张**表（`Authenticated Vendor Specific Command Status Read Request` 0011h、`Authenticated Vendor Specific Command Status Response` 1100h），不含 Request（0010h）字段表，故本图聚焦 §12.4.7.3.10 的 Status Read Request 阶段。两图并非同一张图，图号与图片绑定正确。
- 图内文字层无可提取文字，本条目依 `images/fig-12-14.png` 视读 + §12.4.7.3.10 正文补写。
- 与配对图 Figure 12.24（Advanced RPMB Mode）的差异：Advanced 模式下 Status Read 由一条 SECURITY PROTOCOL IN（A2h，EHS 中 Request Message Type = 0011h、Advanced RPMB Block Count）发起，状态经 DATA IN UPIU 返回，响应 1100h 在 Response UPIU 的 EHS field 中返回，没有 SPO 请求阶段与 READY TO TRANSFER / DATA OUT UPIU（§12.4.7.4.10）。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.15 — Authentication Key Programming Flow (in Advanced RPMB Mode)

- 图号: Figure 12.15
- 类型: 流程图
- 所属章节: 12.4.7.4
- 图片: images/fig-12-15.png
- PDF 页: 345
- 人工校对: 已校对（Trae 依正文 §12.4.7.4.1 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host` | `Device`（图中只有两条泳道，无 Host-UCS / Host-UTP 分层）

消息序列（已依正文与图片校正，2026-09-24）: 见下表。本流程只有一条 CMD UPIU 与一条 Response UPIU，无 READY TO TRANSFER / DATA OUT / DATA IN UPIU；箭头方向已视读确认（CMD UPIU 右向，Response UPIU 左向）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Host → Device | `CMD UPIU`（`Security Protocol Out (with EHS field)`；OPERATION CODE = B5h；SECURITY PROTOCOL = ECh；`Total EHS length (02h)`；`TRANSFER LENGTH = 0`） | §12.4.7.4.1、§12.4.7.4 |
| 2 | 2 | Device → Host | `Response UPIU`（`with EHS field`；GOOD status，Authentication Key programming 完成时返回） | §12.4.7.4.1 |

EHS field 内容（图右侧 COMMAND UPIU 表，逐字转录）: 0~3 `EHS Header`；4~5 `(Req./Resp. Message Type) 0001h`；6~21 `(Nonce) 0..00h`；22~25 `(Write Counter) 0...0h`；26~27 `(Address / LUN) 0000h`；28~29 `(Block Count) 0000h`；30~31 `(Result) 0000h`；32~63 `(MAC / Key) Key`。

结果码（§12.4.7.4.1）: Authentication Key 编程失败 → `Write failure`（0005h）；其他错误 → `General failure`（0001h）。在对应 RPMB region 未编程 Authentication Key 前不能访问 RPMB data area，此时响应消息中的 Result 为 `Authentication Key not yet programmed`（0007h）。

备注:
- 依 §12.4.7.4，Advanced RPMB 必须使用 EHS：`Total EHS Length` = 2h，EHS Entry 的 `bLength` / `bEHSType` 分别为 02h / 01h，否则命令以 CHECK CONDITION status 终止。
- 与配对图 Figure 12.5（Normal RPMB Mode）的差异：Normal 模式用一条 SECURITY PROTOCOL OUT（B5h，Expected Data Transfer Length = 512）传 Request 并在最后 DATA OUT UPIU 中携带完整 RPMB data frame，再用一条 SECURITY PROTOCOL IN 读取 Result；Advanced 模式把 Request/Response Message Type、Nonce、Write Counter、Address/LUN、Block Count、Result、Key 全部封装进 COMMAND UPIU / RESPONSE UPIU 的 EHS field，`TRANSFER LENGTH = 0`，没有 DATA OUT / DATA IN UPIU。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.16 — Read Counter Value Flow (in Advanced RPMB Mode)

- 图号: Figure 12.16
- 类型: 流程图
- 所属章节: 12.4.7.4
- 图片: images/fig-12-16.png
- PDF 页: 347（该图跨页，续页 348、364；图片只截取首页，续页内容见正文）
- 人工校对: 已校对（Trae 依正文 §12.4.7.4.2 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。本流程只有一条 CMD UPIU 与一条 Response UPIU；箭头方向已视读确认（CMD UPIU 右向，Response UPIU 左向）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Host → Device | `CMD UPIU`（`Security Protocol In (with EHS field)`；OPERATION CODE = A2h；SECURITY PROTOCOL = ECh；`Total EHS length (02h)`；`ALLOCATION LENGTH = 0`） | §12.4.7.4.2、Table 12.22 |
| 2 | 2 | Device → Host | `Response UPIU`（`with EHS field`；EHS 中 Req./Resp. = 0200h、`Copy of the Nonce`、`Counter Value`、`MAC from the Device`、`Result Code`） | §12.4.7.4.2 |

EHS field 内容（图右侧 COMMAND UPIU 表，逐字转录）: 0~3 `EHS Header`；4~5 `(Req./Resp. Message Type) 0002h`；6~21 `(Nonce) Nonce from the host`；22~25 `(Write Counter) 0...00h`；26~27 `(Address / LUN) 0000h`；28~29 `(Block Count) 0000h`；30~31 `(Result) 0000h`；32~63 `(MAC / Key) 0...00h`。响应 EHS：4~5 `0200h`；6~21 `Copy of the Nonce`；22~25 `Counter Value`；26~27 `0000h`；28~29 `0000h`；30~31 `Result Code`；32~63 `MAC from the Device`。

结果码（§12.4.7.4.2）: 读计数器失败 → `Read failure`（0006h/0086h）；其他错误 → `General failure`（0001h/0081h）；counter 已过期时返回结果的 bit 7 置 1。

备注:
- `ALLOCATION LENGTH` 不为 `0h` 时，命令以 CHECK CONDITION status 终止（§12.4.7.4.2）。
- 与配对图 Figure 12.6（Normal RPMB Mode）的差异：Normal 模式先用 SECURITY PROTOCOL OUT（B5h，TRANSFER LENGTH = 0）发起 Request（0002h）并经 READY TO TRANSFER / DATA OUT UPIU 传递，再用 SECURITY PROTOCOL IN 读取响应；Advanced 模式只用一条 SECURITY PROTOCOL IN（A2h，ALLOCATION LENGTH = 0），Request（0002h，含 `Nonce from the host`）与 Response（0200h，含 `Copy of the Nonce`、`Counter Value`、`MAC from the Device`、`Result Code`）都在 EHS field 中传递，没有 READY TO TRANSFER / DATA OUT / DATA IN UPIU（Table 12.22：Write Counter read response 的 Adv. RPMB 值为 0）。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.17 — Authenticated Data Write Flow (in Advanced RPMB Mode)

- 图号: Figure 12.17
- 类型: 流程图
- 所属章节: 12.4.7.4
- 图片: images/fig-12-17.png
- PDF 页: 350（该图跨页，续页 351；图片只截取首页，续页内容见正文）
- 人工校对: 已校对（Trae 依正文 §12.4.7.4.3 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。箭头方向已视读确认（CMD UPIU / DATA Out UPIU 右向，Ready To Transfer UPIU / Response UPIU 左向；`LOOP` 框表示可重复）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Host → Device | `CMD UPIU`（`Security Protocol Out (with EHS field)`；OPERATION CODE = B5h；`Total EHS length (02h)`；`ALLOCATION LENGTH (RPMB Data Size)`；INC_512 = 0） | §12.4.7.4.3 |
| 2 | 2（`LOOP`） | Device → Host | `Ready To Transfer UPIU` | §12.4.7.1 |
| 3 | 3（`LOOP`） | Host → Device | `DATA Out UPIU`（`Total EHS length (00h)`；Data Segment 中为 `Adv. RPMB Data[0]` … `Adv. RPMB Data[Length-1]`） | §12.4.7.4.3 |
| 4 | 4 | Device → Host | `Response UPIU`（`with EHS field`；EHS 中 Req./Resp. = 0300h、`Copy of Nonce`、`New Counter Value`、`Address`、`Result Code`、`MAC from the device`） | §12.4.7.4.3 |

EHS field 内容（图右侧 COMMAND UPIU 表，逐字转录）: 0~3 `EHS Header`；4~5 `(Req./Resp. Message Type) 0003h`；6~21 `(Nonce) Nonce from the host`；22~25 `(Write Counter) Current counter Value`；26~27 `(Address / LUN) Address`；28~29 `(Block Count) Advanced RPMB Block Count`；30~31 `(Result) 0000h`；32~63 `(MAC / Key) Mac from the host`。响应 EHS：4~5 `0300h`；6~21 `Copy of Nonce`；22~25 `New Counter Value`；26~27 `Address`；28~29 `Block Count`（图中 `0000h`）；30~31 `Result Code`；32~63 `MAC from the device`。

设备侧校验顺序（依 §12.4.7.4.3）: 1) write counter 是否过期 → 2) Address 是否 ≥ 目标 RPMB region 大小 → 3) Address + Advanced RPMB Block Count 是否 > 目标 RPMB region 大小 → 4) Advanced RPMB Block Count 是否 > bRPMB_ReadWriteSize → 5) 计算 MAC（request type、Advanced RPMB Block Count、write counter、address、data）并与请求 MAC 比对 → 6) 请求 write counter 与器件内 write counter 比对 → 7) 认证通过后写入数据并将 write counter 加 1

结果码（§12.4.7.4.3）: write counter 过期 → `Write failure, write counter expired`（0085h）；地址越界 → `Address failure`（0004h）；Block Count > bRPMB_ReadWriteSize → `General failure`（0001h）；MAC 不符 → `Authentication failure`（0002h）；counter 不一致 → `Counter failure`（0003h）；写失败 → `Write failure`（0005h）；以上任一失败均不写入 RPMB data area。

备注:
- Advanced RPMB Block Count > 1 时 MAC 包含在 RESPONSE UPIU 中（§12.4.7.4.3）。
- 与配对图 Figure 12.7（Normal RPMB Mode）的差异：Normal 模式用 512B RPMB data frame（Block Count = data size / 256）经 DATA OUT UPIU 传递且响应需另发 SECURITY PROTOCOL IN 读取；Advanced 模式用 Advanced RPMB Block Count，RPMB data 走 DATA OUT UPIU 的 Data Segment（4KB 倍数，`Total EHS length = 00h`），响应类型 0300h 直接由 Response UPIU 的 EHS field 返回，无独立 Result read 阶段。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.18 — Authenticated Data Read Flow (in Advanced RPMB Mode)

- 图号: Figure 12.18
- 类型: 流程图
- 所属章节: 12.4.7.4
- 图片: images/fig-12-18.png
- PDF 页: 353（该图跨页，续页 354；图片只截取首页，续页内容见正文）
- 人工校对: 已校对（Trae 依正文 §12.4.7.4.4 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。箭头方向已视读确认（CMD UPIU 右向，Data in UPIU / Response UPIU 左向；`LOOP` 框表示可重复）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Host → Device | `CMD UPIU`（`Security Protocol In (with EHS field)`；OPERATION CODE = A2h；`Total EHS length (02h)`；`TRANSFER LENGTH`；INC_512 = 0） | §12.4.7.4.4 |
| 2 | 2（`LOOP`） | Device → Host | `Data in UPIU`（`Total EHS length (00h)`；Data Segment 中为 `Adv. RPMB Data[0]` … `Adv. RPMB Data[Length-1]`） | §12.4.7.4.4 |
| 3 | 3 | Device → Host | `Response UPIU`（`with EHS field`；EHS 中 Req./Resp. = 0400h、`Copy of the Nonce`、`Address`、`Advanced RPMB Block Count`、`Result Code`、`MAC from the device`） | §12.4.7.4.4 |

EHS field 内容（图右侧 COMMAND UPIU 表，逐字转录）: 0~3 `EHS Header`；4~5 `(Req./Resp. Message Type) 0004h`；6~21 `(Nonce) Nonce from the host`；22~25 `(Write Counter) 0...00h`；26~27 `(Address / LUN) Address`；28~29 `(Block Count) Advanced RPMB Block Count`；30~31 `(Result) 0000h`；32~63 `(MAC / Key) 0...00h`。响应 EHS：4~5 `0400h`；6~21 `Copy of the Nonce`；22~25 `0...00h`；26~27 `Address`；28~29 `Advanced RPMB Block Count`；30~31 `Result Code`；32~63 `MAC from the device`。

设备侧校验顺序（依 §12.4.7.4.4）: 1) Address 是否 ≥ 目标 RPMB region 大小 → 2) Address + Advanced RPMB Block Count 是否 > 目标 RPMB region 大小 → 3) Advanced RPMB Block Count 是否 > bRPMB_ReadWriteSize → 4) 取数据后依 response type、nonce、address、data、result 计算 MAC

结果码（§12.4.7.4.4）: 地址越界 → `Address failure`（0004h/0084h），读出的数据无效；Block Count > bRPMB_ReadWriteSize → `General failure`（0001h）；MAC 计算失败 → `Authentication failure`（0002h/0082h）；读取失败 → `Read failure`（0006h/0086h）；其他错误 → `General failure`（0001h/0081h）。

备注:
- Advanced RPMB Block Count > 1 时 MAC 只包含在 RESPONSE UPIU 中（§12.4.7.4.4）。
- 与配对图 Figure 12.8（Normal RPMB Mode）的差异：Normal 模式请求走 SECURITY PROTOCOL OUT（B5h）并经 READY TO TRANSFER / DATA OUT UPIU 传递 Request（0004h），数据经 DATA IN UPIU（512B × Block Count）传输；Advanced 模式请求直接走 SECURITY PROTOCOL IN（A2h，EHS 中 0004h、Advanced RPMB Block Count），数据经 DATA IN UPIU 的 Data Segment（4KB 倍数，`Total EHS length = 00h`）传输，响应（0400h）在 Response UPIU 的 EHS field 中返回，没有独立的 SPO 请求阶段与 READY TO TRANSFER / DATA OUT UPIU。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.19 — Authenticated Secure Write Protect Configuration Block Write Flow (in Advanced RPMB Mode)

- 图号: Figure 12.19
- 类型: 流程图
- 所属章节: 12.4.7.4
- 图片: images/fig-12-19.png
- PDF 页: 356（该图跨页，续页 357、358；图片只截取首页，续页内容见正文）
- 人工校对: 已校对（Trae 依正文 §12.4.7.4.5 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。箭头方向已视读确认（CMD UPIU / DATA Out UPIU 右向，Ready To Transfer UPIU / Response UPIU 左向）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Host → Device | `CMD UPIU`（`Security Protocol Out (with EHS field)`；OPERATION CODE = B5h；`Total EHS length (02h)`；`ALLOCATION LENGTH`；INC_512 = 0） | §12.4.7.4.5 |
| 2 | 2 | Device → Host | `Ready To Transfer UPIU` | §12.4.7.1 |
| 3 | 3 | Host → Device | `DATA Out UPIU`（单条 RPMB message data frame，Data 字段为 Secure Write Protect Configuration Block） | §12.4.7.4.5 |
| 4 | 4 | Device → Host | `Response UPIU`（`with EHS field`；EHS 中 Req./Resp. = 0600h、`Copy of Nonce`、`New Counter Value`、`Result Code`、`MAC from the device`） | §12.4.7.4.5 |

EHS field 内容（图右侧 COMMAND UPIU 表，逐字转录）: 0~3 `EHS Header`；4~5 `(Req./Resp. Message Type) 0006h`；6~21 `(Nonce) Nonce from the host`；22~25 `(Write Counter) Current counter Value`；26~27 `(Address / LUN) LUN`；28~29 `(Block Count) 0001h`；30~31 `(Result) 0000h`；32~63 `(MAC / Key) Mac from the host`。响应 EHS：4~5 `0600h`；22~25 `New Counter Value`。

设备侧校验顺序（依 §12.4.7.4.5）: 1) write counter 是否过期 → 2) 计算 MAC（request type、Advanced RPMB Block Count、write counter、address、data）并与请求 MAC 比对 → 3) 请求 write counter 与器件内 write counter 比对 → 4) LUN 是否有效（≤ bMaxNumberLU、bLUEnable ≠ 00h，且与 EHS 中 Advanced RPMB Meta Information 的 LUN 一致）→ 5) bLUWriteProtect 是否为 0 → 6) DATA LENGTH 是否为 0/16/32/48/64 之一、Secure Write Protect entry 的 LOGICAL BLOCK ADDRESS（+ NUMBER OF LOGICAL BLOCKS）是否超出 LU 容量、entry 之间是否重叠、Secure Write Protect 区域总数是否超出 bNumSecureWPArea → 7) 全部通过后覆写 Secure Write Protect Configuration Block 并将 write counter 加 1

结果码（§12.4.7.4.5）: write counter 过期 → `Write failure, write counter expired`（0085h）；MAC 不符 → `Authentication failure`（0002h）；counter 不一致 → `Counter failure`（0003h）；bLUWriteProtect ≠ 0 → `Secure Write Protection not applicable`（000Ah）；参数非法 → `Invalid Secure Write Protect Block Configuration parameter`（0009h）；其他错误 → `Secure Write Protect Configuration Block access failure`（0008h）；非 RPMB region 0 发起 → `General failure`（0001h）；上述任一失败均不更新 Secure Write Protect Configuration Block。

备注:
- 本操作仅由 RPMB region 0 支持；正文要求 INC_512 = 0 且 TRANSFER LENGTH = 4096（图中 CDB 字节 6~9 标注为 `ALLOCATION LENGTH`），否则命令以 CHECK CONDITION status（ILLEGAL REQUEST / INVALID FIELD IN CDB）终止。
- 图跨页（PDF 页 356，续页 357、358），图片只截取首页。
- 与配对图 Figure 12.9（Normal RPMB Mode）的差异：Normal 模式用 512B RPMB data frame、Block Count = 0001h 并经 DATA OUT UPIU 传递，响应需另发 SECURITY PROTOCOL IN 读取；Advanced 模式把请求 0006h / 响应 0600h 全部放进 EHS field，Secure Write Protect Configuration Block 经 DATA OUT UPIU 的 4KB Data Segment 传递，响应直接由 Response UPIU 的 EHS field 返回（无独立 Result read 阶段）。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.20 — Authenticated Secure Write Protect Configuration Block Read Flow (in Advanced RPMB Mode)

- 图号: Figure 12.20
- 类型: 流程图
- 所属章节: 12.4.7.4
- 图片: images/fig-12-20.png
- PDF 页: 360（该图跨页，续页 361；图片只截取首页，续页内容见正文）
- 人工校对: 已校对（Trae 依正文 §12.4.7.4.6 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。箭头方向已视读确认（CMD UPIU 右向，Data in UPIU / Response UPIU 左向；本流程无 `LOOP` 框，仅一条 DATA IN UPIU）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Host → Device | `CMD UPIU`（`Security Protocol In (with EHS field)`；OPERATION CODE = A2h；`Total EHS length (02h)`；`TRANSFER LENGTH`；INC_512 = 0） | §12.4.7.4.6 |
| 2 | 2 | Device → Host | `Data in UPIU`（`Total EHS length (00h)`；Data Segment：`LUN`、`DATA LENGTH`、`Reserved`、`Secure Write Protect Entry 0` … `Secure Write Protect Entry 3`、`Reserved ("0" padding)`） | §12.4.7.4.6 |
| 3 | 3 | Device → Host | `Response UPIU`（`with EHS field`；EHS 中 Req./Resp. = 0700h、`Copy of the Nonce`、`LUN`、`Result Code`、`MAC from the device`） | §12.4.7.4.6 |

EHS field 内容（图右侧 COMMAND UPIU 表，逐字转录）: 0~3 `EHS Header`；4~5 `(Req./Resp. Message Type) 0007h`；6~21 `(Nonce) Nonce from the host`；22~25 `(Write Counter) 0...00h`；26~27 `(Address / LUN) LUN`；28~29 `(Block Count) 0001h`；30~31 `(Result) 0000h`；32~63 `(MAC / Key) 0...00h`。响应 EHS：4~5 `0700h`；6~21 `Copy of the Nonce`；22~25 `0...00h`；26~27 `LUN`；28~29 `0001h`；30~31 `Result Code`；32~63 `MAC from the device`。

结果码（§12.4.7.4.6）: LUN 无效（> bMaxNumberLU 或 bLUEnable = 00h）→ `Invalid Secure Write Protect Block Configuration parameter`（0009h/0089h）；bLUWriteProtect ≠ 0 → `Secure Write Protection not applicable`（000Ah/008Ah）；MAC 计算失败 → `Authentication failure`（0002h/0082h）；取数据失败或其他错误 → `Secure Write Protect Configuration Block access failure`（0008h/0088h）；非 RPMB region 0 发起 → `General failure`（0001h/0081h）。

备注:
- 本操作仅由 RPMB region 0 支持；正文要求 INC_512 = 0 且 TRANSFER LENGTH = 4096，否则命令以 CHECK CONDITION status（ILLEGAL REQUEST / INVALID FIELD IN CDB）终止；返回的 Secure Write Protect Configuration Block 针对 LUN 字段指定的 logical unit。
- 图跨页（PDF 页 360，续页 361），图片只截取首页。
- 与配对图 Figure 12.10（Normal RPMB Mode）的差异：Normal 模式请求走 SECURITY PROTOCOL OUT（B5h）经 READY TO TRANSFER / DATA OUT UPIU 传递（Block Count = 0001h），再以 SECURITY PROTOCOL IN 读回 512B 响应；Advanced 模式请求直接走 SECURITY PROTOCOL IN（A2h，EHS 中 0007h、Advanced RPMB Block Count = 0001h、Address = LUN），Secure Write Protect Configuration Block 经 DATA IN UPIU 的 4KB Data Segment 传递，响应 0700h 在 Response UPIU 的 EHS field 中返回，没有 SPO 请求阶段与 READY TO TRANSFER / DATA OUT UPIU。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.21 — RPMB Purge Enable Flow (in Advanced RPMB Mode)

- 图号: Figure 12.21
- 类型: 流程图
- 所属章节: 12.4.7.4
- 图片: images/fig-12-21.png
- PDF 页: 363
- 人工校对: 已校对（Trae 依正文 §12.4.7.4.7 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。箭头方向已视读确认（CMD UPIU 右向，Response UPIU 左向）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Host → Device | `CMD UPIU`（`Security Protocol Out (with EHS field)`；OPERATION CODE = B5h；`Total EHS length (02h)`；`TRANSFER LENGTH`；INC_512 = 0） | §12.4.7.4.7 |
| 2 | 2 | Device → Host | `Response UPIU`（`with EHS field`；器件准备好开始 purge 时返回 GOOD status，与 purge 是否成功无关；EHS 中 Req./Resp. = 0800h、`Copy of Nonce`、`New Counter Value`、`Result Code`、`MAC from the device`） | §12.4.7.4.7 |

EHS field 内容（图右侧 COMMAND UPIU 表，逐字转录）: 0~3 `EHS Header`；4~5 `(Req./Resp. Message Type) 0008h`；6~21 `(Nonce) Nonce from Host`；22~25 `(Write Counter) Current counter Value`；26~27 `(Address / LUN) 0000h`；28~29 `(Block Count) 0000h`；30~31 `(Result) 0000h`；32~63 `(MAC / Key) Mac from the host`。响应 EHS：4~5 `0800h`；6~21 `Copy of Nonce`；22~25 `New Counter Value`；26~27 `0000h`；28~29 `0000h`；30~31 `Result Code`；32~63 `MAC from the device`。

设备侧校验顺序（图中未画出，依正文补注）: 1) write counter 是否过期 → 2) 计算 MAC 并与请求 MAC 比对 → 3) 认证通过后在目标 RPMB Region 上发起 RPMB Purge → 4) RPMB Purge Enable Request Message 成功完成时在 RPMB Purge Enable Response 中更新 write counter（§12.4.7.4.7）

结果码（§12.4.7.4.7）: write counter 过期 → `Write failure, write counter expired`（0085h）且不发起 purge；MAC 不符 → `Authentication failure`（0002h）且不发起 purge；未收到 GOOD status → 应报告 general failure 错误。

备注:
- purge 的成功与否不能由本流程得知，须由 RPMB Purge Status Read（Figure 12.22）查询（§12.4.7.4.7）。
- 与配对图 Figure 12.11（Normal RPMB Mode）的差异：Normal 模式需 SPO（B5h，Expected Data Transfer Length = 512，经 READY TO TRANSFER / DATA OUT UPIU）+ 独立 SPI 两个阶段才能取回 0800h 响应；Advanced 模式只有一条 SPO 与一条 Response UPIU，Request（0008h）与 Response（0800h）全部封装在 CMD UPIU / Response UPIU 的 EHS field（`Total EHS length = 02h`），没有 READY TO TRANSFER / DATA OUT / DATA IN UPIU，也没有独立的 SPO 响应读取阶段（Table 12.22：RPMB Purge Enable response 的 Adv. RPMB 值为 N/A）。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.22 — RPMB Purge Status Read Flow (in Advanced RPMB Mode)

- 图号: Figure 12.22
- 类型: 流程图
- 所属章节: 12.4.7.4
- 图片: images/fig-12-22.png
- PDF 页: 365（该图跨页，续页 366、367；图片只截取首页，续页内容见正文）
- 人工校对: 已校对（Trae 依正文 §12.4.7.4.8 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。箭头方向已视读确认（CMD UPIU 右向，Data in UPIU / Response UPIU 左向）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Host → Device | `CMD UPIU`（`Security Protocol In (with EHS field)`；OPERATION CODE = A2h；`Total EHS length (02h)`；`TRANSFER LENGTH`；INC_512 = 0） | §12.4.7.4.8 |
| 2 | 2 | Device → Host | `Data in UPIU`（`Total EHS length (00h)`；Data Segment 为 RPMB Purge Response Packet，含 purge status） | §12.4.7.4.8 |
| 3 | 3 | Device → Host | `Response UPIU`（`with EHS field`；EHS 中 Req./Resp. = 0900h、`Copy of Nonce`、`0...00h`、`0000h`、`0001h`、`Result Code`、`MAC from the device`） | §12.4.7.4.8 |

EHS field 内容（图右侧 COMMAND UPIU 表，逐字转录）: 0~3 `EHS Header`；4~5 `(Req./Resp. Message Type) 0009h`；6~21 `(Nonce) Nonce from Host`；22~25 `(Write Counter) 0...00h`；26~27 `(Address / LUN) 0000h`；28~29 `(Block Count) 0001h`；30~31 `(Result) 0000h`；32~63 `(MAC / Key) 0...00h`。响应 EHS：4~5 `0900h`；6~21 `Copy of Nonce`；22~25 `0...00h`；26~27 `0000h`；28~29 `0001h`；30~31 `Result Code`；32~63 `MAC from the device`。

Purge status 取值（图内文字，与 §12.4.7.4.8 一致）: `00 – RPMB Purge not initiated (reset value)`；`01 – RPMB Purge in progress`；`02 – RPMB Purge successfully completed`；`03 – RPMB Purge general failure`；`If a GOOD status is not returned, a general failure error should be reported.`

备注:
- Advanced 模式由 SECURITY PROTOCOL IN 轮询 purge 状态，Request（0009h，含 `Nonce from Host`）在 EHS field 中传递，purge status 经 DATA IN UPIU 的 RPMB Purge Response Packet 返回（§12.4.7.4.8）。
- 图跨页（PDF 页 365，续页 366、367），图片只截取首页。
- 与配对图 Figure 12.12（Normal RPMB Mode）的差异：Normal 模式需 SPO（B5h，Expected Data Transfer Length = 512，经 READY TO TRANSFER / DATA OUT UPIU 传 0009h）+ 独立 SPI（A2h）两个阶段，且 purge status 在 512B 响应 data frame 的 Data 字段（`RPMB Purge Response`）中返回；Advanced 模式只用一条 SPI（A2h，Block Count = 0001h），状态经 DATA IN UPIU 返回。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.23 — Authenticated Vendor Specific Command Request Flow (in Advanced RPMB Mode)

- 图号: Figure 12.23
- 类型: 流程图
- 所属章节: 12.4.7.4
- 图片: images/fig-12-23.png
- PDF 页: 368（该图跨页，续页 369、370；图片只截取首页，续页内容见正文）
- 人工校对: 已校对（Trae 依正文 §12.4.7.4.9 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。箭头方向已视读确认（CMD UPIU / DATA Out UPIU 右向，Ready To Transfer UPIU / Response UPIU 左向；`LOOP` 框表示可重复）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Host → Device | `CMD UPIU`（`Security Protocol Out (with EHS field)`；OPERATION CODE = B5h；`Total EHS length (02h)`；`ALLOCATION LENGTH (RPMB Data Size)`；INC_512 = 0） | §12.4.7.4.9 |
| 2 | 2（`LOOP`） | Device → Host | `Ready To Transfer UPIU` | §12.4.7.1 |
| 3 | 3（`LOOP`） | Host → Device | `DATA Out UPIU`（`Total EHS length (00h)`；Data Segment 为 vendor specific command 数据） | §12.4.7.4.9 |
| 4 | 4 | Device → Host | `Response UPIU`（`with EHS field`；EHS 中 Req./Resp. = 0300h、`Copy of Nonce`、`New Counter Value`、`Address`、`Result Code`、`MAC from the device`） | §12.4.7.4.9 |

EHS field 内容（图右侧 COMMAND UPIU 表，逐字转录）: 0~3 `EHS Header`；4~5 `(Req./Resp. Message Type) 0010h`（同一行并列出响应类型 `0003h`）；6~21 `(Nonce) Nonce from the host`；22~25 `(Write Counter) Current counter Value`；26~27 `(Address / LUN) Address`（图中另标 `0000h`）；28~29 `(Block Count) Advanced RPMB Block Count`；30~31 `(Result) 0000h`；32~63 `(MAC / Key) Mac from the host`。响应 EHS：4~5 `1000h`/`0300h`；6~21 `Copy of Nonce`；22~25 `New Counter Value`；26~27 `Address`；28~29 `0000h`；30~31 `Result Code`；32~63 `MAC from the device`。

设备侧校验顺序（依 §12.4.7.4.9）: 1) write counter 是否过期 → 2) 计算 MAC 并与请求 MAC 比对 → 3) 认证通过后发起 vendor specific command → 4) Vendor Specific Command Request Message 成功完成时 write counter 递增

结果码（§12.4.7.4.9）: write counter 过期 → `Write failure, write counter expired`（0085h）且不发起操作；MAC 不符 → `Authentication failure`（0002h）且不发起操作。

备注:
- vendor specific command 的成功与否不能由本流程得知，须由 Authenticated Vendor Specific Command Status Read（Figure 12.24）查询（§12.4.7.4.9）。
- 图跨页（PDF 页 369，续页 370），图片只截取首页；正文中另有一份同名的内嵌表格（Host / Device 泳道 + CMD UPIU Security Protocol Out / LOOP Ready To Transfer UPIU + DATA Out UPIU / Response UPIU），与图面一致。
- 与配对图 Figure 12.13（Normal RPMB Mode）的差异：Normal 模式用 SPO（B5h，Expected Data Transfer Length = 512 × Block Count）经 DATA OUT UPIU 传 512B RPMB data frame，Block Count 为 256B 块数，且响应（0300h）需另发 SPO 阶段读取；Advanced 模式把请求 0010h / 响应 0300h 放进 EHS field，Block Count 为 Advanced RPMB Block Count，数据经 DATA OUT UPIU 的 4KB Data Segment 传递。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。



## Figure 12.24 — Authenticated Vendor Specific Command Status Read Request Flow (in Advanced RPMB Mode)

- 图号: Figure 12.24
- 类型: 流程图
- 所属章节: 12.4.7.4
- 图片: images/fig-12-24.png
- PDF 页: 371（该图跨页，续页 372、373；图片只截取首页，续页内容见正文）
- 人工校对: 已校对（Trae 依正文 §12.4.7.4.10 编号步骤核对 2026-09-24）

### 内容

参与方（泳道）: `Host` | `Device`

消息序列（已依正文与图片校正，2026-09-24）: 见下表。箭头方向已视读确认（CMD UPIU 右向，Data in UPIU / Response UPIU 左向；`LOOP` 框表示可重复）。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Host → Device | `CMD UPIU`（`Security Protocol In (with EHS field)`；OPERATION CODE = A2h；`Total EHS length (02h)`；`TRANSFER LENGTH`；INC_512 = 0） | §12.4.7.4.10 |
| 2 | 2（`LOOP`） | Device → Host | `Data in UPIU`（`Total EHS length (00h)`；Data Segment 为 vendor specific command 数据） | §12.4.7.4.10 |
| 3 | 3 | Device → Host | `Response UPIU`（`with EHS field`；EHS 中 Req./Resp. = 1100h、`Copy of the Nonce`、`Address`、`Advanced RPMB Block Count`、`Status`、`MAC from the device`） | §12.4.7.4.10 |

EHS field 内容（图右侧 COMMAND UPIU 表，逐字转录）: 0~3 `EHS Header`；4~5 `(Req./Resp. Message Type) 0011h`（同一行并列出响应类型 `0004h`）；6~21 `(Nonce) Nonce from the host`；22~25 `(Write Counter) 0...00h`；26~27 `(Address / LUN) Address`（图中另标 `0000h`）；28~29 `(Block Count) Advanced RPMB Block Count`；30~31 `(Result) 0000h`；32~63 `(MAC / Key) 0...00h`。响应 EHS：4~5 `1100h`/`0400h`；6~21 `Copy of the Nonce`；22~25 `0...00h`；26~27 `Address`（图中另标 `0000h`）；28~29 `Advanced RPMB Block Count`；30~31 `Status`/`Result Code`；32~63 `MAC from the device`。

Vendor command status 取值（§12.4.7.4.10）: `00 – Vendor Specific Command not initiated (reset value)`；`01 – Vendor Specific Command in progress`；`02 – Vendor Specific Command completed`；`03 – Vendor Specific Command general failure`；该值在 Authenticated Vendor Specific Command Status Response UPIU 的 Result 字段返回。

备注:
- 图跨页（PDF 页 371，续页 372、373），图片只截取首页；正文中另有一份同名的内嵌表格（Host / Device 泳道 + CMD UPIU Security Protocol In / Data in UPIU LOOP / Response UPIU），与图面一致。
- 与配对图 Figure 12.14（Normal RPMB Mode）的差异：Normal 模式的 Status Read 需 SPO（B5h，经 READY TO TRANSFER / DATA OUT UPIU 传 0011h）+ 独立 SPI（A2h）两个阶段，Block Count 为 256B 块数；Advanced 模式只用一条 SPI（A2h，EHS 中 0011h、Advanced RPMB Block Count），状态经 DATA IN UPIU 返回，响应 1100h 在 Response UPIU 的 EHS field 中返回。
- 类型字段标注为「流程图」，实际为带泳道的消息序列图，依约束未改类型字段。


