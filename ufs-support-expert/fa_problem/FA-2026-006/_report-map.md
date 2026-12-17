# FA-2026-006 报告地图

本案例包含两份同一问题的不同版本报告（X0909 较 X0718 新、结论更靠后），报告地图分两张表。

## 来源文件 1：`downloads/SM2754BB1_UnionMem_OSC slow issue_X0718.pdf`（共 18 页）

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面：SM2754BB1 模组厂A OSC slow issue | 无分析内容 | 报告本身 | 标题与主控代号 | 无分析内容 |
| 2 | Agenda | 无分析内容 | — | 目录：Background / Fail Sample Analysis / Physical Failure Analysis / Review CP Data / Wafer Data Comparison / FT-Trim Flow | 无分析内容 |
| 3 | Background – CP SPEC (1) | 背景/规格 | SM2754BB1 OSC | CP1(HT=90C) 24.5MHz ±2%、CP2(LT=-30C) 25MHz +3%~-4%；直方图标示 CP1 25MHz、CP2 25.3MHz 红线与 24.25/25.75 虚线 | evidence/images/page-003-histogram.png、evidence-index.md（E001） |
| 4 | Background – CP SPEC (2) | 背景/规格 | SM2754BB1 OSC | Temperature variation 2%；High temperature has slower OSC；Min. frequency 24.00MHz、Max. 25.75MHz | case.md、evidence-index.md（E002） |
| 5 | Fail Sample Analysis – OSC Frequency (1) | 测试数据（波形） | 失效样机（未标样品号） | baud rate 9600 时 FW 设 UART counter 2604 为 1-bit UART；109.89us/2604 = 42.20ns → 23.70MHz；示波器截图（2024-06-24） | evidence/images/page-005-waveform.png、evidence-index.md（E003） |
| 6 | Fail Sample Analysis – OSC Frequency (2) | 测试数据（波形） | Fail #2 与 Pass 样品 | Fail #2：113.33us/2604 = 43.52ns → 22.98MHz；Pass 样品 1-bit UART width 103.3us → 25.21MHz；波形上标注 113.33/226.77/226.8/226.84/113.46us | evidence/images/page-006-waveform.png、evidence-index.md（E004） |
| 7 | Failure Analysis and Result Summary | 阶段结论 | Sample #1 | 非破坏性分析：X-ray Inspection = No obvious abnormality was found；SAT Inspection = No obvious abnormality was found；附样品丝印照片 | evidence-index.md（E005） |
| 8 | X-ray Inspection (Flash part) | X-ray | Sample #1 | Flash 区整版与绿框放大 4 图；No obvious abnormality was found | evidence/images/page-008-xray-flash.png、evidence-index.md（E006） |
| 9 | X-ray Inspection (Controller part) | X-ray | Sample #1 | 主控 bump 阵列黄框放大图；No obvious abnormality was found | evidence/images/page-009-xray-controller.png、evidence-index.md（E007） |
| 10 | X-ray Inspection (Controller X-axis view) | X-ray | Sample #1 | 主控 X 轴剖视图；丝印可见料号 UUHMGKH64GSBB（模组厂A）；No obvious abnormality was found | evidence/images/page-010-xray-xaxis.png、evidence-index.md（E008） |
| 11 | X-ray Inspection (Controller Y-axis view) | X-ray | Sample #1 | 主控 Y 轴剖视图；No obvious abnormality was found | evidence/images/page-011-xray-yaxis.png、evidence-index.md（E009） |
| 12 | SAT Inspection | SAT | Sample #1 | Focus on die 与 Through scan 两图；No obvious abnormality was found by SAT inspection | evidence/images/page-012-sam.png、evidence-index.md（E010） |
| 13 | Fail #1 OSC frequency after de-cap | 破坏性分析（Decap） | Fail Sample #1 | After Decap：UART 1 bit time 113.22us → OSC 23.00MHz；After decap, OSC still abnormal | evidence/images/page-013-table.png、evidence-index.md（E011） |
| 14 | Review CP Data | 测试数据（CP） | 4 颗样品 | 表格：Wafer P41W88_03、x/y/bin、OSC@CP1、OSC@CP2、OSC_TRIM(CP)、OSC_TRIM(EFUSE)；结论：OSC_TRIM 相同、fail 与 pass 的 OSC 无大差异 | evidence/images/page-014-table.png、case.md、evidence-index.md（E012） |
| 15 | Wafer Data Comparison | 阶段结论 | 全部 | 仅「Just got wafer data, analysis is on-going.」，无数据 | evidence-index.md（E013）、conclusion.md |
| 16 | FT-Trim Flow | 纠正措施（讨论中） | FT-Trim 流程 | 4 步流程（量测 OSC/1-bit UART → 计算 OSC TRIM offset → 存 efuse 或 NAND → FW 实现）；Q1~Q3 待确认 | evidence-index.md（E014） |
| 17 | Summary | 阶段结论 | 全部 | CP 阶段 OSC 范围 24.00~25.75MHz；X-ray/SAT 未见明显异常；decap 后 OSC 仍异常；CP data 与 pass 样品相似；Wafer Data Comparison is on-going；FT-Trim Flow is under discussion | conclusion.md、evidence-index.md（E015） |
| 18 | Thank You | 无分析内容 | — | 版权与商标声明 | 无分析内容 |

## 来源文件 2：`downloads/SM2754BB1_UnionMem_OSC slow issue_X0909.pdf`（共 16 页）

注：该报告全篇带水印「原报告标注：客户机密（已脱敏）」。

| PDF 页 | 页面标题 | 内容类型 | 核心对象 | 关键内容 | 产物位置 |
|---:|---|---|---|---|---|
| 1 | 封面：SM2754BB1 模组厂A OSC slow issue | 无分析内容 | 报告本身 | 标题与主控代号 | 无分析内容 |
| 2 | OSC Slow Analysis(1) | 背景/规格 | SM2754BB1 OSC | CP1(HT=90C) 24.5MHz ±2%、CP2(LT=-30C) 25MHz +3%~-4%、温度 variation 2%；直方图标示 CP1 25MHz、CP2 25.3MHz | evidence/images/page-002-histogram.png、evidence-index.md（E016） |
| 3 | OSC Slow Analysis(2) | 测试数据（efuse CP） | Fail Sample#1、#2 | 根据 efuse information 调阅 CP 阶段 2 颗 fail sample 的 OSC：Fail Sample#1 CP1 24.44987869 / CP2 24.8756218；Fail Sample#2 CP1 24.53987694 / CP2 24.96878815；均符合 CP1 24.5MHz±2%、CP2 25MHz +3%~-4% criteria | evidence/images/page-003-table.png、case.md、evidence-index.md（E017） |
| 4 | OSC Slow Analysis(3) | 测试数据（封装后量测） | Pass Sample#1、Fail Sample#1、#2 | 根据模组厂A提供量测换算：Pass Sample#1 103.3us → 25.2MHz；Fail Sample#1 109.89us → 23.7MHz；Fail Sample#2 109.89us → 23.7MHz | evidence/images/page-004-table.png、case.md、evidence-index.md（E018） |
| 5 | Failure Analysis and Result Summary | 阶段结论 | 失效样品 | X-ray Inspection = No obvious abnormality was found；SAT Inspection = No obvious abnormality was found | evidence-index.md（E019） |
| 6 | X-ray Inspection (Flash part) | X-ray | Sample #1 | Flash 区整版与绿框放大 4 图；No obvious abnormality was found | evidence/images/page-006-xray-flash.png、evidence-index.md（E020） |
| 7 | X-ray Inspection (Controller part) | X-ray | Sample #1 | 主控 bump 阵列黄框放大图；No obvious abnormality was found | evidence/images/page-007-xray-controller.png、evidence-index.md（E021） |
| 8 | X-ray Inspection (Controller X-axis view) | X-ray | Sample #1 | 主控 X 轴剖视图；丝印可见料号 UUHMGKH64GSBB（模组厂A）；No obvious abnormality was found | evidence/images/page-008-xray-xaxis.png、evidence-index.md（E022） |
| 9 | X-ray Inspection (Controller Y-axis view) | X-ray | Sample #1 | 主控 Y 轴剖视图；No obvious abnormality was found | evidence/images/page-009-xray-yaxis.png、evidence-index.md（E023） |
| 10 | SAT Inspection | SAT | Sample #1 | Focus on die 与 Through scan 两图；No obvious abnormality was found by SAT inspection | evidence/images/page-010-sam.png、evidence-index.md（E024） |
| 11 | （无标题）SM2754BB1U PKK995#18 at CP2 data, BG is normal, | 电性分析（统计） | PKK995#18（CP2 数据） | 2 张 Normal Quantile Plot：BG_INT_ANA 121（p-value = 0.2426）、BG_Vdet 3（p-value = 0.3921）；RMA_Group 分 Normal（蓝）与 RMA（红），红点落在正常分布范围内 | evidence/images/page-011-curve.png、evidence-index.md（E025） |
| 12 | （无标题）SM2754BB1U All wafer WAT are normal. | 测试数据（WAT） | 6 个 wafer | ISAT_N4 与 ISAT_P3 趋势图，含 FF / SS 界限；wafer 序列 P14P17_07、P01Y53_01、P01Y75_01、P3YH74_13、PKK995_18、P41W88_03，标注 UFS3.1、PKK995#18、P41W88#03 | evidence/images/page-012-curve.png、evidence-index.md（E026） |
| 13 | De-layer and OM Inspection (M6 layer) | 显微观察（OM） | 失效样品 | M6 层 OM 图与版图定位图；标注 OSC IP（坐标 727.21, 3015.0）；No obvious abnormality was found by OM inspection | evidence/images/page-013-om.png、evidence-index.md（E027） |
| 14 | SEM Inspection (M6 layer) | 显微观察（SEM） | 失效样品 | 5 个站点：Site 1 = 59.5nm、Site 2 = 59.5nm、Site 3 = 55.6nm、Site 4 = 55.6nm、Site 5 = 69.5nm；M6 layer is normal | evidence/images/page-014-sem.png、case.md、evidence-index.md（E028） |
| 15 | Summary | 阶段结论 | 全部 | 量测换算 fail Sample 的 OSC 与 CP 阶段结果有明显落差，怀疑封装过程造成影响；3 条封装建议（确认研磨参数、die 减薄厚度、MC compound modulus/CTE 搭配）；After Decap：Fail Sample#1 113.22us → 23MHz | evidence/images/page-015-table.png、conclusion.md、evidence-index.md（E029） |
| 16 | Thank You | 无分析内容 | — | 版权与商标声明 | 无分析内容 |

## 增量关系（X0718 → X0909）

| 维度 | X0718（18 页） | X0909（16 页） | 增量说明 |
|---|---|---|---|
| 怀疑方向 | 未给出封装方向结论；Summary 仅列 CP data 相似、Wafer Data Comparison on-going | 明确提出「怀疑封装过程造成影响」 | X0909 把怀疑方向从 wafer/CP 转向封装阶段 |
| CP 阶段数据 | p14 给出 4 颗样品的 OSC@CP1/CP2 与 OSC_TRIM（CP/EFUSE） | p3 补充 efuse information 中 2 颗 fail sample 的 CP1/CP2 OSC 精确值 | X0909 用 efuse 原始 CP 数据证明 CP 阶段符合 criteria |
| 封装后量测 | 仅 p5/p6 的 1-bit UART 换算 | p4 汇总 3 颗样品（Pass#1 与 Fail#1/#2）的封装后量测，并与 CP 阶段对比出明显落差 | X0909 建立「CP 正常 vs 封装后偏移」的对比 |
| 破坏性/物理分析 | X-ray、SAT、Decap（p8~p13） | X-ray、SAT（p6~p10）、OM（M6 层，p13）、SEM（M6 层，p14），另补 CP2 BG 数据（p11）与全片 WAT（p12） | X0909 增加去层/OM/SEM 与 WAT、BG 数据，未再重做 Decap 结论（沿用 X0718 的 decap 结果） |
| 建议 | FT-Trim Flow 仅列流程与 Q1~Q3，under discussion | 给出 3 条封装建议（研磨参数、die 减薄、MC compound modulus/CTE） | X0909 新增面向封装厂的具体建议 |
| 闭环状态 | Wafer Data Comparison on-going、FT-Trim Flow under discussion | 怀疑封装过程造成影响，未给出验证结果 | 两份报告均未闭环 |