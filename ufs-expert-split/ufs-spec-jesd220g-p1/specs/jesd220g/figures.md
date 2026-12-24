# JESD220G — 图表结构化描述（分片 1/3：ufs-spec-jesd220g-p1）

> 拆分说明：本文件仅包含本分片所含图片对应的图表描述（53/100 张）；其他图表位于同规范的其他分片 Skill。

本文件把 PDF 中的图（矢量图/位图）转成可检索的结构化文本。图片本身对文本检索不可见，
状态机、时序图、流程图里的知识只有落到这里才进入语料。

**生成方式**：每条描述由「图题 + 图框内的印刷文字（PDF 文本层按阅读顺序提取）+ 所属章节」
程序化合成。图内文字是逐字转录、无损的；但**箭头方向、分支条件、时序先后无法从文本层
取得**，因此每条都标注 `未校对`，其转换/流向语义在 `ufs-support-expert` 中只会作为
【推断】/【待确认】输出，除非正文有对应的状态转换表或时序表印证（有表以表为准）。


## Figure 5.1 — UFS Top Level Architecture

- 图号: Figure 5.1
- 类型: 结构图
- 所属章节: 5.1
- 图片: images/fig-5-1.png
- PDF 页: 29
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | UFS Application Layer (UAP) |
| 2 | UFS Command Set (UCS) |
| 3 | Task |
| 4 | UFS Native |
| 5 | Simplified SCSI |
| 6 | Future |
| 7 | Device Manager |
| 8 | Manager |
| 9 | Command Set |
| 10 | Extension … |
| 11 | (Query Request) |
| 12 | UDM_SAP |
| 13 | UTP_CMD_SAP |
| 14 | UTP_TM_SAP |
| 15 | UFS Transport Protocol Layer (UTP) |
| 16 | UIC_SAP |
| 17 | UIO_SAP |
| 18 | UFS InterConnect Layer (UIC) |
| 19 | MIPI UniPro |
| 20 | MIPI M-PHY |



## Figure 5.2 — Usage of UDM_SAP

- 图号: Figure 5.2
- 类型: 框图
- 所属章节: 5.1.1-5.1.8
- 图片: images/fig-5-2.png
- PDF 页: 30
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Device Manager |
| 2 | UIO_SAP |
| 3 | UDM_SAP |
| 4 | UFS Transport Protocol |
| 5 | UFS InterConnect |
| 6 | Layer (UTP) |
| 7 | Layer (UIC) |



## Figure 5.3 — Usage of UIO_SAP

- 图号: Figure 5.3
- 类型: 框图
- 所属章节: 5.1.1-5.1.8
- 图片: images/fig-5-3.png
- PDF 页: 30
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Device Manager |
| 2 | UIO_SAP |
| 3 | UDM_SAP |
| 4 | UFS Transport Protocol |
| 5 | UFS InterConnect |
| 6 | Layer (UTP) |
| 7 | Layer (UIC) |



## Figure 5.4 — UFS System Model

- 图号: Figure 5.4
- 类型: 结构图
- 所属章节: 5.2-5.4
- 图片: images/fig-5-4.png
- PDF 页: 32
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | UFS Host |
| 2 | UFS Device |
| 3 | Application |
| 4 | Device |
| 5 | Level |
| 6 | Descriptors |
| 7 | Managing |
| 8 | RST_n |
| 9 | Control |
| 10 | Config |
| 11 | REF_CLK |
| 12 | UFS Host |
| 13 | UIC |
| 14 | Driver |
| 15 | Controller |
| 16 | LU-0 |
| 17 | Storage |
| 18 | DOUT_t |
| 19 | DOUT_c |
| 20 | UFS |
| 21 | UFS |
| 22 | Host |
| 23 | Driver |
| 24 | DIN_t |
| 25 | Reg |
| 26 | LU-N |
| 27 | Storage |
| 28 | DIN_c |



## Figure 5.5 — SCSI Domain Class Diagram

- 图号: Figure 5.5
- 类型: 框图
- 所属章节: 5.5.1
- 图片: images/fig-5-5.png
- PDF 页: 36
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | SCSI Initiator Device |
| 2 | SCSI Port |
| 3 | SCSI Target Device |
| 4 | Level 1 Hierarchical Logical Unit |
| 5 | 1..* |
| 6 | 0..1 |
| 7 | 1..* |
| 8 | 0..1 |
| 9 | 1..* |
| 10 | SCSI Initiator Port |
| 11 | Application Client |
| 12 | Logical Unit |
| 13 | SCSI Target Port |
| 14 | 1..* |
| 15 | 1..* |
| 16 | routes to |
| 17 | routes to |
| 18 | Task Router |
| 19 | 1..* |
| 20 | Device Server |
| 21 | Task Manager |



## Figure 5.6 — UFS Domain Class Diagram

- 图号: Figure 5.6
- 类型: 框图
- 所属章节: 5.5.1
- 图片: images/fig-5-6.png
- PDF 页: 37
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | UFS Target Device |
| 2 | UFS Initiator Device |
| 3 | UFS Port |
| 4 | 1..* |
| 5 | Device Manager |
| 6 | UFS Target Port |
| 7 | UFS Initiator Port |
| 8 | Application Client |
| 9 | 1..* |
| 10 | routes to |
| 11 | routes to |
| 12 | 1..* |
| 13 | UFS Logical Unit |
| 14 | Task Router |
| 15 | 1..* |
| 16 | routes to |
| 17 | Device Server |
| 18 | Task Manager |



## Figure 6.1 — Conceptual UFS Device Block Diagram

- 图号: Figure 6.1
- 类型: 结构图
- 所属章节: 6.1-6.2
- 图片: images/fig-6-1.png
- PDF 页: 40
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | VCCQ |
| 2 | VCC |
| 3 | VCCQ2 |
| 4 | CCP-IN |
| 5 | VDDi |
| 6 | CVDDi |
| 7 | VCCQ |
| 8 | VCCQ2 |
| 9 | VCC |
| 10 | Regulator |
| 11 | VDDiQ |
| 12 | C+ |
| 13 | CVDDiQ |
| 14 | CCP |
| 15 | C- |
| 16 | CPOUT1 |
| 17 | VDDiQ2 |
| 18 | Charge |
| 19 | CCP-OUT |
| 20 | CVDDiQ2 |
| 21 | Pump |
| 22 | CPOUT2 |
| 23 | RST_n |
| 24 | Control |
| 25 | Memory |
| 26 | REF_CLK |
| 27 | Memory |
| 28 | RZQ1 |
| 29 | DIN_t/c |
| 30 | Data |
| 31 | Core Logic |
| 32 | DOUT_t/c |
| 33 | RZQ2 |
| 34 | LSS |
| 35 | VSS |



## Figure 6.2 — Supply Voltage Power Up Timings

- 图号: Figure 6.2
- 类型: 时序图
- 所属章节: 6.3-6.4
- 图片: images/fig-6-2.png
- PDF 页: 44
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

参与方/信号: 三路电源 VCC、VCCQ2、VCC。图中画为三个并列的独立坐标图（纵轴为电压、横轴为时间 t），三路电源各自单独计测上电时间。

时序（已依正文校正，2026-09-24）: 见下表。各路 tPRU 计时的起点均为该路电压越过 300 mV 的时刻，终点为到达该路最小工作电压（Table 6.4 NOTE 2）；上限值见 Table 6.4。

| # | 时刻/顺序 | 事件 | 依据 |
|---|---|---|---|
| 1 | 起点（t = 0） | 电源电压自 0 上升并越过 300 mV——图中三幅图均在纵轴标出 300mV 虚线，该交点即各路 tPRU 计时起点 | §6.3、Table 6.4 NOTE 2 |
| 2 | tPRUH 区间（VCC） | VCC（2.5 V 轨，DC 工作范围 2.4–2.7 V）由 300 mV 上升至 VCCMIN；区间长度 = tPRUH，Max 35 ms（图第一幅，曲线标注 VCC、VCCMIN） | §6.3、Table 6.4 |
| 3 | tPRUL 区间（VCCQ2） | VCCQ2（1.8 V 轨，DC 工作范围 1.70–1.95 V）由 300 mV 上升至 VCCQ2MIN；区间长度 = tPRUL，Max 25 ms（图第二幅，曲线标注 VCCQ2、VCCQ2MIN） | §6.3、Table 6.4 |
| 4 | tPRUV 区间（VCCQ） | VCCQ（1.2 V 轨，DC 工作范围 1.14–1.26 V）由 300 mV 上升至 VCCQMIN；区间长度 = tPRUV，Max 20 ms（图第三幅，曲线标注 VCCQ、VCCQMIN） | §6.3、Table 6.4 |
| 5 | 终点 | 电压到达该路最小工作值后转为水平平台（曲线在最小值处折为水平线），此后电压须维持在各轨 DC 工作范围内 | §6.3、Table 6.4 |

备注:
- 依据类型说明：本条以正文 Table 6.4（UFS Power Supply Parameters）与 §6.3 交叉核对，并视读 images/fig-6-2.png 确认曲线与参数标注的对应关系。
- 图内三路电源画在三个相互独立的坐标轴上，未画公共时间轴，故图上只能确证「每路自 300 mV 至其最小工作值」的区间长度；三路之间是否同时上电、先后顺序为何，图与正文 Table 6.4 均未规定，不得据此臆断。
- 图内只出现 tPRUH、tPRUL、tPRUV 三个符号，未标注 VCCMIN/VCCQ2MIN/VCCQMIN 的数值（数值见 Table 6.4）。
- 图内印刷文字转录中 300 mV 只出现 1 次，实际三幅图中均标注 300mV 与横轴 t。
- 类型字段「时序图」判定恰当。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | VCC |
| 2 | VCCMIN |
| 3 | VCCQ2 |
| 4 | VCCQ2MIN |
| 5 | VCCQ |
| 6 | VCCQMIN |
| 7 | 300mV |
| 8 | t |
| 9 | tPRUH |
| 10 | tPRUL |
| 11 | tPRUV |



## Figure 6.3 — bRefClkGatingWaitTime

- 图号: Figure 6.3
- 类型: 框图
- 所属章节: 6.5
- 图片: images/fig-6-3.png
- PDF 页: 47
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Device Transmitter |
| 2 | Host_PA_MinRxTrailingClocks |
| 3 | bRefClkGatingWaitTime |
| 4 | Toggling |
| 5 | 20 UIHS |
| 6 | PACP_PWR_cnf |
| 7 | FLRs |
| 8 | MK2 |
| 9 | Trailing FLRs |
| 10 | TOB |
| 11 | DIF-N |



## Figure 6.4 — Clock Input Levels, Rise Time, and Fall Time

- 图号: Figure 6.4
- 类型: 波形图
- 所属章节: 6.5
- 图片: images/fig-6-4.png
- PDF 页: 48
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | VCCQ |
| 2 | VIH,MIN |
| 3 | 80% |
| 4 | tIRISE |
| 5 | VMID |
| 6 | tIFALL |
| 7 | 20% |
| 8 | VIL,MAX |
| 9 | VSS |



## Figure 6.5 — Test Load Impedance

- 图号: Figure 6.5
- 类型: 结构图
- 所属章节: 6.5.1-6.5.2
- 图片: images/fig-6-5.png
- PDF 页: 49
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Table 6.8 — Host Controller Reference Clock Parameters |
| 2 | Parameter |
| 3 | Symbol |
| 4 | Min |
| 5 | Max |
| 6 | Unit |
| 7 | NOTEs |
| 8 | DC Output High Voltage |
| 9 | VOH |
| 10 | 0.75 * VCCQ |
| 11 | V |
| 12 | 1, 2 |
| 13 | DC Output Low Voltage |
| 14 | VOL |
| 15 | 0.25 * VCCQ |
| 16 | V |
| 17 | 1, 2 |
| 18 | Output Clock Rise Time |
| 19 | tORISE |
| 20 | ns |
| 21 | Output Clock Fall Time |
| 22 | tOFALL |
| 23 | ns |
| 24 | RLTest |
| 25 | kΩ |
| 26 | 1, 4, 5 |
| 27 | Test Load Impedance |
| 28 | CLTest |
| 29 | pF |
| 30 | 1, 4, 5 |
| 31 | NOTE 1 Output load resistive and capacitance component are defined as 20 pF shunted by 100 KΩ. |
| 32 | REF_CLK |
| 33 | TX |
| 34 | 20pF |
| 35 | VRefClk |
| 36 | 100KΩ |
| 37 | VSS |



## Figure 6.6 — Output Driver and Input Receiver Levels

- 图号: Figure 6.6
- 类型: 波形图
- 所属章节: 6.5.1-6.5.2
- 图片: images/fig-6-6.png
- PDF 页: 49
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | back) shall be kept inside Output Voltage limit. |
| 2 | VCCQ MAX |
| 3 | TX Output High |
| 4 | RX Input High |
| 5 | VOH, MIN |
| 6 | VIH, MIN |
| 7 | RX |
| 8 | Threshold |
| 9 | Region |
| 10 | VIL, MAX |
| 11 | VOL, MAX |
| 12 | RX Input Low |
| 13 | TX Output Low |
| 14 | VSS |
| 15 | Transmitter |
| 16 | Receiver |



## Figure 6.7 — Clock Output Levels, Rise Time and Fall Time

- 图号: Figure 6.7
- 类型: 波形图
- 所属章节: 6.5.1-6.5.2
- 图片: images/fig-6-7.png
- PDF 页: 50
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | VCCQ |
| 2 | VOH,MIN |
| 3 | 80% |
| 4 | tORISE |
| 5 | tOFALL |
| 6 | 20% |
| 7 | VOL,MAX |
| 8 | VSS |



## Figure 6.8 — DC and AC voltage Range for VCC/VCCQ/VCCQ2

- 图号: Figure 6.8
- 类型: 波形图
- 所属章节: 6.9
- 图片: images/fig-6-8.png
- PDF 页: 53
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Table 6.13 —AC and DC Voltage Operating Conditions |
| 2 | Low Freq Voltage Range (1)(3) |
| 3 | AC Noise voltage Range (2)(3) |
| 4 | Symbol |
| 5 | (DC to 2MHz) |
| 6 | ( 2MHz ~ ) |
| 7 | UFS |
| 8 | Min |
| 9 | Typ |
| 10 | Max |
| 11 | Unit |
| 12 | Spec |
| 13 | Unit |
| 14 | VCC |
| 15 | 2.4 |
| 16 | 2.5 |
| 17 | 2.7 |
| 18 | V |
| 19 | Within ± 3% of the typical |
| 20 | VCCQ |
| 21 | 1.14 |
| 22 | 1.2 |
| 23 | 1.26 |
| 24 | V |
| 25 | voltage |
| 26 | VCCQ2 |
| 27 | 1.70 |
| 28 | 1.8 |
| 29 | 1.95 |
| 30 | V |
| 31 | NOTE 1 DC to 2 MHz voltage range includes all noise measured at any UFS device VCC/VCCQ/VCCQ2 power ball, |
| 32 | both DC and AC ripple fluctuations. |
| 33 | NOTE 2 More than 2MHz, the AC noise shall be less than +/- 3% of the typical voltage measured at any UFS device |
| 34 | VCC/VCCQ/VCCQ2 power ball. This AC noise specification is aligned to AC noise spec of the JEDEC NAND |
| 35 | standard( JESD230D ) for standard and related product’s compatibility and interoperability. |
| 36 | NOTE 3 The voltage including DC noise and AC noise should be between Min and Max voltage spec value in any case |
| 37 | measured at any UFS device VCC/VCCQ/VCCQ2 power ball. Refer to the Figure 6.8 illustrating that the DC noises and |
| 38 | AC noises shall be within the Min and Max voltage spec measured at any UFS device VCC/VCCQ/VCCQ2 power ball. |



## Figure 7.1 — Power-on Reset

- 图号: Figure 7.1
- 类型: 框图
- 所属章节: 7.1.1-7.1.6
- 图片: images/fig-7-1.png
- PDF 页: 54
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host |
| 2 | Device |
| 3 | LU 1 |
| 4 | LU n |
| 5 | Logical Unit |
| 6 | ... |
| 7 | Reset |
| 8 | Power on |
| 9 | Application |
| 10 | Events |
| 11 | Client |
| 12 | Power on |
| 13 | Hard |
| 14 | Events |
| 15 | Reset |
| 16 | Hard |
| 17 | Reset |
| 18 | Device Manager |
| 19 | 1. DME_RESET.req |
| 20 | 2. DME_RESET.cnf_L |
| 21 | 2. DME_RESET.cnf_L |
| 22 | DME |
| 23 | SAP |
| 24 | Transport |
| 25 | Layer (L4) |
| 26 | Network |
| 27 | Layer (L3) |
| 28 | Legend |
| 29 | Data Link |
| 30 | Layer (L2) |
| 31 | Event |
| 32 | Action |
| 33 | PHY Adapter |
| 34 | Layer (L1.5) |



## Figure 7.2 — Hardware Reset

- 图号: Figure 7.2
- 类型: 框图
- 所属章节: 7.1.1-7.1.6
- 图片: images/fig-7-2.png
- PDF 页: 55
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host |
| 2 | Device |
| 3 | LU 1 |
| 4 | LU n |
| 5 | Logical Unit |
| 6 | ... |
| 7 | Reset |
| 8 | HW Reset |
| 9 | Application |
| 10 | Event |
| 11 | Client |
| 12 | HW Reset |
| 13 | Hard |
| 14 | Event |
| 15 | Reset |
| 16 | Hard |
| 17 | Reset |
| 18 | Device Manager |
| 19 | 1. DME_RESET.req |
| 20 | 2. DME_RESET.cnf_L |
| 21 | 2. DME_RESET.cnf_L |
| 22 | DME |
| 23 | SAP |
| 24 | Transport |
| 25 | Layer (L4) |
| 26 | Network |
| 27 | Layer (L3) |
| 28 | Legend |
| 29 | Data Link |
| 30 | Layer (L2) |
| 31 | Event |
| 32 | Action |
| 33 | PHY Adapter |
| 34 | Layer (L1.5) |



## Figure 7.3 — Reset AC timings

- 图号: Figure 7.3
- 类型: 时序图
- 所属章节: 7.1.1-7.1.6
- 图片: images/fig-7-3.png
- PDF 页: 55
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

参与方/信号: RST_n（专用硬件复位信号，低电平有效）。图中画为单条 RST_n 波形（高 → 低 → 高 → 低）与两组双箭头参数标注。

时序（已依正文校正，2026-09-24）: 见下表。参数符号与数值以 Table 7.1（Reset timing parameters）为准。

| # | 时刻/顺序 | 事件 | 依据 |
|---|---|---|---|
| 1 | 初始态 | RST_n 保持高电平，复位未断言 | §7.1.2、Table 7.1 |
| 2 | 下降沿 | RST_n 由高变低，硬件复位断言（RST_n 低电平有效） | §7.1.2、Table 7.1 |
| 3 | 下降沿 → 上升沿（低电平平台） | RST_n 低电平脉宽 = tRSTW（RST_n Pulse Width），Min 1 µs；图中 tRSTW 双箭头跨越波形低电平平台 | §7.1.2、Table 7.1 |
| 4 | 上升沿 | RST_n 由低变高，复位解除 | §7.1.2、Table 7.1 |
| 5 | 上升沿 → 下一次下降沿（高电平平台） | RST_n 高电平间隔 = tRSTH（RST_n High Period (Interval)），Min 1 µs；图中 tRSTH 双箭头跨越波形高电平平台 | §7.1.2、Table 7.1 |

备注:
- 依据类型说明：本条以正文 Table 7.1（Reset timing parameters）与 §7.1.2 交叉核对，并视读 images/fig-7-3.png 确认两个参数各自对应波形的哪一段。
- 图内仅出现 tRSTW、tRSTH 两个符号；Table 7.1 另定义 tRSTF（RST_n filter，Min 100 ns），图中未画出。
- 器件不得检测 100 ns 或更短的正/负 RST_n 脉冲，须检测 ≥1 µs 的正/负 RST_n 脉冲宽度（§7.1.2）。
- 类型字段「时序图」判定恰当。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | tRSTH |
| 2 | tRSTW |



## Figure 7.4 — EndPointReset

- 图号: Figure 7.4
- 类型: 框图
- 所属章节: 7.1.1-7.1.6
- 图片: images/fig-7-4.png
- PDF 页: 56
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host |
| 2 | Device |
| 3 | LU 1 |
| 4 | LU n |
| 5 | Logical Unit |
| 6 | ... |
| 7 | Reset |
| 8 | Hard |
| 9 | Application |
| 10 | Device Manager |
| 11 | Reset |
| 12 | Client |
| 13 | Endpoint Reset |
| 14 | 5. DME_ENDPOINTRESET.ind |
| 15 | 1. DME_ENDPOINTRESET.req |
| 16 | DME |
| 17 | SAP |
| 18 | Transport |
| 19 | Layer (L4) |
| 20 | Network |
| 21 | Layer (L3) |
| 22 | Legend |
| 23 | Data Link |
| 24 | Layer (L2) |
| 25 | Event |
| 26 | 3. TRG_EPR |
| 27 | Action |
| 28 | PHY Adapter |
| 29 | Layer (L1.5) |
| 30 | 2. PA_LM_ENDPOINTRESET.req |
| 31 | 4. PA_LM_ENDPOINTRESET.ind |



## Figure 7.5 — Logical Unit Reset

- 图号: Figure 7.5
- 类型: 状态机
- 所属章节: 7.1.1-7.1.6
- 图片: images/fig-7-5.png
- PDF 页: 57
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `Logical Unit Reset`（图中画为 UML Action，LU 1 … LU n 各一份）

转换关系（已依正文校正，2026-09-24）: 见下表。本图是 UML 事件/动作图（Legend：黄=Event，粉=Action），不是状态迁移图，故表内记录图中可见的事件→动作传递关系；有正文描述者以正文为准（§7.1.4、§10.9.8.4，复位语义另见 Table 7.2、Table 7.3）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Host Application Client | Host T_SAP | Task Mgmt Request (LOGICAL UNIT RESET LU n) 经 UTP_TM_SAP 递交 | §7.1.4、§10.9.8.4 |
| 2 | Host T_SAP | Device T_SAP | 请求经 UTP 各层（L4 → L1.5）送达器件 UTP | §7.1.4、§10.9.8.4 |
| 3 | Device T_SAP | Device Manager | 器件 UTP 经 UTP_TM_SAP 递交函数调用 LOGICAL UNIT RESET（IN ( I_T_L Nexus )） | §7.1.4、§10.9.8.4 |
| 4 | Device Manager | Processing a LOGICAL UNIT RESET Task Mgmt Req.（Event） | 器件执行 LU reset 函数（图中为灰色虚线 Event 箭头） | §7.1.4 |
| 5 | Processing a LOGICAL UNIT RESET Task Mgmt Req.（Event） | Logical Unit Reset（Action，LU n） | Event 触发被寻址 LU 的 Logical Unit Reset 动作 | §7.1.4、Table 7.3（Logical Unit Queue Reset，仅被寻址 LU） |

备注:
- 箭头方向已视读确认：Host 侧 Application Client → T_SAP、Device 侧 T_SAP → Device Manager 为蓝色实线；Device Manager → Event → Action 为灰色虚线（UML 事件/动作）。
- LU Reset 不把器件参数复位为默认值，电源模式维持当前（Active 或 Idle），且 Boot process 被禁止（Table 7.2）；复位效果仅限被寻址 LU 的 Logical Unit Queue（Table 7.3）。
- 图中 `DME_SAP`、各层（Transport L4 / Network L3 / Data Link L2 / PHY Adapter L1.5）与 `Legend` 属结构/图例元素，不构成转换，未列入上表。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host |
| 2 | Device |
| 3 | LU 1 |
| 4 | LU n |
| 5 | Logical Unit |
| 6 | ... |
| 7 | Reset |
| 8 | Application |
| 9 | Client |
| 10 | Processing a LOGICAL |
| 11 | Task Mgmt |
| 12 | UNIT RESET Task |
| 13 | Request |
| 14 | Mgmt Req. |
| 15 | Device Manager |
| 16 | (LOGICAL |
| 17 | UNIT RESET |
| 18 | LU n) |
| 19 | Task Mgmt Request |
| 20 | (LOGICAL UNIT RESET LU n) |
| 21 | DME |
| 22 | SAP |
| 23 | T_SAP |
| 24 | Transport |
| 25 | Layer (L4) |
| 26 | Network |
| 27 | Layer (L3) |
| 28 | Legend |
| 29 | Data Link |
| 30 | Layer (L2) |
| 31 | Event |
| 32 | Action |
| 33 | PHY Adapter |
| 34 | Layer (L1.5) |



## Figure 7.6 — Power Up Ramps

- 图号: Figure 7.6
- 类型: 波形图
- 所属章节: 7.2-7.4
- 图片: images/fig-7-6.png
- PDF 页: 59
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Case B |
| 2 | Case A |
| 3 | Case C |
| 4 | VCC |
| 5 | VCCQ2 |
| 6 | VCCQ |
| 7 | 0.3V |
| 8 | t |
| 9 | Tb |
| 10 | Ta |



## Figure 7.7 — Power Off Ramps

- 图号: Figure 7.7
- 类型: 波形图
- 所属章节: 7.2-7.4
- 图片: images/fig-7-7.png
- PDF 页: 60
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Case A |
| 2 | Case B |
| 3 | Case C |
| 4 | VCC |
| 5 | VCCQ2 |
| 6 | VCCQ |
| 7 | 0.3V |
| 8 | 0.3V |
| 9 | Tx |
| 10 | t |
| 11 | Tz |
| 12 | Tx |
| 13 | Tb |
| 14 | Tz |
| 15 | VCCQ2 is too low |



## Figure 7.8 — Power Mode State Machine

- 图号: Figure 7.8
- 类型: 状态机
- 所属章节: 7.4.1
- 图片: images/fig-7-8.png
- PDF 页: 67
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `UFS-Sleep`, `Pre-Sleep`, `Powered On`, `Pre-Active`, `Active`, `Idle`, `Pre-PowerDown`, `UFS-PowerDown`, `Pre-DeepSleep`, `UFS-DeepSleep`

转换关系（已依正文校正，2026-09-24）: 见下表。有正文转换表者以表为准（正文 §7.4.1.10.1–§7.4.1.10.10 按"源状态"逐条给出迁移条件，等价于本图的状态转换表；各电源模式允许的命令另见 Table 7.4、SSU 响应见 Table 7.5）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Powered On | Active | 上电、硬件复位、EndPointReset 或 Host UniPro Warm Reset 之后，器件准备好开始上电初始化 | §7.4.1.10.1 |
| 2 | Pre-Active | Active | 器件满足 Active 电源模式的要求 | §7.4.1.10.2 |
| 3 | Active | Idle | 器件完成所有正在进行的操作 | §7.4.1.10.3 |
| 4 | Active | Pre-Sleep | 器件初始化结束且 bInitPowerMode = 00h（图注 (3)）；或处理 POWER CONDITION = 2h 的 SSU 命令 | §7.4.1.10.3、§7.4.1.5 |
| 5 | Active | Pre-DeepSleep | 处理 POWER CONDITION = 4h 的 SSU 命令 | §7.4.1.10.3 |
| 6 | Active | Pre-PowerDown | 处理 POWER CONDITION = 3h 的 SSU 命令 | §7.4.1.10.3 |
| 7 | Idle | Active | 器件处理需要 Active 电源模式的请求 | §7.4.1.10.4、§7.4.1.2 |
| 8 | Pre-Sleep | Pre-Active | 导致进入 Pre-Sleep 的 SSU 命令 IMMED = 1（图注 (1)），且处理 POWER CONDITION = 1h 的 SSU 命令 | §7.4.1.10.5 |
| 9 | Pre-Sleep | UFS-Sleep | 器件满足 UFS-Sleep 电源模式的要求（自动推进） | §7.4.1.10.5、§7.4.1.5 |
| 10 | UFS-Sleep | Pre-Active | 处理 POWER CONDITION = 1h 的 SSU 命令 | §7.4.1.10.6 |
| 11 | UFS-Sleep | Pre-DeepSleep | 处理 POWER CONDITION = 4h 的 SSU 命令 | §7.4.1.10.6 |
| 12 | UFS-Sleep | Pre-PowerDown | 处理 POWER CONDITION = 3h 的 SSU 命令 | §7.4.1.10.6 |
| 13 | Pre-DeepSleep | UFS-DeepSleep | 器件链路进入 HIBERN8 状态（图内标注 M-PHY HIBERN8） | §7.4.1.10.7、§7.4.1.6 |
| 14 | Pre-PowerDown | Pre-Active | 导致进入 Pre-PowerDown 的 SSU 命令 IMMED = 1（图注 (2)），且处理 POWER CONDITION = 1h 的 SSU 命令 | §7.4.1.10.9 |
| 15 | Pre-PowerDown | UFS-PowerDown | 器件满足 UFS-PowerDown 电源模式的要求（自动推进） | §7.4.1.10.9、§7.4.1.8 |
| 16 | UFS-PowerDown | Pre-Active | 处理 POWER CONDITION = 1h 的 SSU 命令 | §7.4.1.10.10 |
| 17 | UFS-DeepSleep | Powered On | 硬件复位或断电重启（退出 UFS-DeepSleep 的唯一方式，图注 (4)）——图 7.8 未画出该箭头，仅见正文 | §7.4.1.10.8、§7.4.1.6 |

备注:
- 箭头方向已视读确认：Active ↔ Idle 为双向；Active → Pre-Sleep 有两条并行箭头（分别标注 "SSU, PC=2" 与 "bInitPowerMode = 00h"）；UFS-Sleep → Pre-DeepSleep / Pre-PowerDown 为跨越图面的长箭头；Pre-PowerDown → UFS-PowerDown 无文字标注。
- 图内 SSU 命令统一以 POWER CONDITION（PC）字段标注，PC 取值与正文 §7.4.1.10.x 逐条对应；图注 (1)(2)(3)(4) 与正文 §7.4.1.9 末尾脚注一一对应。
- 第 17 行（UFS-DeepSleep → Powered On）有正文依据但图中无箭头，已在行内注明，未据图臆测。
- 各电源模式允许的 SCSI 命令/UPIU 见 Table 7.4；Device well known LU 对 SSU 的响应见 Table 7.5、对其他命令的响应见 Table 7.6。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Power Mode State Machine |
| 2 | The relationship amongst the different power modes is shown in Figure 7.8. |
| 3 | UFS-Sleep |
| 4 | Powered On |
| 5 | Pre-Sleep |
| 6 | SSU, |
| 7 | SSU, |
| 8 | PC=2 |
| 9 | PC=1 (1) |
| 10 | bInitPowerMode |
| 11 | = 00h (3) |
| 12 | SSU, |
| 13 | PC=1 |
| 14 | Pre-Active |
| 15 | Active |
| 16 | Idle |
| 17 | SSU, |
| 18 | SSU, |
| 19 | PC=1 |
| 20 | PC=4 |
| 21 | SSU, |
| 22 | PC=1 (2) |
| 23 | SSU |
| 24 | PC=3 |
| 25 | UFS- |
| 26 | Pre-DeepSleep |
| 27 | PowerDown |
| 28 | SSU, |
| 29 | PC=3 |
| 30 | Pre-PowerDown |
| 31 | M-PHY |
| 32 | HIBERN8 |
| 33 | SSU, |
| 34 | UFS- |
| 35 | PC=4 |
| 36 | DeepSleep(4) |



## Figure 8.1 — Simplified Example for I/O Termination

- 图号: Figure 8.1
- 类型: 结构图
- 所属章节: 8.1-8.4
- 图片: images/fig-8-1.png
- PDF 页: 77
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | RSE_TX |
| 2 | RDIFF_RX/2 |
| 3 | LINE |
| 4 | amplifier |
| 5 | VLD |
| 6 | RSE_TX |
| 7 | RDIFF_RX/2 |



## Figure 9.1 — UniPro Internal Layering View (a) and UniPro Black Box View (b)

- 图号: Figure 9.1
- 类型: 结构图
- 所属章节: 9.1-9.3
- 图片: images/fig-9-1.png
- PDF 页: 81
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Application Protocol |
| 2 | D |
| 3 | C |
| 4 | M |
| 5 | Transport (L4) |
| 6 | LM |
| 7 | Network (L3) |
| 8 | LM |
| 9 | Data Link (L2) |
| 10 | LM |
| 11 | PHY Adapter (L1.5) |
| 12 | LM |
| 13 | PHY Tx |
| 14 | PHY Rx |
| 15 | (a) |
| 16 | (b) |



## Figure 9.2 — Physical Lane Connections

- 图号: Figure 9.2
- 类型: 结构图
- 所属章节: 9.7.1-9.7.5
- 图片: images/fig-9-2.png
- PDF 页: 86
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 2-lane UFS Host |
| 2 | 2-lane UFS Device |
| 3 | 2-lane UFS Host |
| 4 | 2-lane UFS Device |
| 5 | Tx |
| 6 | Rx |
| 7 | Tx |
| 8 | Rx |
| 9 | PL#1 |
| 10 | PL#0 |
| 11 | PL#1 |
| 12 | PL#0 |
| 13 | Rx |
| 14 | Tx |
| 15 | Rx |
| 16 | Tx |
| 17 | 2-lane UFS Host |
| 18 | 1-lane UFS Device |
| 19 | 1-lane UFS Host |
| 20 | 2-lane UFS Device |
| 21 | Tx |
| 22 | Rx |
| 23 | Tx |
| 24 | Rx |
| 25 | PL#1 |
| 26 | PL#0 |
| 27 | PL#1 |
| 28 | PL#0 |
| 29 | Rx |
| 30 | Tx |
| 31 | Rx |
| 32 | Tx |



## Figure 10.1 — EHS Entry Format

- 图号: Figure 10.1
- 类型: 结构图
- 所属章节: 10.6.2
- 图片: images/fig-10-1.png
- PDF 页: 100
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Indicating the |
| 2 | size of the EHS |
| 3 | EHS |
| 4 | bLength |
| 5 | bEHSType |
| 6 | wEHSSubType |
| 7 | Entry in 32- |
| 8 | Header |
| 9 | byte units |
| 10 | EHS |
| 11 | Entry |
| 12 | EHS data |
| 13 | EHS |
| 14 | (depending on bEHSType & wEHSSubType) |
| 15 | Data |
| 16 | (32*bLength) - 1 |



## Figure 10.2 — Data Out Transfer Example

- 图号: Figure 10.2
- 类型: 结构图
- 所属章节: 10.7.3-10.7.4
- 图片: images/fig-10-2.png
- PDF 页: 120
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Device |
| 2 | Host |
| 3 | COMMAND UPIU |
| 4 | Expected Data Transfer Length = 241h |
| 5 | (577 byte) |
| 6 | RTT UPIU |
| 7 | 577-byte Data |
| 8 | 000h |
| 9 | Middle portion of the data |
| 10 | Data Segment Length = 100h |
| 11 | DATA OUT UPIU |
| 12 | first |
| 13 | Data Buffer Offset = 100h |
| 14 | middle |
| 15 | portion |
| 16 | Data Transfer Count = 100h |
| 17 | portion |
| 18 | RTT UPIU |
| 19 | 0FFh |
| 20 | 100h |
| 21 | Last portion of the data |
| 22 | middle |
| 23 | DATA OUT UPIU |
| 24 | last |
| 25 | Data Segment Length= 41h |
| 26 | portion |
| 27 | portion |
| 28 | Data Buffer Offset = 200h |
| 29 | 00h |
| 30 | Data Transfer Count = 41h |
| 31 | 00h |
| 32 | 1FFh |
| 33 | 00h |
| 34 | 200h |
| 35 | last |
| 36 | RTT UPIU |
| 37 | portion |
| 38 | 240h |
| 39 | First portion of the data |
| 40 | 00h |
| 41 | 241h |
| 42 | Data Segment Length = 100h |
| 43 | 00h |
| 44 | 242h |
| 45 | DATA OUT UPIU |
| 46 | 00h |
| 47 | 243h |
| 48 | Data Buffer Offset = 0h |
| 49 | first |
| 50 | Data Transfer Count = 100h |
| 51 | portion |
| 52 | RESPONSE UPIU |



## Figure 10.3 — Data In Transfer Example

- 图号: Figure 10.3
- 类型: 结构图
- 所属章节: 10.7.3-10.7.4
- 图片: images/fig-10-3.png
- PDF 页: 125
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Device |
| 2 | Host |
| 3 | COMMAND UPIU |
| 4 | Expected Data Transfer Length = 241h |
| 5 | (577 byte) |
| 6 | 577-byte Data |
| 7 | 000h |
| 8 | First portion of the data |
| 9 | DATA IN UPIU |
| 10 | first |
| 11 | Data Segment Length = 100h |
| 12 | first |
| 13 | portion |
| 14 | Data Buffer Offset = 0h |
| 15 | portion |
| 16 | Data Transfer Count = 100h |
| 17 | 0FFh |
| 18 | 100h |
| 19 | Middle portion of the data |
| 20 | middle |
| 21 | DATA IN UPIU |
| 22 | Data Segment Length = 100h |
| 23 | middle |
| 24 | portion |
| 25 | Data Buffer Offset = 100h |
| 26 | portion |
| 27 | Data Transfer Count = 100h |
| 28 | 1FFh |
| 29 | 200h |
| 30 | last |
| 31 | portion |
| 32 | Last portion of the data |
| 33 | 240h |
| 34 | 00h |
| 35 | 241h |
| 36 | Data Segment Length= 41h |
| 37 | last |
| 38 | 00h |
| 39 | 242h |
| 40 | DATA IN UPIU |
| 41 | Data Buffer Offset = 200h |
| 42 | portion |
| 43 | 00h |
| 44 | 243h |
| 45 | Data Transfer Count = 41h |
| 46 | 00h |
| 47 | 00h |
| 48 | RESPONSE UPIU |
| 49 | 00h |



## Figure 10.4 — DATA IN UPIU with Retransmission Sequence Example

- 图号: Figure 10.4
- 类型: 时序图
- 所属章节: 10.7.3-10.7.4
- 图片: images/fig-10-4.png
- PDF 页: 126
- 人工校对: 已校对（Trae 依图片核对 2026-09-24）

### 内容

参与方: Host（左泳道）、Device（右泳道）。图左另有 148 KB 数据缓冲区示意图，标出各数据段在缓冲区中的地址边界。

时序（已依图片视读校正，2026-09-24）: 见下表。本图正文无步骤表/参数表可依，序列与数值取自 images/fig-10-4.png；方向语义与 §10.7.4 一致。

| # | 时刻/顺序 | 事件 | 依据 |
|---|---|---|---|
| 1 | 1 | Host → Device：READ COMMAND UPIU，Expected Data Transfer Length = 02_5000h（148 KB） | 图 10.4、§10.7.4 |
| 2 | 2 | Device → Host：DATA IN UPIU，First portion of the data，Data Buffer Offset = 0h，Data Transfer Count = E000h（56 KB） | 图 10.4、§10.7.4 |
| 3 | 3 | Device → Host：DATA IN UPIU，Middle portion of the data，Data Buffer Offset = 00_E000h，Data Transfer Count = F000h（60 KB） | 图 10.4、§10.7.4 |
| 4 | 4 | Device → Host：DATA IN UPIU，Last portion of the data，Data Buffer Offset = 01_D000h，Data Transfer Count = 8000h（32 KB） | 图 10.4、§10.7.4 |
| 5 | 5 | Device → Host：DATA IN UPIU，Retransmit portion of the data（图中蓝色箭头；缓冲区示意图 00_F000h 处画红色 4 KB 块），Data Buffer Offset = 00_F000h，Data Transfer Count = 1000h（4 KB） | 图 10.4、§10.7.4 f) |
| 6 | 6 | Device → Host：RESPONSE UPIU（重传完成后才发出） | 图 10.4、§10.7.4 |

备注:
- 依据类型说明：本图正文（§10.7.4）仅以一句话说明该示例、无步骤表/参数表，故依据为 images/fig-10-4.png 视读；消息名与字段名沿用 §10.7.4 正文用词。
- 箭头方向：READ COMMAND UPIU 由 Host → Device；全部 DATA IN UPIU 与 RESPONSE UPIU 均由 Device → Host（读命令方向，与 §10.7.4「Data in flows from Target device to Initiator device (READ)」一致）。
- 第 5 行为重传：§10.7.4 f) 规定重传须置 Flags.T（另见 Table 10.24）；图中未标注 Flags.T，故未写入表内。
- 数值自洽：E000h（56 KB）+ F000h（60 KB）+ 8000h（32 KB）= 148 KB = Expected Data Transfer Length 02_5000h；第 5 行为重传 4 KB（1000h），不增加传输总量。重传区间 00_F000h 落在 Middle Portion 内。
- 缓冲区示意图标出的地址边界：00_0000h、00_DFFFh、00_E000h、00_F000h（红色重传块）、01_CFFFh、01_D000h、02_4FFFh。
- 图内印刷文字转录结果残缺（仅 "data."），本条内容完全依据图片补写。
- 无冲突点。类型字段「时序图」判定恰当。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | data. |



## Figure 10.5 — READY TO TRANSFER UPIU Sequence Example

- 图号: Figure 10.5
- 类型: 时序图
- 所属章节: 10.7.5-10.7.6
- 图片: images/fig-10-5.png
- PDF 页: 131
- 人工校对: 已校对（Trae 依图片核对 2026-09-24）

### 内容

参与方: Host（左泳道）、Device（右泳道）。图左另有 577-byte Data 缓冲区示意图。

时序（已依图片视读校正，2026-09-24）: 见下表。本图正文无步骤表/参数表可依，序列与数值取自 images/fig-10-5.png；顺序与 §10.7.5 o) 的正文描述一致。

| # | 时刻/顺序 | 事件 | 依据 |
|---|---|---|---|
| 1 | 1 | Host → Device：COMMAND UPIU，Expected Data Transfer Length = 241h（577 byte） | 图 10.5、§10.7.5 |
| 2 | 2 | Device → Host：RTT UPIU（READY TO TRANSFER UPIU），Last portion of the data，Data Buffer Offset = 200h，Data Transfer Count = 41h（65 byte） | 图 10.5、§10.7.5 |
| 3 | 3 | Host → Device：DATA OUT UPIU（last portion；该 UPIU 的 Data Segment 为 65 byte 有效数据 + 3 byte 填充，对应缓冲图 240h/241h/242h/243h 处的 00h） | 图 10.5、§10.7.3 i) NOTE |
| 4 | 4 | Device → Host：RTT UPIU，Middle portion of the data，Data Buffer Offset = 100h，Data Transfer Count = 100h（256 byte） | 图 10.5、§10.7.5 |
| 5 | 5 | Host → Device：DATA OUT UPIU（middle portion） | 图 10.5、§10.7.13 Rule 1 |
| 6 | 6 | Device → Host：RTT UPIU，First portion of the data，Data Buffer Offset = 0h，Data Transfer Count = 100h（256 byte） | 图 10.5、§10.7.5 |
| 7 | 7 | Host → Device：DATA OUT UPIU（first portion） | 图 10.5、§10.7.13 Rule 1 |
| 8 | 8 | Device → Host：RESPONSE UPIU | 图 10.5、§10.7.5 |

备注:
- 依据类型说明：本图正文（§10.7.5 o)）为一段散文描述、无步骤表/参数表，故依据为 images/fig-10-5.png 视读；正文「out of order (reverse)：先 last、再 middle、最后 first」与图一致。
- 箭头方向：COMMAND UPIU 与全部 DATA OUT UPIU 由 Host → Device；全部 RTT UPIU 与 RESPONSE UPIU 由 Device → Host（写命令方向，与 §10.7.5「issued by the Target device when it is ready to receive data blocks」一致）。
- 每个 RTT UPIU 后 Host 只回一个 DATA OUT UPIU（§10.7.13 Rule 1）。
- 数值自洽：241h = 577 byte；200h = 512，577 − 512 = 65 = 41h；100h = 256；512 + 65 = 577。首/中/末三段之和 = 577 byte。
- 缓冲图标出的地址：000h、0FFh、100h、1FFh、200h、240h、241h、242h、243h。
- 无冲突点。类型字段「时序图」判定恰当。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Device |
| 2 | Host |
| 3 | COMMAND UPIU |
| 4 | Expected Data Transfer Length = 241h |
| 5 | (577 byte) |
| 6 | Last portion of the data |
| 7 | RTT UPIU |
| 8 | 577-byte Data |
| 9 | Data Buffer Offset = 200h |
| 10 | 000h |
| 11 | Data Transfer Count = 41h |
| 12 | DATA OUT UPIU |
| 13 | last |
| 14 | first |
| 15 | portion |
| 16 | portion |
| 17 | 00h |
| 18 | 00h |
| 19 | 00h |
| 20 | Middle portion of the data |
| 21 | RTT UPIU |
| 22 | 0FFh |
| 23 | Data Buffer Offset = 100h |
| 24 | 100h |
| 25 | Data Transfer Count = 100h |
| 26 | middle |
| 27 | DATA OUT UPIU |
| 28 | portion |
| 29 | middle |
| 30 | portion |
| 31 | 1FFh |
| 32 | 200h |
| 33 | last |
| 34 | First portion of the data |
| 35 | RTT UPIU |
| 36 | portion |
| 37 | Data Buffer Offset = 0h |
| 38 | 240h |
| 39 | Data Transfer Count = 100h |
| 40 | 00h |
| 41 | 241h |
| 42 | 00h |
| 43 | 242h |
| 44 | DATA OUT UPIU |
| 45 | 00h |
| 46 | first |
| 47 | 243h |
| 48 | portion |
| 49 | RESPONSE UPIU |



## Figure 10.6 — READY TO TRANSFER UPIU with Retransmission Sequence Example

- 图号: Figure 10.6
- 类型: 时序图
- 所属章节: 10.7.5-10.7.6
- 图片: images/fig-10-6.png
- PDF 页: 132
- 人工校对: 已校对（Trae 依图片核对 2026-09-24）

### 内容

参与方: Host（左泳道）、Device（右泳道）。图左另有 148 KB 数据缓冲区示意图。

时序（已依图片视读校正，2026-09-24）: 见下表。本图正文无步骤表/参数表可依，序列与数值取自 images/fig-10-6.png。

| # | 时刻/顺序 | 事件 | 依据 |
|---|---|---|---|
| 1 | 1 | Host → Device：WRITE COMMAND UPIU，Expected Data Transfer Length = 02_5000h（148 KB） | 图 10.6、§10.7.5 |
| 2 | 2 | Device → Host：RTT UPIU，Middle portion of the data，Data Buffer Offset = 00_E000h，Data Transfer Count = F000h（60 KB） | 图 10.6、§10.7.5 |
| 3 | 3 | Host → Device：DATA OUT UPIU（middle portion；图中为灰色箭头） | 图 10.6、§10.7.13 Rule 1 |
| 4 | 4 | Device → Host：RTT UPIU，Last portion of the data，Data Buffer Offset = 01_D000h，Data Transfer Count = 8000h（32 KB） | 图 10.6、§10.7.5 |
| 5 | 5 | Host → Device：DATA OUT UPIU（last portion；图中为灰色箭头） | 图 10.6、§10.7.13 Rule 1 |
| 6 | 6 | Device → Host：RTT UPIU，Retransmit portion of the data（图中为蓝色箭头），Data Buffer Offset = 00_F000h，Data Transfer Count = 1000h（4 KB） | 图 10.6、§10.7.5 |
| 7 | 7 | Host → Device：DATA OUT UPIU（retransmit portion；图中为蓝色箭头，对应缓冲图 00_F000h 处红色 4 KB 块） | 图 10.6、§10.7.5 |
| 8 | 8 | Device → Host：RTT UPIU，First portion of the data，Data Buffer Offset = 0h，Data Transfer Count = E000h（56 KB） | 图 10.6、§10.7.5 |
| 9 | 9 | Host → Device：DATA OUT UPIU（first portion；图中为灰色箭头） | 图 10.6、§10.7.13 Rule 1 |
| 10 | 10 | Device → Host：RESPONSE UPIU | 图 10.6、§10.7.5 |

备注:
- 依据类型说明：图内无可提取文字（纯位图），且正文（§10.7.5 关于 Figure 10.6 的一段）仅一句话说明、无步骤表/参数表，故依据为 images/fig-10-6.png 视读。
- 箭头方向：WRITE COMMAND UPIU 与全部 DATA OUT UPIU 由 Host → Device；全部 RTT UPIU 与 RESPONSE UPIU 由 Device → Host（写命令方向，与 §10.7.3「data transfer flows from Initiator device to Target device (write)」一致）。
- 与 Figure 10.4 的区别（勿混淆）：读命令的重传由器件直接重发 DATA IN UPIU（Figure 10.4）；写命令的重传由器件先发 RTT UPIU 指定 Data Buffer Offset，再由 Host 回 DATA OUT UPIU（本图）。
- 数值自洽：F000h = 60 KB、8000h = 32 KB、E000h = 56 KB，三段合计 148 KB = 02_5000h；第 6/7 行为重传 4 KB（1000h），不增加传输总量。重传区间 00_F000h 落在 Middle Portion 内。
- 缓冲图标出的地址边界：00_0000h、00_DFFFh、00_E000h、00_F000h（红色重传块）、01_CFFFh、01_D000h、02_4FFFh。
- 原条目内容为「图内无可提取文字（纯图形/位图），内容需人工阅读 images/fig-10-6.png 后补写。」，本次已据图片补写完成。
- 无冲突点。类型字段「时序图」判定恰当。



## Figure 10.7 — Example for Data Out Transfer Rule 1

- 图号: Figure 10.7
- 类型: 结构图
- 所属章节: 10.7.12-10.7.13
- 图片: images/fig-10-7.png
- PDF 页: 171
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Device |
| 2 | Host |
| 3 | COMMAND UPIU(Write) |
| 4 | Expected Data |
| 5 | Transfer Length = 4MB |
| 6 | RTT UPIU 1 |
| 7 | Data Buffer Offset = 00000h |
| 8 | Data Transfer Count = 48KB |
| 9 | DATA OUT UPIU 1 |
| 10 | Data Buffer Offset = 00000h |
| 11 | Data Transfer Count = 48KB |
| 12 | RTT UPIU 2 |
| 13 | Data Buffer Offset = 0C000h |
| 14 | Data Transfer Count = 32KB |
| 15 | DATA OUT UPIU 2 |
| 16 | Data Buffer Offset = 0C0000h |
| 17 | Data Transfer Count = 32KB |
| 18 | RTT UPIU 3 |
| 19 | Data Buffer Offset = 14000h |
| 20 | Data Transfer Count = 16KB |
| 21 | DATA OUT UPIU 3 |
| 22 | Data Buffer Offset = 14000h |
| 23 | Data Transfer Count = 16KB |



## Figure 10.8 — Example for Data Transfer Count Mismatch

- 图号: Figure 10.8
- 类型: 结构图
- 所属章节: 10.7.12-10.7.13
- 图片: images/fig-10-8.png
- PDF 页: 172
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Device |
| 2 | Host |
| 3 | COMMAND UPIU(Write) |
| 4 | Expected Data |
| 5 | Transfer Length = 4MB |
| 6 | RTT UPIU |
| 7 | Data Buffer Offset = 00000h |
| 8 | Data Transfer Count = 32KB |
| 9 | DATA OUT UPIU |
| 10 | Data Buffer Offset = 00000h |
| 11 | Data Transfer Count = 25KB |
| 12 | Flags.D = 1 |
| 13 | RESPONSE UPIU |
| 14 | Status = CHECK CONDITION |
| 15 | SENSE KEY = ABORTED COMMAND |



## Figure 10.9 — Example for Data Out Transfer Rule 2

- 图号: Figure 10.9
- 类型: 结构图
- 所属章节: 10.7.12-10.7.13
- 图片: images/fig-10-9.png
- PDF 页: 173
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host |
| 2 | Device |
| 3 | COMMAND UPIU(Write) |
| 4 | Expected Data |
| 5 | Transfer Length = 4MB |
| 6 | RTT UPIU 1 |
| 7 | Data Buffer Offset = 00000h |
| 8 | Data Transfer Count = 48KB |
| 9 | Data Buffer Offset = 00000h |
| 10 | DATA OUT UPIU 1 |
| 11 | RTT UPIU 2 |
| 12 | Data Buffer Offset = 0C000h |
| 13 | Data Transfer Count = 48KB |
| 14 | Data Transfer Count = 32KB |
| 15 | Data Buffer Offset = 0C0000h |
| 16 | DATA OUT UPIU 2 |
| 17 | Data Transfer Count = 32KB |
| 18 | RTT UPIU 3 |
| 19 | Data Buffer Offset = 14000h |
| 20 | Data Transfer Count = 16KB |
| 21 | DATA OUT UPIU 3 |
| 22 | Data Buffer Offset = 14000h |
| 23 | Data Transfer Count = 16KB |



## Figure 10.10 — Example for Data Out Transfer Rule 3

- 图号: Figure 10.10
- 类型: 结构图
- 所属章节: 10.7.12-10.7.13
- 图片: images/fig-10-10.png
- PDF 页: 174
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Host |
| 2 | Device |
| 3 | COMMAND UPIU(Write) |
| 4 | LUN = 03h, Expected Data |
| 5 | Transfer Length = 4MB |
| 6 | COMMAND UPIU(Write) |
| 7 | LUN = 01h, Expected Data |
| 8 | Transfer Length = 8MB |
| 9 | LUN = 03h |
| 10 | RTT UPIU 1 |
| 11 | Data Buffer Offset = 00000h |
| 12 | Data Transfer Count = 48KB |
| 13 | LUN = 01h |
| 14 | RTT UPIU 2 |
| 15 | Data Buffer Offset = 00000h |
| 16 | Data Transfer Count = 32KB |
| 17 | DATA OUT UPIU 1 |
| 18 | LUN = 03h |
| 19 | Data Buffer Offset = 00000h |
| 20 | Data Transfer Count = 48KB |
| 21 | Data Segment = Data1 |
| 22 | DATA OUT UPIU 2 |
| 23 | LUN = 01h |
| 24 | Data Buffer Offset = 000000h |
| 25 | Data Transfer Count = 32KB |
| 26 | Data Segment = Data2 |



## Figure 10.11 — Example for Data Out of Order Transfer - 1

- 图号: Figure 10.11
- 类型: 结构图
- 所属章节: 10.7.14-10.7.15
- 图片: images/fig-10-11.png
- PDF 页: 175
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | hint information for the command or may include the hint for another command. |
| 2 | Let's assume |
| 3 | - "DATA #N-M“ means |
| 4 | that "M-th |
| 5 | DATA UPIU for COMMAND-N“ |
| 6 | - “Hint-#N” means that “Hint information for DATA of COMMAND-N” |
| 7 | - COMMAND #3 is to send 48KB data, COMMAND-#4 is to send 20KB data. |
| 8 | … |
| 9 | // Assume that there is no prior hint delivered to host for Data-#3 yet. |
| 10 | DATA #3-1 (4KB) without Hint |
| 11 | // sending 4KB data without relying on hint information |
| 12 | DATA #3-2 (20KB) with Hint-#3(16KB) |
| 13 | // sending 20KB data without relying on hint information |
| 14 | // (Hint information for remainder data(16KB) is sent together.) |
| 15 | DATA #3-3 (8KB) with Hint-#3(8KB) // sending 8KB data relying on hint information, |
| 16 | // (Hint information for remainder data(8KB) is sent together.) |
| 17 | DATA #3-4 (4KB) without Hint |
| 18 | // sending 4KB data relying on hint information, |
| 19 | // (Hint is not included, since all hint information is delivered already |
| 20 | .) |
| 21 | DATA #3-5 (12KB) with Hint-#4(16KB) // sending 12KB data relying on hint information, |
| 22 | // ( Hint for data of other Command-#4 may be included.) |
| 23 | … |
| 24 | DATA #4-1 (8KB) with Hint-#4(4KB) |
| 25 | // sending 8KB data relying on hint information |
| 26 | // (Hint information for remainder data(4KB) is sent together.) |
| 27 | DATA #4-2 (4KB) without Hint |
| 28 | DATA #4-3 (8KB) without Hint |



## Figure 10.12 — Example for Data Out of Order Transfer - 2

- 图号: Figure 10.12
- 类型: 结构图
- 所属章节: 10.7.14-10.7.15
- 图片: images/fig-10-12.png
- PDF 页: 176
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Hint issued |
| 2 | Any order |
| 3 | is ok. |
| 4 | 4KB |
| 5 | 8KB |
| 6 | 16KB |
| 7 | 0 8KB 24KB |
| 8 | 16KB |
| 9 | 8KB |
| 10 | Any order |
| 11 | is ok. |
| 12 | Data transferred |



## Figure 10.13 — UFS SCSI domain

- 图号: Figure 10.13
- 类型: 框图
- 所属章节: 10.8.1-10.8.6
- 图片: images/fig-10-13.png
- PDF 页: 177
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | 10.8.1 |
| 2 | UFS SCSI Domain |
| 3 | HOST DEVICE (Client) |
| 4 | UFS DEVICE (Server) |
| 5 | SCSI Initiator |
| 6 | SCSI Target |
| 7 | Logical Unit |
| 8 | Application Client |
| 9 | Device |
| 10 | LUN |
| 11 | Server |
| 12 | Task |
| 13 | Resources under the |
| 14 | Task |
| 15 | control of Logical Unit |
| 16 | Manager |
| 17 | (memory area, etc.) |
| 18 | 1 … M Application Clients |
| 19 | per Host |
| 20 | 1 … N Logical Units |
| 21 | per Device |
| 22 | UniPro Port |



## Figure 10.14 — Logical Unit Addressing

- 图号: Figure 10.14
- 类型: 框图
- 所属章节: 10.8.1-10.8.6
- 图片: images/fig-10-14.png
- PDF 页: 178
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | LUN Field in UPIU |
| 2 | UNIT_NUMBER_ID |
| 3 | WLUN_ID |
| 4 | WLUN_ID specifies whether a logical unit or a well known logical unit is being addressed: |
| 5 | - |
| 6 | a value of zero indicates a logical unit is being addressed, |
| 7 | - |
| 8 | a value of one indicates a well known logical unit is being addressed. |
| 9 | UNIT_NUMBER_ID specifies the unit number (LUN or W-LUN). |



## Figure 10.15 — SCSI Write

- 图号: Figure 10.15
- 类型: 框图
- 所属章节: 10.8.7-10.8.9
- 图片: images/fig-10-15.png
- PDF 页: 181
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | COMMAND UPIU |
| 2 | (WRITE CDB) |
| 3 | RTT UPIU |
| 4 | (DMA CONTEXT) |
| 5 | DATA OUT UPIU |
| 6 | (WRITE DATA) |
| 7 | ... |
| 8 | RTT UPIU |
| 9 | (DMA CONTEXT) |
| 10 | DATA OUT UPIU |
| 11 | (WRITE DATA) |
| 12 | RESPONSE UPIU |
| 13 | (STATUS INFO) |



## Figure 10.16 — SCSI Read

- 图号: Figure 10.16
- 类型: 框图
- 所属章节: 10.8.7-10.8.9
- 图片: images/fig-10-16.png
- PDF 页: 182
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | COMMAND UPIU |
| 2 | (READ CDB) |
| 3 | DATA IN UPIU |
| 4 | (READ DATA) |
| 5 | ... |
| 6 | DATA IN UPIU |
| 7 | (READ DATA) |
| 8 | RESPONSE UPIU |
| 9 | (STATUS INFO) |



## Figure 10.17 — Command without Data Phase

- 图号: Figure 10.17
- 类型: 框图
- 所属章节: 10.9.1-10.9.4
- 图片: images/fig-10-17.png
- PDF 页: 185
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Initiator device |
| 2 | Target device |
| 3 | Send SCSI Command request |
| 4 | SCSI Command Received indication |
| 5 | Command Complete Received confirmation |
| 6 | Send Command Complete response |



## Figure 10.18 — Command + Read Data Phase 1/2

- 图号: Figure 10.18
- 类型: 框图
- 所属章节: 10.9.7
- 图片: images/fig-10-18.png
- PDF 页: 191
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-10-18.png` 后补写。



## Figure 10.19 — Command + Read Data Phase 2/2

- 图号: Figure 10.19
- 类型: 框图
- 所属章节: 10.9.7
- 图片: images/fig-10-19.png
- PDF 页: 191
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-10-19.png` 后补写。



## Figure 10.20 — Command + Write Data Phase 1/2

- 图号: Figure 10.20
- 类型: 框图
- 所属章节: 10.9.7
- 图片: images/fig-10-20.png
- PDF 页: 193
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-10-20.png` 后补写。



## Figure 10.21 — Command + Write Data Phase 2/2

- 图号: Figure 10.21
- 类型: 框图
- 所属章节: 10.9.7
- 图片: images/fig-10-21.png
- PDF 页: 193
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Figure 10.20 — Command + Write Data Phase 1/2 |



## Figure 10.22 — Task Management Function

- 图号: Figure 10.22
- 类型: 框图
- 所属章节: 10.9.8
- 图片: images/fig-10-22.png
- PDF 页: 197
- 人工校对: 未校对

### 内容

图内无可提取文字（纯图形/位图），内容需人工阅读 `images/fig-10-22.png` 后补写。



## Figure 10.23 — UFS Query Function

- 图号: Figure 10.23
- 类型: 框图
- 所属章节: 10.9.9
- 图片: images/fig-10-23.png
- PDF 页: 200
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | Table 10.83 — Send Query Request UFS Transport Protocol Service |
| 2 | Argument |
| 3 | Implementation |
| 4 | Nexus |
| 5 | I_T nexus |
| 6 | Operation |
| 7 | Argument encoding the operation to be performed |
| 8 | Type |
| 9 | Indicates UFS defined or vendor-specific operation |
| 10 | Identifier |
| 11 | Identifier for descriptor type, attribute or flag |
| 12 | Length |
| 13 | Number of bytes to read or write |
| 14 | Index |
| 15 | Index reference for the descriptor, attribute or flag |
| 16 | Selector |
| 17 | Reserved |
| 18 | WriteData |
| 19 | Data to be written in a write query request |



## Figure 11.1 — UFS Command Layer

- 图号: Figure 11.1
- 类型: 框图
- 所属章节: 11.1
- 图片: images/fig-11-1.png
- PDF 页: 203
- 人工校对: 未校对

### 内容

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | UFS SCSI |
| 2 | UFS Native |
| 3 | Future expansion… |
| 4 | command set |
| 5 | command set |
| 6 | ( SPC, SBC ) |
| 7 | UFS Transport Protocol layer |
| 8 | UFS Interconnects layer |
| 9 | (MIPI UniPro and M-PHY) |



## Figure 12.1 — Purge Operation State Machine

- 图号: Figure 12.1
- 类型: 状态机
- 所属章节: 12.2.3
- 图片: images/fig-12-1.png
- PDF 页: 294
- 人工校对: 已校对（Trae 依正文状态转换表交叉核对 2026-09-24）

### 内容

图中出现的状态名（取自图内印刷文字，不含箭头方向；完整文字见下表）: `Idle`, `Purge op. in progress`（另有初始伪状态 `Power-on`）

转换关系（已依正文校正，2026-09-24）: 见下表。有正文转换表者以表为准（§12.2.3.3 的 Transition/Description 表即图内右侧内嵌的同名表，共 4 条编号转换；正文对该表逐条给出输入事件与输出结果）。

| # | 起点 | 终点 | 触发条件 | 依据 |
|---|---|---|---|---|
| 1 | Power-on | Idle | 上电/复位后 bPurgeStatus = 00h，purge 操作处于禁用状态（初始伪状态，图中无编号） | §12.2.3.3 |
| 2 | Idle | Idle | 转换 1：Set fPurgeEnable 且至少一个 LU 命令队列非空 → 设置失败（输出 Fail），bPurgeStatus = 04h | §12.2.3.3（Transition 1） |
| 3 | Idle | Purge op. in progress | 转换 2：Set fPurgeEnable 且所有 LU 命令队列为空 → 成功（输出 Success），bPurgeStatus = 01h，purge 操作开始 | §12.2.3.3（Transition 2） |
| 4 | Purge op. in progress | Idle | 转换 3：Clear fPurgeEnable（主机中断进行中的 purge）→ 输出 Success，bPurgeStatus = 02h | §12.2.3.3（Transition 3） |
| 5 | Purge op. in progress | Idle | 转换 4：purge 操作成功或失败完成时的自动转换 → bPurgeStatus = 03h（成功）/ 05h（失败） | §12.2.3.3（Transition 4） |

备注:
- 箭头方向已视读确认：Power-on → Idle 向下；Idle 上有一条自环（转换 1，标注 "Set fPurgeEnable / Fail"）；Idle → Purge op. in progress 向下（转换 2，标注 "Set fPurgeEnable / Success"）；Purge op. in progress → Idle 有两条回流箭头（转换 3 标注 "Clear fPurgeEnable / Success"，转换 4 标注 "Purge op. completed / Success or Fail"）。
- 图中右侧内嵌两张表：State ↔ bPurgeStatus 取值表（Idle = 00h, 02h, 03h, 04h, 05h；Purge op. in progress = 01h）与上表所用的 Transition/Description 表；图内标注 "Input / Output" 表示每条转换同时标出输入事件与输出结果（与正文表下 NOTE 1 一致）。
- bPurgeStatus 为 02h/03h/04h/05h 时，第一次被读取后自动清零回 00h（Idle）；00h 与 01h 不因读取而改变（§12.2.3.3）。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | State |
| 2 | bPurgeStatus |
| 3 | Power-on |
| 4 | Idle |
| 5 | 00h, 02h, 03h, 04h, 05h |
| 6 | Set fPurgeEnable / |
| 7 | Purge op. |
| 8 | 01h |
| 9 | Fail |
| 10 | in progress |
| 11 | (1) |
| 12 | Transition |
| 13 | Description |
| 14 | Idle |
| 15 | Set fPurgeEnable and LU |
| 16 | command queues not empty |
| 17 | Set fPurgeEnable and LU |
| 18 | command queues empty |
| 19 | Clear fPurgeEnable |
| 20 | Set fPurgeEnable / |
| 21 | (2) |
| 22 | (4) |
| 23 | Success |
| 24 | Automatic transition when the |
| 25 | purge operation completes |
| 26 | (3) |
| 27 | successfully or with failure |
| 28 | Purge op. |
| 29 | Purge op. completed / |
| 30 | Clear fPurgeEnable / |
| 31 | in progress |
| 32 | Success or Fail |
| 33 | Success |
| 34 | Input / Output |
| 35 | State |



## Figure 12.2 — Advanced RPMB Message Structure in EHS Field

- 图号: Figure 12.2
- 类型: 时序图
- 所属章节: 12.4.4-12.4.5
- 图片: images/fig-12-2.png
- PDF 页: 314
- 人工校对: 已校对（Trae 依正文 §12.4.5.1 编号步骤核对 2026-09-24）

### 内容

参与方/对象: Advanced RPMB Message 的 EHS field 字节布局（左侧为 64 字节 EHS field，右侧花括号标注 `EHS Header` 与 `EHS Data` 两段）

字段布局（已依正文校正，2026-09-24）: 见下表。以 §12.4.5.1 正文与 Table 12.13 的字段定义为准（§12.4.5.1 即图内右侧两段花括号所标注的分段）。

| # | 步骤/节点 | 说明 | 依据 |
|---|---|---|---|
| 1 | EHS field 字节 0 | `bLength` = 02h（Adv. RPMB）；bLength 以 32 字节为单位表示 EHS Header + EHS Data 的总长，故 64 字节对应 02h | §12.4.5.1 |
| 2 | EHS field 字节 1 | `bEHSType` = 01h（Adv. RPMB） | §12.4.5.1、§12.4.7.4 |
| 3 | EHS field 字节 2~3 | `wEHSSubType` | §12.4.5.1 |
| 4 | EHS Header = 字节 0~3 | 4 字节，含 bLength / bEHSType / wEHSSubType（图中第一段花括号） | §12.4.5.1 |
| 5 | EHS Data 字节 4~31 | `Advanced RPMB Meta Information`（28 字节）：Request/Response Message Type(2) + Nonce(16) + Write Counter(4) + Address/LUN(2) + Block Count(2) + Result(2) | §12.4.5.1、Table 12.13 |
| 6 | EHS Data 字节 32~63 | `MAC/Key`（32 字节）；其有效含义由 Request/Response Message Type 决定 | §12.4.5.1 |
| 7 | 整个 EHS field 字节 0~63 | Advanced RPMB Message = Meta Information 28 字节 + MAC/Key 32 字节 = 60 字节（不含 4 字节 EHS Header），EHS field 共 64 字节 | §12.4.5.1 |
| 8 | 承载位置 | EHS field 位于 COMMAND UPIU 与 RESPONSE UPIU；Advanced RPMB Data 走 DATA IN UPIU / DATA OUT UPIU 的 Data Segment，其大小须为 4KB 的整数倍 | §12.4.5.1 |
| 9 | Address/LUN 字段语义 | Authenticated Secure Write Protect Configuration Block Read/Write 请求用 LUN；Authenticated Data Read/Write 请求用 Address | Table 12.13（NOTE 1） |

备注:
- 图中无箭头，右侧两段绿色花括号把字节 0~3 标为 `EHS Header`、字节 4~63 标为 `EHS Data`；已视读确认（images/fig-12-2.png）。
- 类型字段标注为「时序图」，实际为 EHS field 字节布局图（字段结构图），依约束未改类型字段。
- 图中未出现 `Total EHS Length` 字段：该字段属 COMMAND UPIU 公共头部（Adv. RPMB 下为 02h），不在本图范围内，见 §12.4.7.4 与 Figure 12.15 等。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | EHS |
| 2 | bLength |
| 3 | bEHSType |
| 4 | wEHSSubType |
| 5 | Header |
| 6 | (02h for Adv. RPMB) |
| 7 | (01h for Adv. RPMB) |
| 8 | Advanced RPMB Meta Information (28 bytes) |
| 9 | EHS |
| 10 | Data |
| 11 | MAC/Key (32 bytes) |



## Figure 12.3 — Request Type Message Delivery

- 图号: Figure 12.3
- 类型: 时序图
- 所属章节: 12.4.7.1
- 图片: images/fig-12-3.png
- PDF 页: 322
- 人工校对: 已校对（Trae 依正文 §12.4.7.1 编号步骤核对 2026-09-24）

### 内容

参与方: `SCSI Initiator Device`（内含 `Application Client`、`Application Client Task Set`）→ `SCSI Target Device: UFS Device` → `RPMB well known logical unit`（内含 `Device Server`、`Task Manager`、`Task Set`）→ `RPMB Regions`（`RPMB Region`：`Authentication Key`、`Write Counter`、`Result Register`、`RPMB Data Area`、`Secure Write Protect Configuration Block`）

消息序列（已依正文校正，2026-09-24）: 见下表。本图只有一条箭头（`RPMB Message`，方向为 Initiator 侧 → `RPMB Regions`），箭头方向已视读确认。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Application Client → Application Client Task Set | 装载 `Data Out Buffer: RPMB Message`，并在 CDB 中指明目标 RPMB Region | §12.4.7.1 |
| 2 | 2 | Application Client Task Set → RPMB well known logical unit（经 I_T_L_Q Nexus） | `SECURITY PROTOCOL OUT`：CDB = `OPERATION CODE = B5h` + `SECURITY PROTOCOL = ECh` + `SECURITY PROTOCOL SPECIFIC = RPMB region` + `INC_512 = 0b` + `TRANSFER LENGTH`；Task Attribute 随命令携带 | §12.4.7.1、Table 12.21 |
| 3 | 3 | Task Set / Task Manager → `RPMB Regions` | `RPMB Message`（单一右向箭头；请求类型消息方向为 host → region） | §12.4.7.1 |
| 4 | — | 约束 | 一个 RPMB region 任一时刻只能处理一个 RPMB 操作；SECURITY PROTOCOL OUT 的 Flags.W 置 1（数据由 host 送向 device） | §12.4.7.1 |
| 5 | — | 约束 | `Expected Data Transfer Length` 取值见 Table 12.21（如 Authentication Key programming request = 512、Adv. RPMB 下 = 0） | Table 12.21 |

备注:
- 本图是结构/块图（左右两个 SCSI Device 框 + 内部对象），不是时序图；`RPMB Message` 箭头由 `SECURITY PROTOCOL OUT` 的 Task Set 侧指向 `RPMB Regions`。类型字段标注为「时序图」，疑为误判，依约束未改类型字段。
- 与 Figure 12.4 的唯一差异：本图为请求方向（SECURITY PROTOCOL OUT，OPERATION CODE = B5h，`Data Out Buffer`，箭头向右）；Figure 12.4 为响应方向（SECURITY PROTOCOL IN，OPERATION CODE = A2h，`Data In Buffer`，箭头向左）。
- 冲突提示：§12.4.4.3 正文写作「SECURITY PROTOCOL IN is used to send request messages to the device / SECURITY PROTOCOL OUT is used to request … response messages」，与本图、§12.4.7.1、§12.4.7.2 及 Table 12.21/12.22 相反，疑为 §12.4.4.3 两句次序互换；本表以 §12.4.7.1 为准。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | SCSI Initiator Device |
| 2 | SCSI Target Device: UFS Device |
| 3 | RPMB well known logical unit |
| 4 | Application Client |
| 5 | RPMB Regions |
| 6 | Device |
| 7 | Server |
| 8 | RPMB Region |
| 9 | Application Client Task Set |
| 10 | Authentication Key |
| 11 | SECURITY PROTOCOL OUT |
| 12 | Task |
| 13 | RPMB |
| 14 | Manager |
| 15 | I_T_L_Q Nexus |
| 16 | Write Counter |
| 17 | Message |
| 18 | CDB: SECURITY PROTOCOL OUT ( |
| 19 | OPERATION CODE = B5h |
| 20 | Task Set |
| 21 | Result Register |
| 22 | SECURITY PROTOCOL = ECh |
| 23 | SECURITY PROTOCOL SPECIFIC = RPMB region |
| 24 | SECURITY |
| 25 | RPMB Data Area |
| 26 | INC_512 = 0b |
| 27 | PROTOCOL |
| 28 | TRANSFER LENGTH ) |
| 29 | OUT |
| 30 | Task Attribute |
| 31 | Secure Write Protect |
| 32 | Configuration Block |
| 33 | Data Out Buffer: RPMB Message |
| 34 | etc. |



## Figure 12.4 — Response Type Message Delivery

- 图号: Figure 12.4
- 类型: 时序图
- 所属章节: 12.4.7.2
- 图片: images/fig-12-4.png
- PDF 页: 324
- 人工校对: 已校对（Trae 依正文 §12.4.7.2 编号步骤核对 2026-09-24）

### 内容

参与方: `SCSI Initiator Device`（内含 `Application Client`、`Application Client Task Set`）← `SCSI Target Device: UFS Device` → `RPMB well known logical unit`（内含 `Device Server`、`Task Manager`、`Task Set`）→ `RPMB Regions`（`RPMB Region`：`Authentication Key`、`Write Counter`、`Result Register`、`RPMB Data Area`、`Secure Write Protect Configuration Block`）

消息序列（已依正文校正，2026-09-24）: 见下表。本图只有一条箭头（`RPMB Message`，方向为 `RPMB Regions` → Initiator 侧，与 Figure 12.3 相反），箭头方向已视读确认。

| # | 顺序 | 发起方 → 接收方 | 消息 | 依据 |
|---|---|---|---|---|
| 1 | 1 | Application Client → Application Client Task Set | 请求 RPMB Region 把 RPMB Message 送入 `Data In Buffer`，并在 CDB 的 SECURITY PROTOCOL SPECIFIC 字段指明 RPMB Region ID | §12.4.7.2 |
| 2 | 2 | Application Client Task Set → RPMB well known logical unit（经 I_T_L_Q Nexus） | `SECURITY PROTOCOL IN`：CDB = `OPERATION CODE = A2h` + `SECURITY PROTOCOL = ECh` + `SECURITY PROTOCOL SPECIFIC = RPMB region` + `INC_512 = 0b` + `ALLOCATION LENGTH`；Task Attribute 随命令携带 | §12.4.7.2、Table 12.22 |
| 3 | 3 | `RPMB Regions` → Task Set / Task Manager | `RPMB Message`（单一左向箭头；响应类型消息方向为 region → host） | §12.4.7.2 |
| 4 | — | 用途 | 用于取回前一操作的结果、读取 Write Counter、读取 RPMB data area 数据或读取 Secure Write Protect Configuration Block 内容 | §12.4.7.2 |
| 5 | — | 约束 | SECURITY PROTOCOL IN 的 Flags.R 置 1（数据由 device 送向 host）；RPMB Message 由一条或多条 DATA IN UPIU 承载，单条 DATA IN UPIU 数据量不超过 bMaxDataInSize | §12.4.7.2 |
| 6 | — | 约束 | `Expected Data Transfer Length` 取值见 Table 12.22（如 Write Counter read response 在 Adv. RPMB 下 = 0） | Table 12.22 |

备注:
- 本图是结构/块图（左右两个 SCSI Device 框 + 内部对象），不是时序图；`RPMB Message` 箭头由 `RPMB Regions` 指向 Initiator 侧的 Task Set。类型字段标注为「时序图」，疑为误判，依约束未改类型字段。
- 与配对图 Figure 12.3 的差异：命令由 SECURITY PROTOCOL OUT（B5h、Data Out Buffer、右向）改为 SECURITY PROTOCOL IN（A2h、Data In Buffer、左向）；其余参与方与对象构成完全相同。
- 冲突提示：§12.4.4.3 正文把 SPI/SPO 与请求/响应的对应写反（详见 Figure 12.3 备注），本表以 §12.4.7.2 为准。

图内印刷文字（按阅读顺序，逐字转录自 PDF 文本层）:

| # | 文字 |
|---|---|
| 1 | SCSI Initiator Device |
| 2 | SCSI Target Device: UFS Device |
| 3 | RPMB well known logical unit |
| 4 | Application Client |
| 5 | RPMB Regions |
| 6 | Device |
| 7 | Server |
| 8 | RPMB Region |
| 9 | Application Client Task Set |
| 10 | Authentication Key |
| 11 | SECURITY PROTOCOL IN |
| 12 | Task |
| 13 | RPMB |
| 14 | Manager |
| 15 | I_T_L_Q Nexus |
| 16 | Write Counter |
| 17 | Message |
| 18 | CDB: SECURITY PROTOCOL IN ( |
| 19 | OPERATION CODE = A2h |
| 20 | Task Set |
| 21 | Result Register |
| 22 | SECURITY PROTOCOL = ECh |
| 23 | SECURITY PROTOCOL SPECIFIC = RPMB region |
| 24 | SECURITY |
| 25 | RPMB Data Area |
| 26 | INC_512 = 0b |
| 27 | PROTOCOL |
| 28 | ALLOCATION LENGTH ) |
| 29 | IN |
| 30 | Task Attribute |
| 31 | Secure Write Protect |
| 32 | Configuration Block |
| 33 | Data In Buffer: RPMB Message |
| 34 | etc. |


