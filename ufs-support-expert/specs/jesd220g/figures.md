# JESD220G — 图表结构化描述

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
