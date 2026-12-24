# JESD220G — 图表结构化描述（分片 3/3：ufs-spec-jesd220g-p3）

> 拆分说明：本文件仅包含本分片所含图片对应的图表描述（27/100 张）；其他图表位于同规范的其他分片 Skill。

本文件把 PDF 中的图（矢量图/位图）转成可检索的结构化文本。图片本身对文本检索不可见，
状态机、时序图、流程图里的知识只有落到这里才进入语料。

**生成方式**：每条描述由「图题 + 图框内的印刷文字（PDF 文本层按阅读顺序提取）+ 所属章节」
程序化合成。图内文字是逐字转录、无损的；但**箭头方向、分支条件、时序先后无法从文本层
取得**，因此每条都标注 `未校对`，其转换/流向语义在 `ufs-support-expert` 中只会作为
【推断】/【待确认】输出，除非正文有对应的状态转换表或时序表印证（有表以表为准）。


## Figure 13.1 — UFS System Diagram

- 图号: Figure 13.1
- 类型: 结构图
- 所属章节: 13.1.1-13.1.3
- 图片: images/fig-13-1.png
- PDF 页: 374
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host SOC |
| 2 | Host |
| 3 | DRAM |
| 4 | CPU |
| 5 | Controller |
| 6 | UFS Host |
| 7 | UFS |
| 8 | Controller |
| 9 | Device |
| 10 | Downstream communication |
| 11 | Upstream communication |



## Figure 13.2 — Example of UFS Device Memory Organization for Boot

- 图号: Figure 13.2
- 类型: 结构图
- 所属章节: 13.1.1-13.1.3
- 图片: images/fig-13-2.png
- PDF 页: 376
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Logical unit 0 |
| 2 | Logical unit 1 à |
| 3 | BOOT well known |
| 4 | Boot LU A |
| 5 | logical unit |
| 6 | Logical unit 2 |
| 7 | Logical unit 3 |
| 8 | bBootLunID in Unit Descriptors |
| 9 | Logical unit 4à |
| 10 | LU |
| 11 | Value |
| 12 | Description |
| 13 | Boot LU B |
| 14 | 00h |
| 15 | Disabled |
| 16 | Logical unit 5 |
| 17 | 01h |
| 18 | Boot LU A |
| 19 | 00h |
| 20 | Disabled |
| 21 | Logical unit 6 |
| 22 | 00h |
| 23 | Disabled |
| 24 | 02h |
| 25 | Boot LU B |
| 26 | Logical unit 7 |
| 27 | 00h |
| 28 | Disabled |
| 29 | REPORT LUN well |
| 30 | 00h |
| 31 | Disabled |
| 32 | known logical unit |
| 33 | 00h |
| 34 | Disabled |
| 35 | DEVICE well known |
| 36 | logical unit |
| 37 | bBootLunEn = 01h. ”Boot LU A” is the active logical unit for boot. |
| 38 | RPMB well known |
| 39 | Therefore, the logical unit 1 is mapped onto the Boot well known |
| 40 | logical unit |
| 41 | logical unit (W-LUN=30h, LUN field in UPIU = B0h). |



## Figure 13.3 — Device Initialization and Boot Procedure Sequence Diagram

- 图号: Figure 13.3
- 类型: 时序图
- 所属章节: 13.1.1-13.1.3
- 图片: images/fig-13-3.png
- PDF 页: 379
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

参与方: UFS Host（左泳道）、UFS Device（右泳道）。图顶部有一条横跨两条泳道的复位事件横条；图右侧为各阶段文字注记；图中用标有 "Opt." 的框圈出可选阶段。

前置状态: Power-on Reset / HW Reset / EndPointReset；No active tasks in the device；UFS Descriptors, Attributes and Flags set to their default value；UniPro attributes reset。

时序（已依正文校正，2026-09-24）: 见下表。消息顺序与阶段划分依 §13.1.3.1 a)–e)（含 b) 内 1)–6)）、§13.1.3.2、§13.1.3.3 与 Table 13.2（各初始化阶段的有效 UPIU / SCSI 命令）逐条交叉核对。

| # | 时刻/顺序 | 事件 | 依据 |
|---|---|---|---|
| 1 | 1（双方） | Power-on Reset / HW Reset / EndPointReset 发生，同时作用于 UFS Host 与 UFS Device；此时器件内无活动任务，UFS Descriptors/Attributes/Flags 与 UniPro attributes 均复位为默认值 | 图 13.3、§13.1.3.1、Table 13.2（Before Initialization）、Table 7.2、Table 7.3 |
| 2 | 2（双方） | M-PHY layer initialization：LS-LSS 时两侧 M-PHY 层初始化后应达到 PWM-G1 speed gear；HS-LSS 时应达到 HS-G1 speed gear | 图 13.3、§13.1.3.1 a)、Table 13.2（UIC Layer Initialization Phase） |
| 3 | 3（双方） | UniPro Boot sequence and Attributes configuration：DME_RESET.req → 等 DME_RESET.cnf_L → DME_ENABLE.req → 等 DME_ENABLE.cnf_L → DME_LINKSTARTUP.req（多相握手）→ 等 DME_LINKSTARTUP.cnf_L；此后 Host 可用 DME 原语配置 Link Attributes（Gear、HS Series、Rx/Tx PWM Mode） | 图 13.3、§13.1.3.1 b)、§13.1.3.1 d)、Table 13.2 |
| 4 | 4 | Host → Device：NOP OUT UPIU（Host 发出单个 NOP OUT UPIU，用于确认器件 UTP 层就绪） | 图 13.3、§13.1.3.1 c)、Table 13.2（UTP Layer Initialization Phase） |
| 5 | 5 | Device → Host：NOP IN UPIU（Host 等待直至收到 NOP IN UPIU，收到即确认器件 UTP 层可执行 UTP 事务） | 图 13.3、§13.1.3.1 c)、Table 13.2 |
| 6 | 6（Opt.） | Host → Device：Query Request (READ DESCRIPTOR)——读取 Device Descriptor：bDeviceClass/bDeviceSubClass = Mass Storage Bootable Device、bBootEnable = Boot process enabled、bBootLunEn = LU configured for Boot、bBootSeqID = RFU | 图 13.3、§13.1.3.1 e)、Table 13.2（Boot W-LU Ready Phase） |
| 7 | 7（Opt.） | Device → Host：Query Response (Device Descriptor)；该操作可选，且仅当 bDescrAccessEn = 01h 时允许 | 图 13.3、§13.1.3.1 e)、Table 13.2 NOTE1 |
| 8 | 8（Opt.） | Host → Device：TEST UNIT READY (Boot LU)——检查 Boot W-LU 是否可访问；若 Host 不读取 Boot W-LU，则本操作可选 | 图 13.3、§13.1.3.2、Table 13.2 |
| 9 | 9（Opt.） | Device → Host：Status——器件先以 UNIT ATTENTION / CHECK CONDITION 状态报告，随后清除该 LU 上已建立的 UAC | 图 13.3、§13.1.3.2、§10.8.7、Table 10.66 |
| 10 | 10（Opt.） | Host → Device：SCSI READ (Boot LU)——Host 以一条或多条 SCSI READ 命令从 Boot well known logical unit 读取 boot code | 图 13.3、§13.1.3.2、Table 13.2 |
| 11 | 11（Opt.） | Device → Host：DATA——boot code 在 Upstream Link 上返回 | 图 13.3、§13.1.3.2 |
| 12 | 12（Opt.） | Device → Host：Status | 图 13.3、§13.1.3.2 |
| 13 | 13（Opt.） | Host → Device：READ BUFFER (Boot LU)——可发多条 READ BUFFER（Mode 1Ch）命令，用于在器件完成初始化前读取器件 error log | 图 13.3、Table 13.2（Boot W-LU Ready Phase：READ BUFFER 为有效命令） |
| 14 | 14（Opt.） | Device → Host：DATA（READ BUFFER 的数据返回） | 图 13.3、Table 13.2 |
| 15 | 15（Opt.） | Device → Host：Status | 图 13.3、Table 13.2 |
| 16 | 16 | Host → Device：Query Request (SET FLAG fDeviceInit)——Host 置 fDeviceInit 标志，通知器件可以完成初始化 | 图 13.3、§13.1.3.3、Table 13.2（Application Layer Initialization Phase） |
| 17 | 17 | Device → Host：Query Response | 图 13.3、§13.1.3.3、Table 13.2 |
| 18 | 18 | Host → Device：Query Request (READ FLAG fDeviceInit)——Host 轮询 fDeviceInit 以确认初始化完成 | 图 13.3、§13.1.3.3、Table 13.2 |
| 19 | 19 | Device → Host：Query Response (fDeviceInit)——初始化结束时器件将 fDeviceInit 复位（置 0） | 图 13.3、§13.1.3.3、Table 13.2 |
| 20 | 20 | 器件初始化完成（Device initialization completed Phase）：此后器件可接受任意受支持的 UPIU 与 SCSI 命令 | §13.1.3.3、Table 13.2 |

备注:
- 依据类型说明：本条以正文 §13.1.3.1 a)–e)（含 b) 内 1)–6) 编号步骤）、§13.1.3.2、§13.1.3.3 为准，并以 Table 13.2（Valid UPIUs and SCSI Commands for Each Initialization Phase）逐阶段交叉核对；图片用于确认消息顺序、箭头方向与 Opt. 框范围。
- 箭头方向（图片视读）：Host → Device 为请求（NOP OUT、Query Request、TEST UNIT READY、SCSI READ、READ BUFFER），Device → Host 为响应（NOP IN、Query Response、Status、DATA）；图中请求画实线、响应画虚线。
- 图中标 "Opt." 的框共 3 处：READ DESCRIPTOR 组（第 6–7 行）、TEST UNIT READY + SCSI READ 组（第 8–12 行）、READ BUFFER 组（第 13–15 行）。末尾 READ FLAG fDeviceInit 组虽画为虚线框，但图内未标 "Opt."，故第 18–19 行未标 Opt.。
- 第 9 行 UAC 语义以 §10.8.7 / Table 10.66 为据；图内注记原文为 "The device clears established UAC after the device reports UNIT ATTENTION with CHECK CONDITION status to the host."，§13.1.3 正文无对应文字。
- Table 13.2 的 Boot Transfer 行还允许 INQUIRY、REQUEST SENSE、READ (6)/(10)/(16)（NOTE3：READ (16) 支持可选）；图 13.3 只画 TEST UNIT READY、SCSI READ、READ BUFFER，属图的简化，不构成冲突。
- 无冲突点。类型字段「时序图」判定恰当。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | No active tasks in the device |
| 2 | UFS Host |
| 3 | UFS Device |
| 4 | UFS Descriptors, Attributes and |
| 5 | Flags set to their default value |
| 6 | UniPro attributes reset |
| 7 | Power-on Reset / HW Reset / EndPointReset |
| 8 | In case of LS-LSS, M-PHY layer initialization on |
| 9 | both sides shall lead to PWM-G1 speed gear. |
| 10 | In case of HS-LSS, M-PHY layer initialization on |
| 11 | both sides shall lead to HS-G1 speed gear. |
| 12 | UniPro Boot sequence and |
| 13 | Attributes configuration |
| 14 | NOP OUT |
| 15 | The host sends a NOP OUT UPIU. |
| 16 | The device responds with a NOP IN UPIU |
| 17 | NOP IN |
| 18 | UFS host queries the UFS device Descriptor |
| 19 | Opt. |
| 20 | • |
| 21 | bDeviceClass/bDeviceSubClass – Mass |
| 22 | Query Request(READ DESCRIPTOR) |
| 23 | Storage Bootable Device |
| 24 | • |
| 25 | bBootEnable – Boot process enabled |
| 26 | • |
| 27 | bBootLunEn – LU configured for Boot |
| 28 | • |
| 29 | bBootSeqID – RFU |
| 30 | Query Response (Device Descriptor) |
| 31 | This operation is optional and allowed only if |
| 32 | bDescrAccessEn is equal to one. |
| 33 | Opt. |
| 34 | The host issues a TEST UNIT READY to |
| 35 | TEST UNIT READY (Boot LU) |
| 36 | check if the Boot W-LU is operational. |
| 37 | This operation is optional if the host does |
| 38 | not read the Boot W-LU. |
| 39 | Status |
| 40 | The device clears established UAC after |
| 41 | the device reports UNIT ATTENTION with |
| 42 | CHECK CONDITION status to the host. |
| 43 | SCSI READ (Boot LU) |
| 44 | DATA |
| 45 | Host reads the boot code from the Boot well |
| 46 | known logical unit by issuing one or more |
| 47 | SCSI READ commands |
| 48 | Status |
| 49 | Opt. |
| 50 | READ BUFFER (Boot LU) |
| 51 | The host may issue multiple READ BUFFER |
| 52 | DATA |
| 53 | commands (Mode 1Ch) in order to read |
| 54 | device error log before device full |
| 55 | Status |
| 56 | initialization |
| 57 | Query Request (SET FLAG fDeviceInit) |
| 58 | The host enables the device initialization |
| 59 | completion by setting fDeviceInit flag. |
| 60 | Query Response |
| 61 | Query Request(READ FLAG fDeviceInit) |
| 62 | fDeviceInit flag is polled by the host to verify |
| 63 | the device initialization completion. |
| 64 | At the end of the initialization process, |
| 65 | Query Response (fDeviceInit) |
| 66 | fDeviceInit shall be reset by the device |



## Figure 13.4 — Example of UFS Device Memory Organization

- 图号: Figure 13.4
- 类型: 结构图
- 所属章节: 13.2.1-13.2.2
- 图片: images/fig-13-4.png
- PDF 页: 383
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Boot LU A |
| 2 | LUN = 0h |
| 3 | Logical unit 0 |
| 4 | LU size |
| 5 | Boot LU B |
| 6 | LUN = 1h |
| 7 | Logical unit 1 |
| 8 | LU size |
| 9 | Active LU for boot |
| 10 | Logical unit 3 |
| 11 | LU size |
| 12 | LUN = 3h |
| 13 | Logical unit 4 |
| 14 | LU size |
| 15 | LUN = 4h |
| 16 | Logical unit 7 |
| 17 | LU size |
| 18 | LUN = 7h |
| 19 | RPMB well known logical unit |
| 20 | LU size |
| 21 | W-LUN = 44h |



## Figure 13.5 — Physical Memory Resource State Machine

- 图号: Figure 13.5
- 类型: 状态机
- 所属章节: 13.4.5-13.4.7
- 图片: images/fig-13-5.png
- PDF 页: 400
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `Mapped`, `Deallocated`, `Removed from resource pool`

转换关系（已依正文校正，2026-09-24）: 见下表。有正文转换表者以表为准（§13.4.6.1.5 图题后的编号注 1)、2)、3) 即本图三条编号箭头的文字说明）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Deallocated | Mapped | 注 1)：WRITE 操作——物理内存资源由资源池映射到含有效数据的 LBA | §13.4.6.1.5 注 1) |
| 2 | Mapped | Deallocated | 注 2)：UNMAP（erase/discard）操作——资源从 LBA 解除映射并归还资源池，被解除映射资源中的残留数据失效 | §13.4.6.1.5 注 2) |
| 3 | Deallocated | Removed from resource pool | 注 3)：此前已置 fPhyResourceRemoval = 1 的器件重新初始化，部分物理内存资源从服务该逻辑地址空间的资源池中被移除 | §13.4.6.1.5 注 3)、§13.4.6.1.2 步骤 5)–7) |

备注:
- 箭头方向已视读确认：Deallocated → Mapped 标注 "WRITE"（编号 (1)）；Mapped → Deallocated 标注 "UNMAP"（编号 (2)）；Deallocated → Removed from resource pool 标注 "Device initialization with …"（编号 (3)）。
- 图内文字标注：`Deallocated` = "Initial state for UFS"（器件初始状态）；`Removed from resource pool` = "UFS definition outside SCSI"（SCSI 之外的 UFS 定义）。`Mapped` 与 `Deallocated` 两态在逻辑块 provisioning 状态机中亦有定义。
- 第 3 条转换完成后，qPhyMemResourceCount 由器件更新为资源池剩余量（因而小于 qLogicalBlockCount）；qLogicalBlockCount 与 READ CAPACITY 的 RETURNED LOGICAL BLOCK ADDRESS 保持不变（§13.4.6.1.2 步骤 7) 及 NOTE）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | “Removed from the Resource Pool” state. |
| 2 | Mapped |
| 3 | UNMAP |
| 4 | (2) |
| 5 | (1) |
| 6 | Removed from |
| 7 | Deallocated |
| 8 | resource pool |
| 9 | WRITE |
| 10 | (3) |
| 11 | UFS definition |
| 12 | Initial state for UFS |
| 13 | outside SCSI |
| 14 | Device initialization with |



## Figure 13.6 — Example of Data Status After a Power Failure During Reliable Write Operation

- 图号: Figure 13.6
- 类型: 结构图
- 所属章节: 13.4.5-13.4.7
- 图片: images/fig-13-6.png
- PDF 页: 401
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 4 Kbyte |
| 2 | NEW |
| 3 | OLD |
| 4 | NEW |
| 5 | OLD |
| 6 | NEW |
| 7 | OLD |
| 8 | 32 Kbyte |



## Figure 13.7 — Concept of WriteBooster Feature

- 图号: Figure 13.7
- 类型: 框图
- 所属章节: 13.4.18
- 图片: images/fig-13-7.png
- PDF 页: 417
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | (1) Write data in |
| 2 | WriteBooster mode |
| 3 | (3) Flush |
| 4 | WriteBooster |
| 5 | Normal |
| 6 | Buffer |
| 7 | Host |
| 8 | Storage |
| 9 | (SLC) |
| 10 | (2) Faster response |
| 11 | (e.g. TLC) |



## Figure 13.8 — Example of  “LU Dedicated Buffer” Mode Configuration

- 图号: Figure 13.8
- 类型: 结构图
- 所属章节: 13.4.18
- 图片: images/fig-13-8.png
- PDF 页: 418
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Figure 13.8 shows an example of device configuration with a 2 GB WriteBooster Buffer. |
| 2 | LU #0 |
| 3 | LU #1 |
| 4 | LU #2 |
| 5 | LU #3 |
| 6 | LU #4 |
| 7 | LU #5 |
| 8 | LU #6 |
| 9 | LU #7 |
| 10 | Write |
| 11 | Booster |
| 12 | Buffer |
| 13 | Configuration example |
| 14 | (2 GB) |
| 15 | bWriteBoosterBufferType: ‘0’ (LU dedicated type) |
| 16 | LU #1: dLUNumWriteBoosterBufferAllocUnit: 2 GB |
| 17 | Other LU’s dLUNumWriteBoosterBufferAllocUnit: 0 |



## Figure 13.9 — Example of  “shared buffer” Mode Configuration

- 图号: Figure 13.9
- 类型: 结构图
- 所属章节: 13.4.18
- 图片: images/fig-13-9.png
- PDF 页: 419
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | LU #31(1) |
| 2 | LU #0 |
| 3 | LU #1 |
| 4 | LU #2 |
| 5 | LU #3 |
| 6 | LU #4 |
| 7 | LU #5 |
| 8 | ... |
| 9 | Shared |
| 10 | Write |
| 11 | Booster |
| 12 | Configuration example |
| 13 | Buffer |
| 14 | - bWriteBoosterBufferType: ‘1’ (shared type) |
| 15 | (2 GB) |
| 16 | - dNumSharedWriteBoosterBufferAllocUnits: 2 GB |



## Figure 13.10 — (Example) Initiating a WriteBooster Buffer Resize Operation

- 图号: Figure 13.10
- 类型: 结构图
- 所属章节: 13.4.18
- 图片: images/fig-13-10.png
- PDF 页: 422
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Buffer size is not changed. |



## Figure 13.11 — (Example) Checking the Status of Resize Operation and Updated WriteBooster

- 图号: Figure 13.11
- 类型: 结构图
- 所属章节: 13.4.18
- 图片: images/fig-13-11.png
- PDF 页: 423
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | by the dNumSharedWriteBoosterBufferAllocUnits or dLUNumWriteBoosterBufferAllocUnits descriptor. |



## Figure 13.12 — Example of Barrier Operation

- 图号: Figure 13.12
- 类型: 结构图
- 所属章节: 13.4.19
- 图片: images/fig-13-12.png
- PDF 页: 426
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-13-12.png` 后补写。



## Figure 13.13 — Example of the Barrier between Commands with Simple Property

- 图号: Figure 13.13
- 类型: 结构图
- 所属章节: 13.4.19
- 图片: images/fig-13-13.png
- PDF 页: 427
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-13-13.png` 后补写。



## Figure 13.14 — Example of the Barrier Command between Commands with Different Properties

- 图号: Figure 13.14
- 类型: 结构图
- 所属章节: 13.4.19
- 图片: images/fig-13-14.png
- PDF 页: 427
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | high priority characteristic requires processing before normal priority(see [SAM]). |



## Figure 13.15 — Example of the Barrier Command between Commands with High Priorities

- 图号: Figure 13.15
- 类型: 结构图
- 所属章节: 13.4.19
- 图片: images/fig-13-15.png
- PDF 页: 427
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-13-15.png` 后补写。



## Figure 13.16 — Barrier Operation Scope (LU Level)

- 图号: Figure 13.16
- 类型: 波形图
- 所属章节: 13.4.19
- 图片: images/fig-13-16.png
- PDF 页: 428
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | recovered if only C1 and C2 that were issued to LU 0 can be recovered. |



## Figure 13.17 — (Example) Transition of bHIDState Attribute

- 图号: Figure 13.17
- 类型: 结构图
- 所属章节: 13.4.20
- 图片: images/fig-13-17.png
- PDF 页: 430
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-13-17.png` 后补写。



## Figure 13.18 — (Example) HID Analysis Operation

- 图号: Figure 13.18
- 类型: 结构图
- 所属章节: 13.4.20
- 图片: images/fig-13-18.png
- PDF 页: 433
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-13-18.png` 后补写。



## Figure 13.19 — (Example) HID Defrag Operation

- 图号: Figure 13.19
- 类型: 结构图
- 所属章节: 13.4.20
- 图片: images/fig-13-19.png
- PDF 页: 434
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-13-19.png` 后补写。



## Figure 13.20 — (Example) HID Analysis & HID Defrag operation

- 图号: Figure 13.20
- 类型: 结构图
- 所属章节: 13.4.20
- 图片: images/fig-13-20.png
- PDF 页: 435
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-13-20.png` 后补写。



## Figure 13.21 — (Example) Monitoring the Progress of Defragmenting

- 图号: Figure 13.21
- 类型: 结构图
- 所属章节: 13.4.20
- 图片: images/fig-13-21.png
- PDF 页: 435
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-13-21.png` 后补写。



## Figure 13.22 — FAST_RECOVERY_NEEDED from RESPONSE UPIU

- 图号: Figure 13.22
- 类型: 结构图
- 所属章节: 13.4.21
- 图片: images/fig-13-22.png
- PDF 页: 436
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host |
| 2 | Device |
| 3 | CMD UPIU |
| 4 | Response UPIU |
| 5 | with Device Information |
| 6 | FAST_RECOVERY_NEEDED |
| 7 | HW Reset |



## Figure 13.23 — PSA Flow

- 图号: Figure 13.23
- 类型: 流程图
- 所属章节: 13.6.1-13.6.2
- 图片: images/fig-13-23.png
- PDF 页: 440
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Start |
| 2 | Host checks if device supports PSA |
| 3 | bUFSFeaturesSupport[1] = 1b? |
| 4 | No |
| 5 | Yes |
| 6 | Exit |
| 7 | Host reads Max Allowed Data Size to be preloaded |
| 8 | (Device Descriptor, dPSAMaxDataSize) |
| 9 | Host sets the amount of data it plans to pre-load |
| 10 | (dPSADataSize) |
| 11 | Host sets an Attribute to start the PSA Flow |
| 12 | (bPSAState= ‘Pre-soldering’) |
| 13 | Host unmap all pre-loaded data |
| 14 | Host pre-loads data |
| 15 | Host sets bPSAState to ‘Loading Complete’ |
| 16 | Host stops PSA flow |
| 17 | (bPSAState= ‘Off’) |
| 18 | Host may Verify preloaded data |
| 19 | Verify Pass? |
| 20 | No |
| 21 | Yes |
| 22 | Device power down |
| 23 | Device soldered on host platform |
| 24 | Device power up |
| 25 | First write command with |
| 26 | bPSAState = ‘Loading Complete’ |
| 27 | Device sets bPSAState to ‘Soldered’ |
| 28 | Exit |



## Figure 13.24 — PSA state machine

- 图号: Figure 13.24
- 类型: 状态机
- 所属章节: 13.6.1-13.6.2
- 图片: images/fig-13-24.png
- PDF 页: 441
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `bPSAState: 'Off'`, `bPSAState: 'Pre-soldering'`, `bPSAState: 'Loading Complete'`, `bPSAState: 'Soldered'`

转换关系（已依正文校正，2026-09-24）: 见下表。本图无编号转换表，以正文 §13.6.2 的状态描述为准（§13.6.2 明确给出各 bPSAState 取值之间的迁移条件）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | bPSAState: 'Off' | bPSAState: 'Pre-soldering' | Start：量产阶段主机在预加载数据前把 bPSAState 置为 'Pre-soldering'（前置条件：bPSASensitive = 01h 的 LU 中所有 LBA 均已 unmapped） | §13.6.2 |
| 2 | bPSAState: 'Pre-soldering' | bPSAState: 'Loading Complete' | Write Complete：主机写完总计 dPSADataSize 数量的数据后修改 bPSAState | §13.6.2 |
| 3 | bPSAState: 'Loading Complete' | bPSAState: 'Soldered' | 器件在 bPSAState = 'Loading Complete' 下上电后，处理第一条 WRITE 命令时由器件置为 'Soldered'（非主机显式设置） | §13.6.2 |
| 4 | bPSAState: 'Pre-soldering' | bPSAState: 'Off' | Restart：置 'Soldered' 之前，主机随时可把 bPSAState 切回 'Off'、Unmap 全部敏感数据，再置 'Pre-soldering' 重新开始 PSA flow | §13.6.2 |
| 5 | bPSAState: 'Loading Complete' | bPSAState: 'Off' | 同第 4 行的 Restart 路径（图中两条水平支线并入左侧同一竖线，箭头只在 'Off' 端出现一次） | §13.6.2 |

备注:
- 箭头方向已视读确认：'Off' → 'Pre-soldering' → 'Loading Complete' 自上而下单向；'Loading Complete' → 'Soldered' 跨虚线向下；'Pre-soldering' 与 'Loading Complete' 各有一条水平支线向左并入竖线，竖线向上以单个箭头进入 'Off'（已放大视读确认箭头朝上、且位于 'Pre-soldering' 支线高度）。
- 图内一条横向虚线把状态分为两段：'Off' / 'Pre-soldering' / 'Loading Complete' 属 Pre-soldering 阶段，'Soldered' 属 Post-soldering 阶段（对应正文 §13.6.2 中 "Pre-soldering / Post-soldering" 标注）。
- bPSAState 每次变更可能伴随器件内部操作，主机需按 bPSAStateTimeout 等待器件响应（§13.6.2）。
- 第 5 行的方向依据：图中 'Loading Complete' 支线为无箭头的折线拐角（与竖线相接），仅在与 'Off' 相接处出现箭头，故记为 'Loading Complete' → 'Off'。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | bPSAState: ‘Off’ |
| 2 | Start: bPSAState set by |
| 3 | the host before pre- |
| 4 | loading at production |
| 5 | Restart: bPSAState set by the |
| 6 | host at production followed by |
| 7 | Unmap of all allocated LBAs |
| 8 | bPSAState: |
| 9 | ‘Pre-soldering’ |
| 10 | Write Complete: bPSAState |
| 11 | changed by host after host |
| 12 | writes dPSADataSize amount |
| 13 | of data |
| 14 | bPSAState: |
| 15 | ‘Loading |
| 16 | Complete’ |
| 17 | Device power up and Host |
| 18 | write data at bPSAState |
| 19 | ‘Loading Complete’ |
| 20 | bPSAState: |
| 21 | ‘Soldered’ |



## Figure 14.1 — Descriptor Organization

- 图号: Figure 14.1
- 类型: 结构图
- 所属章节: 14.1.1-14.1.4
- 图片: images/fig-14-1.png
- PDF 页: 443
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | DEVICE |
| 2 | STRING |
| 3 | Geometry |
| 4 | InterConnect |
| 5 | Power |
| 6 | CONFIG #1 |
| 7 | REV LEVEL |
| 8 | DEV ID |
| 9 | MANU |
| 10 | PROD |
| 11 | DATE |
| 12 | String |
| 13 | STRING |
| 14 | UNIT-X |
| 15 | UNIT-Y |
| 16 | G1 |
| 17 | I1 |
| 18 | P1 |
| 19 | C1 |
| 20 | STRING-UX |
| 21 | STRING-UY |



## Figure 14.2 — Read Request Descriptor

- 图号: Figure 14.2
- 类型: 结构图
- 所属章节: 14.1.1-14.1.4
- 图片: images/fig-14-2.png
- PDF 页: 445
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Initiator Device |
| 2 | Target Device |
| 3 | QUERY REQUEST UPIU |
| 4 | READ DESCRIPTOR |
| 5 | QUERY RESPONSE UPIU |
| 6 | DESCRIPTOR DATA |



## Figure 14.3 — Write Request Descriptor

- 图号: Figure 14.3
- 类型: 结构图
- 所属章节: 14.1.1-14.1.4
- 图片: images/fig-14-3.png
- PDF 页: 446
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Target Device |
| 2 | Initiator Device |
| 3 | QUERY REQUEST UPIU |
| 4 | WRITE DESCRIPTOR |
| 5 | + |
| 6 | DESCRIPTOR DATA |
| 7 | QUERY RESPONSE UPIU |


---

## 说明

- 两个时序图的参与方名称取自图中的 lifeline 标签（"Initiator Device" / "Target Device"），
  为原文印刷文字。
- 本文件在重新转换时会保留，不会被 `convert.py` 覆盖。

---

## 说明

- 两个时序图的参与方名称取自图中的 lifeline 标签（"Initiator Device" / "Target Device"），
  为原文印刷文字。
- 本文件在重新转换时会保留，不会被 `convert.py` 覆盖。

---

## 说明

- 两个时序图的参与方名称取自图中的 lifeline 标签（"Initiator Device" / "Target Device"），
  为原文印刷文字。
- 本文件在重新转换时会保留，不会被 `convert.py` 覆盖。

---

## 说明

- 两个时序图的参与方名称取自图中的 lifeline 标签（"Initiator Device" / "Target Device"），
  为原文印刷文字。
- 本文件在重新转换时会保留，不会被 `convert.py` 覆盖。
