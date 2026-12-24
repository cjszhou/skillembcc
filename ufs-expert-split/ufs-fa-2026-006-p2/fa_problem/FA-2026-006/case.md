---
case_id: "FA-2026-006"
title: "OSC 频率偏低（CP 阶段符合规格、封装后明显偏移，怀疑封装过程）"
status: "root-cause-candidate"
sensitivity: "confidential"
product_id: "SM2754BB1（X0909 p11/p12 使用 SM2754BB1U 标注）"
hardware_version: "unknown"
firmware_version: "unknown"
ufs_version: "unknown"
host_platform: "unknown"
first_reported: "unknown"
source_report: "SM2754BB1_UnionMem_OSC slow issue_X0718.pdf（18 页）+ SM2754BB1_UnionMem_OSC slow issue_X0909.pdf（16 页）"
---

# 问题定义

SM2754BB1 的 OSC（内部振荡器）频率偏低问题：失效样品在 CP（Chip Probing）阶段的 OSC 数据符合 CP SPEC，但封装后量测得到的 OSC 明显偏低，两阶段结果存在明显落差。X0909 报告据此怀疑是**封装阶段**造成的影响，并给出面向封装的三条建议；X0718 报告则以「Wafer Data Comparison is on-going」「FT-Trim Flow is under discussion」收尾，未闭环。

本案例由两份同一问题的不同版本报告构成，X0909（16 页）较 X0718（18 页）新、结论更靠后。

## 客户/测试反馈

- 报告未给出客户原文描述或投诉编号；问题以「模组厂A OSC slow issue」形式立项（两份报告封面）。
- X0909 p4 明确「根據模组厂A提供量測的結果，換算Sample的OSC如下表」——封装后量测数据由模组厂A提供。
- X0718 p6 记「In SMI, we got 1-bit UART width on Fail #2」，说明 SMI 侧独立做过波形量测。
- X0718 p13 与 X0909 p15 均记录 SMI 对该失效样品启动了 FA（Failure Analysis）。

## 影响范围

- 影响对象：OSC 频率偏低的失效样品（Fail Sample），具体数量未提供。
- 影响阶段：封装后量测阶段显现；CP 阶段（CP1/CP2）数据正常。
- 报告未说明影响的出货批次、机型或失效比例（`unknown`）。
- X0909 p12 的 WAT 图表中出现「UFS3.1」分组标签，报告未明确产品 UFS 版本（`unknown`）。

## 发生条件与复现率

- 报告未提供复现率、复现条件或失效分布（`unknown`）。
- 已记录的观测条件：
  - OSC 频率由 1-bit UART 宽度换算得到，baud rate 9600 时 FW 设 UART counter 2604 为 1-bit UART（X0718 p5）。
  - 高温 OSC 较慢（X0718 p4）。
  - 去封装（Decap）后 OSC 仍异常（X0718 p13、X0909 p15）。

## 批次、样品与测试阶段

报告未提供 Lot 号（`unknown`）；涉及的 wafer 与样品信息如下（均按原值保留）：

| 来源 | 样品 | Wafer | x | y | bin | 备注 |
|---|---|---|---:|---:|---:|---|
| X0718 p14 | Fail #1 | P41W88_03 | 30 | 45 | 1 | OSC_TRIM(CP) = 0x40、OSC_TRIM(EFUSE) = 0x40 |
| X0718 p14 | Fail #2 | P41W88_03 | 47 | 47 | 1 | OSC_TRIM(CP) = 0x3F、OSC_TRIM(EFUSE) = 0x3F |
| X0718 p14 | Pass #1 | P41W88_03 | 41 | 45 | 1 | OSC_TRIM 栏位空白 |
| X0718 p14 | Pass #2 | P41W88_03 | 36 | 45 | 1 | OSC_TRIM 栏位空白 |
| X0909 p11 | PKK995#18（CP2 数据） | PKK995 | — | — | — | BG（bandgap）数据统计图 |
| X0909 p12 | PKK995#18、P41W88#03 | PKK995 / P41W88 | — | — | — | 全片 WAT（ISAT_N4 / ISAT_P3） |

测试阶段：

| 阶段 | 说明 | 来源 |
|---|---|---|
| CP1 | HT = 90°C，SPEC 24.5MHz ±2% | X0718 p3、X0909 p2/p3 |
| CP2 | LT = -30°C，SPEC 25MHz +3%~-4% | X0718 p3、X0909 p2/p3 |
| After Package | 封装后 1-bit UART 宽度换算 OSC | X0718 p5/p6、X0909 p4 |
| After Decap | 去封装后再次量测 1-bit UART 宽度 | X0718 p13、X0909 p15 |

## 已知版本和环境

- 主控：SM2754BB1（两份报告封面）；X0909 p11/p12 标注为 SM2754BB1U。
- 封装后量测样品丝印：料号 UUHMGKH64GSBB（模组厂A）（X0718 p10、X0909 p8）。
- OSC 量测方式：1-bit UART 宽度换算，baud rate 9600，FW 设 UART counter 2604（X0718 p5）。
- 示波器截图时间戳：Monday, June 24, 2024（X0718 p5）；报告内未出现报告日期，`first_reported` 记 `unknown`。
- FW 版本、硬件版本、Host 平台：报告未提供（`unknown`）。

## 规格与频率范围（两份报告一致）

| 项目 | 规格 | 换算范围 | 来源 |
|---|---|---|---|
| CP1（HT=90C） | 24.5MHz ±2% | 24.01 ~ 24.99MHz | X0718 p3、X0909 p2 |
| CP2（LT=-30C） | 25MHz +3%~-4% | 24.00 ~ 25.75MHz | X0718 p3、X0909 p2 |
| 温度 variation | 2% | — | X0718 p4、X0909 p2 |
| 全范围 | Min. 24.00MHz、Max. 25.75MHz | — | X0718 p4、X0718 p17 |

算术校验：24.5 × (1±2%) = 24.01 / 24.99 ✓；25 × 1.03 = 25.75、25 × 0.96 = 24.00 ✓，与「Min 24.00MHz、Max 25.75MHz」一致。

## CP 阶段 OSC 数据

### X0718 p14 Review CP Data（完整转录）

| 样品 | Wafer | x | y | bin | OSC @CP1 (MHz) | OSC @CP2 (MHz) | OSC_TRIM (CP) | OSC_TRIM (EFUSE) |
|---|---|---:|---:|---:|---:|---:|---|---|
| Fail #1 | P41W88_03 | 30 | 45 | 1 | 24.54 | 24.97 | 0x40 | 0x40 |
| Fail #2 | P41W88_03 | 47 | 47 | 1 | 24.45 | 24.88 | 0x3F | 0x3F |
| Pass #1 | P41W88_03 | 41 | 45 | 1 | 24.42 | 24.60 | （空白） | （空白） |
| Pass #2 | P41W88_03 | 36 | 45 | 1 | 24.51 | 24.54 | （空白） | （空白） |

报告解释（原文）：Compared the OSC_TRIM data, it is same. Compared the OSC between fail and pass sample, no big difference.

算术校验：4 颗样品的 OSC@CP1 均落在 CP1 规格 24.01~24.99MHz 内；OSC@CP2 均落在 CP2 规格 24.00~25.75MHz 内。Fail #1 与 Fail #2 的 OSC_TRIM(CP) 与 OSC_TRIM(EFUSE) 相同（0x40/0x40、0x3F/0x3F）✓。

### X0909 p3 OSC Slow Analysis(2)（完整转录，efuse information）

| Lot（原文列名） | Stage | OSC(MHZ) | Stage | OSC (MHZ) |
|---|---|---:|---|---:|
| Fail Sample#1 | CP1 | 24.44987869 | CP2 | 24.8756218 |
| Fail Sample#2 | CP1 | 24.53987694 | CP2 | 24.96878815 |

注：原表第一列列名为「Lot」，但填入的是样品编号（Fail Sample#1/#2），报告未给出实际 Lot 号，【待确认】。

算术校验：Fail Sample#1 CP1 24.44987869 ∈ 24.01~24.99 ✓，CP2 24.8756218 ∈ 24.00~25.75 ✓；Fail Sample#2 CP1 24.53987694 ✓，CP2 24.96878815 ✓。报告原文亦称「符合以下criteria」。

### 两份报告 CP 数据的交叉核对

| X0718 p14 | X0909 p3 | 数值吻合情况 |
|---|---|---|
| Fail #1：CP1 24.54 / CP2 24.97 | Fail Sample#2：CP1 24.53987694 / CP2 24.96878815 | 吻合（≈24.54 / ≈24.97） |
| Fail #2：CP1 24.45 / CP2 24.88 | Fail Sample#1：CP1 24.44987869 / CP2 24.8756218 | 吻合（≈24.45 / ≈24.88） |

【待确认】数值吻合但样品编号相反，提示两份报告的 Fail Sample 编号可能互换；报告未给出样品映射说明，不得自行改写编号。

## 封装后量测 OSC 数据

### X0718 p5 / p6（1-bit UART 宽度换算）

| 来源页 | 样品标注 | UART 1-bit 宽度 | 换算过程 | OSC |
|---|---|---|---|---|
| X0718 p5 | 未标注样品号（波形截图，2024-06-24） | 109.89us | 109.89us/2604 = 42.20ns per cycle；1000/42.20ns | 23.70MHz |
| X0718 p6 | Fail #2 | 113.33us | 113.33us/2604 = 43.52ns per cycle；1000/43.52ns | 22.98MHz |
| X0718 p6 | Pass Sample | 103.3us | — | 25.21MHz |

算术校验：109.89/2604 = 42.20ns → 1000/42.20 = 23.70MHz ✓；113.33/2604 = 43.52ns → 1000/43.52 = 22.98MHz ✓；103.3/2604 = 39.67ns → 1000/39.67 = 25.21MHz ✓。

### X0909 p4 OSC Slow Analysis(3)（完整转录，模组厂A提供量测）

| After Package | UART 1 bit time in 9600 baud rate(us) | OSC Frequency(MHz) |
|---|---:|---:|
| Pass Sample#1 | 103.3 | 25.2 |
| Fail Sample#1 | 109.89 | 23.7 |
| Fail Sample#2 | 109.89 | 23.7 |

算术校验：109.89/2604 = 42.20ns → 23.70MHz ✓；103.3/2604 = 39.67ns → 25.21MHz（报告取 25.2）✓。

### CP 阶段与封装后的落差（本次结构化计算）

| 对比 | CP 阶段 OSC | 封装后 OSC | 落差 |
|---|---:|---:|---:|
| Fail 样品 CP1 值 vs 封装后 | 24.44987869 ~ 24.53987694MHz | 23.7MHz | −0.75 ~ −0.84MHz（约 −3.1% ~ −3.4%） |
| Fail 样品 CP2 值 vs 封装后 | 24.8756218 ~ 24.96878815MHz | 23.7MHz | −1.18 ~ −1.27MHz（约 −4.7% ~ −5.1%） |

注：由于两份报告的样品编号存在互换可能（见上节【待确认】），上表按区间对比，不主张样品级一一对应。X0718 p6 另记 Fail #2 为 22.98MHz，与 X0909 p4 的 23.7MHz 不一致，【待确认】。

## 破坏性与非破坏性分析结果

| 分析项 | 样品 | 结果（原文） | 来源 |
|---|---|---|---|
| X-ray Inspection | Sample #1 | No obvious abnormality was found. | X0718 p7~p11、X0909 p5~p9 |
| SAT Inspection | Sample #1 | No obvious abnormality was found. | X0718 p7、p12；X0909 p5、p10 |
| Decap 后 OSC | Fail Sample#1 | After decap, OSC still abnormal；113.22us → 23.00MHz | X0718 p13、X0909 p15 |
| CP2 阶段 BG 数据 | PKK995#18 | BG is normal（BG_INT_ANA 121 p-value = 0.2426；BG_Vdet 3 p-value = 0.3921；RMA 红点落在正常分布内） | X0909 p11 |
| 全片 WAT | 6 个 wafer | SM2754BB1U All wafer WAT are normal（ISAT_N4 / ISAT_P3 均在 FF/SS 界限内） | X0909 p12 |
| M6 层 OM | 失效样品 | No obvious abnormality was found by OM inspection；标注 OSC IP 坐标（727.21, 3015.0） | X0909 p13 |
| M6 层 SEM | 失效样品（5 站点） | M6 layer is normal | X0909 p14 |

SEM 量测值（X0909 p14）：

| Site 1 | Site 2 | Site 3 | Site 4 | Site 5 |
|---:|---:|---:|---:|---:|
| 59.5nm | 59.5nm | 55.6nm | 55.6nm | 69.5nm |

算术校验：报告未给出 SEM 目标值或规格上下限，无法做数值一致性校验；仅 5 个站点量测值可完整读出。

Decap 后 OSC 换算校验：113.22us/2604 = 43.48ns → 1000/43.48 = 23.00MHz ✓（X0909 p15 取 23）。

【待确认】去封装后 OSC 仍异常（23.00MHz），与「封装机械应力导致可逆频偏」的预期存在张力（若为纯机械应力，去除 mold compound 后应恢复）；报告未对该现象作出解释。

## 当前缺失信息

- Lot 号、失效样品数量与失效比例（`unknown`）。
- FW 版本、硬件版本、Host 平台、产品 UFS 版本（`unknown`）。
- 复现条件与复现率（`unknown`）。
- 两份报告 Fail Sample 编号的对应关系（数值吻合但编号相反，【待确认】）。
- 封装厂研磨参数（研磨轮压力值/速度）实测值、die 减薄厚度、MC compound 的 modulus/CTE 实际搭配（报告仅列为建议确认项）。
- 封装应力仿真或应力-频偏的相关性数据。
- X0718 p15「Wafer Data Comparison」的实际比较数据（该页仅有 on-going 说明）。
- X0718 p16 FT-Trim Flow 的 Q1~Q3 结论与最终方案。