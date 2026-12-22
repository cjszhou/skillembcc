# FA-2026-006 证据索引

来源文件：
- `downloads/SM2754BB1_UnionMem_OSC slow issue_X0718.pdf`（18 页，记为 **PDF-X0718**）
- `downloads/SM2754BB1_UnionMem_OSC slow issue_X0909.pdf`（16 页，记为 **PDF-X0909**，较新）

状态取值：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`。

## 主表

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | PDF-X0718 p3 | 图像+文字 | SM2754BB1 OSC | CP trim data distribution（直方图） | CP1(HT=90C) Trim data distribution 与 CP2(LT=-30C) Trim data distribution；For STA timing request：CP1 24.5MHz ±2%、CP2 25MHz +3%~-4%；直方图红线标注 CP1: 25MHz、CP2: 25.3MHz，虚线 24.25 与 25.75 | 作为 OSC 规格背景 | 【实测现象】 |
| E002 | PDF-X0718 p4 | 文字 | SM2754BB1 OSC | 规格说明 | Temperature variation is 2%；High temperature has slower OSC；Min. frequency is 24.00MHz, Max. frequency is 25.75MHz | 作为 OSC 规格背景（高温 OSC 较慢） | 【实测现象】 |
| E003 | PDF-X0718 p5 | 图像+文字 | 失效样机（未标样品号） | 1-bit UART 宽度波形量测 | When baud rate is 9600, FW set UART counter 2604 as 1-bit UART；109.89us/2604 = 42.20ns per cycle，1000/42.20ns = 23.70MHz；示波器截图（CH1 1.00V、CH3 0.0V，500us/div，时间戳 Monday, June 24, 2024） | 依 1-bit UART 宽度换算得到 OSC 频率 | 【实测现象】 |
| E004 | PDF-X0718 p6 | 图像+文字 | Fail #2 / Pass Sample | 1-bit UART 宽度波形量测 | In SMI, we got 1-bit UART width on Fail #2：113.33us/2604 = 43.52ns per cycle，1000/43.52ns = 22.98MHz；波形标注 113.33us、226.77us、226.8us、226.84us、113.46us；For Pass Sample, 1-bit UART width is 103.3us, OSC is 25.21MHz | 失效样品 OSC 明显低于 pass 样品 | 【实测现象】 |
| E005 | PDF-X0718 p7 | 图像+文字 | Sample #1 | 非破坏性分析汇总 | 表格：Category = Non-destructive Analysis；X-ray Inspection = No obvious abnormality was found；SAT Inspection = No obvious abnormality was found；附样品丝印照片（料号 UUHMGKH64GSBB，模组厂A） | SMI 对失效样品启动 FA | 【实测现象】 |
| E006 | PDF-X0718 p8 | 图像+文字 | Sample #1（flash 区） | X-ray | Flash 区整版 X-ray 图 + 绿框放大 4 图（可见走线、焊球、开孔） | No obvious abnormality was found by X-ray inspection | 【实测现象】 |
| E007 | PDF-X0718 p9 | 图像+文字 | Sample #1（主控区） | X-ray | 主控 bump 阵列黄框放大图（可见规则焊球阵列与走线） | No obvious abnormality was found by X-ray inspection | 【实测现象】 |
| E008 | PDF-X0718 p10 | 图像+文字 | Sample #1（主控 X 轴剖视图） | X-ray | X-axis view：主控剖视图中可见基板、die、焊球；样品丝印可见「料号 UUHMGKH64GSBB（模组厂A）」「2422-RS」 | No obvious abnormality was found by X-ray inspection | 【实测现象】 |
| E009 | PDF-X0718 p11 | 图像+文字 | Sample #1（主控 Y 轴剖视图） | X-ray | Y-axis view：主控剖视图中可见基板、die、焊球 | No obvious abnormality was found by X-ray inspection | 【实测现象】 |
| E010 | PDF-X0718 p12 | 图像+文字 | Sample #1 | SAT（超声扫描） | Focus on die 与 Through scan 两图（Through scan 窗口显示 die 区域扫描结果） | No obvious abnormality was found by SAT inspection | 【实测现象】 |
| E011 | PDF-X0718 p13 | 图像+文字 | Fail Sample #1 | Decap（去封装）后 OSC 量测 | 表格：After Decap — Fail Sample#1：UART 1 bit time in 9600 baud rate 113.22us，OSC Frequency 23.00MHz；文字「After decap, OSC still abnormal」 | 去封装后 OSC 仍异常，排除单纯封装外壳层面因素的解释方向 | 【实测现象】 |
| E012 | PDF-X0718 p14 | 图像+文字 | Fail #1、Fail #2、Pass #1、Pass #2 | CP 数据比对（表格） | 表格：Wafer 均为 P41W88_03；Fail #1 x=30 y=45 bin=1，OSC@CP1 24.54、OSC@CP2 24.97、OSC_TRIM(CP) 0x40、OSC_TRIM(EFUSE) 0x40；Fail #2 x=47 y=47 bin=1，24.45 / 24.88 / 0x3F / 0x3F；Pass #1 x=41 y=45 bin=1，24.42 / 24.60（TRIM 栏空白）；Pass #2 x=36 y=45 bin=1，24.51 / 24.54（TRIM 栏空白） | Compared the OSC_TRIM data, it is same；Compared the OSC between fail and pass sample, no big difference | 【实测现象】 |
| E013 | PDF-X0718 p15 | 文字 | 全部 | 阶段结论 | 页面仅一条：「Just got wafer data, analysis is on-going.」（无数据） | Wafer 数据比较尚未完成 | 【待确认】 |
| E014 | PDF-X0718 p16 | 文字 | FT-Trim 流程 | 纠正措施（讨论中） | 流程 4 步：[1] Measure current OSC frequency or get 1-bit UART width；[2] Calculate the OSC TRIM offset；[3] Save the OSC TRIM offset to efuse or NAND；[4] Implement the OSC TRIM offset in FW。Q1: measure 1-bit UART width or send/receive the UART data；Q2: if OSC TRIM offset in efuse, request efuse program；Q3: if OSC TRIM offset in NAND, request FT-Trim flow when MP flow | FT-Trim Flow 方案待讨论 | 【分析推断】 |
| E015 | PDF-X0718 p17 | 文字 | 全部 | 阶段结论（Summary） | In CP stage, OSC range: 24.00MHz~25.75MHz；No obvious abnormality was found by X-ray and SAT inspection；After decap, OSC still abnormal；CP data is similar to pass sample；Wafer Data Comparison is on-going；FT-Trim Flow is under discussion | 报告以两项未完成事项收尾，未闭环 | 【实测现象】 |
| E016 | PDF-X0909 p2 | 图像+文字 | SM2754BB1 OSC | CP trim data distribution（直方图） | CP1(HT=90C) / CP2(LT=-30C) Trim data distribution；CP1 24.5MHz ±2%、CP2 25MHz +3%~-4%；溫度 variation 2%；直方图红线标注 CP1: 25MHz、CP2: 25.3MHz | 作为 OSC 规格背景（与 X0718 p3 一致） | 【实测现象】 |
| E017 | PDF-X0909 p3 | 图像+文字 | Fail Sample#1、Fail Sample#2 | efuse information 调阅（CP 阶段 OSC） | 表格：Fail Sample#1 — CP1 24.44987869、CP2 24.8756218；Fail Sample#2 — CP1 24.53987694、CP2 24.96878815（原表第一列列名为 Lot，实际填入样品编号） | 根据 efuse information 调阅 CP 阶段 2 颗 fail sample 的 OSC 资料，符合 CP1 24.5MHz±2%、CP2 25MHz +3%~-4% criteria | 【实测现象】 |
| E018 | PDF-X0909 p4 | 图像+文字 | Pass Sample#1、Fail Sample#1、Fail Sample#2 | 封装后 1-bit UART 宽度换算（模组厂A提供量测） | 表格 After Package：Pass Sample#1 103.3us → 25.2MHz；Fail Sample#1 109.89us → 23.7MHz；Fail Sample#2 109.89us → 23.7MHz | 明显看出 fail sample 和 CP 阶段的结果有明显落差，怀疑可能是 Package 阶段产生的误差（该「怀疑」属报告作者的推断） | 【实测现象】 |
| E019 | PDF-X0909 p5 | 图像+文字 | 失效样品 | 非破坏性分析汇总 | 表格：Non-destructive Analysis — X-ray Inspection = No obvious abnormality was found；SAT Inspection = No obvious abnormality was found | SMI 对失效样品启动 FA（与 X0718 p7 一致） | 【实测现象】 |
| E020 | PDF-X0909 p6 | 图像+文字 | Sample #1（flash 区） | X-ray | 与 PDF-X0718 p8 相同的 Flash 区整版图 + 绿框放大 4 图 | No obvious abnormality was found by X-ray inspection | 【实测现象】 |
| E021 | PDF-X0909 p7 | 图像+文字 | Sample #1（主控区） | X-ray | 与 PDF-X0718 p9 相同的主控 bump 阵列黄框放大图 | No obvious abnormality was found by X-ray inspection | 【实测现象】 |
| E022 | PDF-X0909 p8 | 图像+文字 | Sample #1（主控 X 轴剖视图） | X-ray | X-axis view 剖视图；丝印可见料号 UUHMGKH64GSBB（模组厂A）、2422-RS | No obvious abnormality was found by X-ray inspection | 【实测现象】 |
| E023 | PDF-X0909 p9 | 图像+文字 | Sample #1（主控 Y 轴剖视图） | X-ray | Y-axis view 剖视图 | No obvious abnormality was found by X-ray inspection | 【实测现象】 |
| E024 | PDF-X0909 p10 | 图像+文字 | Sample #1 | SAT（超声扫描） | Focus on die 与 Through scan 两图（与 X0718 p12 相同） | No obvious abnormality was found by SAT inspection | 【实测现象】 |
| E025 | PDF-X0909 p11 | 图像+文字 | PKK995#18（CP2 数据） | 统计图（Normal Quantile Plot） | 标题「SM2754BB1U PKK995#18 at CP2 data, BG is normal,」；左图 BG_INT_ANA 121（p-value = 0.2426）、右图 BG_Vdet 3（p-value = 0.3921）；图例 RMA_Group：Normal（蓝）、RMA（红）；两个红点落在蓝点分布范围内 | BG is normal（bandgap 基准数据正常） | 【实测现象】 |
| E026 | PDF-X0909 p12 | 图像+文字 | 6 个 wafer | WAT 数据趋势图 | 标题「SM2754BB1U All wafer WAT are normal.」；左图 ISAT_N4、右图 ISAT_P3，各含 FF（红）与 SS（红）界限线；wafer 序列 P14P17_07、P01Y53_01、P01Y75_01、P3YH74_13、PKK995_18、P41W88_03；标注 UFS3.1、PKK995#18、P41W88#03 | All wafer WAT are normal | 【实测现象】 |
| E027 | PDF-X0909 p13 | 图像+文字 | 失效样品（M6 层） | De-layer + OM | 左侧 M6 层 OM 显微图（含蓝框标注区域）；右侧版图定位图，标注 OSC IP 与坐标 (727.21, 3015.0) | No obvious abnormality was found by OM inspection | 【实测现象】 |
| E028 | PDF-X0909 p14 | 图像+文字 | 失效样品（M6 层，5 站点） | SEM | 5 个站点 SEM 图与量测标注：Site 1 = 59.5nm、Site 2 = 59.5nm、Site 3 = 55.6nm、Site 4 = 55.6nm、Site 5 = 69.5nm（放大倍率 50.0k） | M6 layer is normal | 【实测现象】 |
| E029 | PDF-X0909 p15 | 图像+文字 | 全部 | 阶段结论（Summary） | 文字：根据模组厂A提供量测换算 fail Sample 的 OSC 和 CP 阶段的结果有明显落差，怀疑可能封装过程造成影响；SMI provide 封装 suggestion：1. 确认封装研磨参数（研磨轮压力值/速度），可由机台电流值确认；2. Die 减薄 → 越厚的 die 将承受越大的 PKG stress；3. MC compound → modulus/CTE 的选择搭配可以相对分担 die 的压力。表格 After Decap：Fail Sample#1 113.22us → 23MHz（该表格为实测数据） | 怀疑封装过程造成 OSC 偏移，给出 3 条封装建议；decap 后 OSC 仍异常 | 【分析推断】 |

## 保留图片明细

| 图片文件 | 来源页 | 对象/样品 | 检测方法 | 图中标注/文字 | 可直接观察到的现象 | 报告解释 | 人工核对 |
|---|---|---|---|---|---|---|---|
| `evidence/images/page-003-histogram.png` | PDF-X0718 p3 | SM2754BB1 OSC | CP trim 直方图 | 「CP1(HT=90C) Trim data distribution」「CP2(LT=-30C) Trim data distribution」「CP1 24.5MHz +-2%」「CP2 25MHz +3%~-4%」；图中红线标注「CP1: 25MHz」「CP2: 25.3MHz」，虚线 24.25 与 25.75；纵轴 Quantity 0~65、横轴 24~26MHz | 两组分布：窄峰（蓝）位于约 24.85~25.1MHz，宽分布（绿）位于约 25.1~25.7MHz | 作为 CP1/CP2 trim 分布与 STA timing 规格背景 | 是（已实际查看 PNG） |
| `evidence/images/page-005-waveform.png` | PDF-X0718 p5 | 失效样机（未标样品号） | 1-bit UART 波形 | 「109.89us/2604 = 42.20ns per cycle, 1000/42.20ns=23.70MHz」；示波器窗口标注 109.89us 与 3.3V/1.6V 电平线；500us/div；时间戳 Monday, June 24, 2024 | 波形单个 UART bit 宽度约 109.89us | 依 1-bit UART 宽度换算 OSC = 23.70MHz | 是（已实际查看 PNG） |
| `evidence/images/page-006-waveform.png` | PDF-X0718 p6 | Fail #2 / Pass Sample | 1-bit UART 波形 | 「113.33us/2604 = 43.52ns per cycle, 1000/43.52ns=22.98MHz」；波形标注 113.33us、226.77us、226.8us、226.84us、113.46us；「For Pass Sample, 1-bit UART width is 103.3us, OSC is 25.21MHz」 | Fail #2 的 UART bit 宽度约 113.33us，明显宽于 Pass 样品 103.3us | 失效样品 OSC 22.98MHz，低于 pass 样品 25.21MHz | 是（已实际查看 PNG） |
| `evidence/images/page-008-xray-flash.png` | PDF-X0718 p8 | Sample #1（flash 区） | X-ray | 标题「X-ray Inspection (Flash part)」「Sample #1」；绿框放大 4 图；结论条「No obvious abnormality was found by X-ray inspection.」 | 整版可见焊球阵列、走线、开孔；放大图中焊球形状与位置规则 | 未观察到明显异常 | 是（已实际查看 PNG） |
| `evidence/images/page-009-xray-controller.png` | PDF-X0718 p9 | Sample #1（主控区） | X-ray | 标题「X-ray Inspection (Controller part)」「Sample #1」；黄框放大图；结论条「No obvious abnormality was found by X-ray inspection.」 | 主控 bump 阵列为规则排列，走线与过孔清晰 | 未观察到明显异常 | 是（已实际查看 PNG） |
| `evidence/images/page-010-xray-xaxis.png` | PDF-X0718 p10 | Sample #1（主控 X 轴剖视图） | X-ray | 「X-axis view」箭头指向样品左视图；剖视图中两个粉点标记与红色箭头指向上下基板界面；丝印「料号 UUHMGKH64GSBB（模组厂A）」「2422-RS」 | 剖视图显示基板、die 与焊球层叠结构，界面连续 | 未观察到明显异常 | 是（已实际查看 PNG） |
| `evidence/images/page-011-xray-yaxis.png` | PDF-X0718 p11 | Sample #1（主控 Y 轴剖视图） | X-ray | 「Y-axis view」箭头指向样品左视图；剖视图中粉点与红箭头标记界面 | 剖视图显示基板、die 与焊球层叠结构 | 未观察到明显异常 | 是（已实际查看 PNG） |
| `evidence/images/page-012-sam.png` | PDF-X0718 p12 | Sample #1 | SAT | 标题「SAT Inspection」；左图「Focus on die」、右图「Through scan」；结论条「No obvious abnormality was found by SAT inspection.」 | Focus on die 图为样品丝印/表面像；Through scan 窗口显示 die 区域扫描灰度图 | 未观察到分层或空洞类异常 | 是（已实际查看 PNG） |
| `evidence/images/page-013-table.png` | PDF-X0718 p13 | Fail Sample #1 | Decap | 标题「Fail #1 OSC frequency after de-cap」；表格列 After Decap / UART 1 bit time in 9600 baud rate(us) / OSC Frequency(MHz)；行 Fail Sample#1：113.22 / 23.00；文字「After decap, OSC still abnormal.」 | 表格仅 1 行数据 | 去封装后 OSC 仍异常（23.00MHz） | 是（已实际查看 PNG） |
| `evidence/images/page-014-table.png` | PDF-X0718 p14 | Fail #1、Fail #2、Pass #1、Pass #2 | CP 数据表 | 表头 Wafer / x / y / bin / OSC @CP1 (MHz) / OSC @CP2 (MHz) / OSC_TRIM (CP) / OSC_TRIM (EFUSE)；4 行数据（见主表 E012） | Fail 两行 OSC_TRIM(CP) 与 (EFUSE) 均填入 0x40/0x3F，Pass 两行该两栏空白 | OSC_TRIM 相同；fail 与 pass 的 OSC 无大差异 | 是（已实际查看 PNG） |
| `evidence/images/page-002-histogram.png` | PDF-X0909 p2 | SM2754BB1 OSC | CP trim 直方图 | 与 PDF-X0718 p3 同一图表；另带水印「原报告标注：客户机密（已脱敏）」 | 同 E016 | 作为 CP1/CP2 trim 分布与 STA timing 规格背景 | 是（已实际查看 PNG） |
| `evidence/images/page-003-table.png` | PDF-X0909 p3 | Fail Sample#1、Fail Sample#2 | efuse CP OSC 表 | 表头 Lot / Stage / OSC(MHZ) / Stage / OSC (MHZ)；两行数据（见主表 E017） | 两行分别给出 CP1 与 CP2 的 OSC，精确到 8 位小数 | 符合 CP1/CP2 criteria | 是（已实际查看 PNG） |
| `evidence/images/page-004-table.png` | PDF-X0909 p4 | Pass Sample#1、Fail Sample#1、Fail Sample#2 | 封装后 OSC 表 | 表头 After Package / UART 1 bit time in 9600 baud rate(us) / OSC Frequency(MHz)；3 行数据 103.3→25.2、109.89→23.7、109.89→23.7 | Fail Sample#1 与 #2 的 UART 宽度相同（109.89us），OSC 均为 23.7MHz | fail sample 与 CP 阶段结果有明显落差，怀疑 Package 阶段产生误差 | 是（已实际查看 PNG） |
| `evidence/images/page-006-xray-flash.png` | PDF-X0909 p6 | Sample #1（flash 区） | X-ray | 与 PDF-X0718 p8 相同图表；带客户机密水印 | 同 E020 | 未观察到明显异常 | 是（已实际查看 PNG） |
| `evidence/images/page-007-xray-controller.png` | PDF-X0909 p7 | Sample #1（主控区） | X-ray | 与 PDF-X0718 p9 相同图表 | 同 E021 | 未观察到明显异常 | 是（已实际查看 PNG） |
| `evidence/images/page-008-xray-xaxis.png` | PDF-X0909 p8 | Sample #1（主控 X 轴剖视图） | X-ray | 与 PDF-X0718 p10 相同图表；丝印可见料号 UUHMGKH64GSBB（模组厂A） | 同 E022 | 未观察到明显异常 | 是（已实际查看 PNG） |
| `evidence/images/page-009-xray-yaxis.png` | PDF-X0909 p9 | Sample #1（主控 Y 轴剖视图） | X-ray | 与 PDF-X0718 p11 相同图表 | 同 E023 | 未观察到明显异常 | 是（已实际查看 PNG） |
| `evidence/images/page-010-sam.png` | PDF-X0909 p10 | Sample #1 | SAT | 与 PDF-X0718 p12 相同图表 | 同 E024 | 未观察到分层或空洞类异常 | 是（已实际查看 PNG） |
| `evidence/images/page-011-curve.png` | PDF-X0909 p11 | PKK995#18（CP2 数据） | Normal Quantile Plot | 标题「SM2754BB1U PKK995#18 at CP2 data, BG is normal,」；左图「Normal Quantile Plot p-value = 0.2426」横轴 BG_INT_ANA 121（0.79~0.82）；右图「Normal Quantile Plot p-value = 0.3921」横轴 BG_Vdet 3（0.78~0.83）；纵轴 Percentile 0~100%；图例 RMA_Group：Normal（蓝）、RMA（红） | 蓝点沿正态分位线分布，两个红点落在蓝点分布范围内（各图 1 个红点） | BG is normal | 是（已实际查看 PNG） |
| `evidence/images/page-012-curve.png` | PDF-X0909 p12 | 6 个 wafer | WAT 趋势图 | 标题「SM2754BB1U All wafer WAT are normal.」；左图 ISAT_N4（纵轴 1~1.6）、右图 ISAT_P3（纵轴 -0.9~-1.4）；FF / SS 红色界限线；横轴 wafer：P14P17_07、P01Y53_01、P01Y75_01、P3YH74_13、PKK995_18、P41W88_03；标注 UFS3.1、PKK995#18、P41W88#03 | 两图的折线均位于 FF 与 SS 界限之间；PKK995_18 在两图中均为最高点 | All wafer WAT are normal | 是（已实际查看 PNG） |
| `evidence/images/page-013-om.png` | PDF-X0909 p13 | 失效样品（M6 层） | De-layer + OM | 标题「De-layer and OM Inspection (M6 layer)」「M6 layer」；左图 M6 层 OM 显微图（含蓝框标注区域）；右图版图定位图，标注「OSC IP」与黄色坐标框 (727.21, 3015.0)；结论条「No obvious abnormality was found by OM inspection.」 | M6 层布线图案规则；右侧定位图给出 OSC IP 在 die 上的相对位置 | 未观察到明显异常 | 是（已实际查看 PNG） |
| `evidence/images/page-014-sem.png` | PDF-X0909 p14 | 失效样品（M6 层，5 站点） | SEM | 标题「SEM Inspection (M6 layer)」「M6 layer is normal,」；左侧定位图黄框标出 Site 1~5；右侧 5 张 SEM 图，放大倍率 50.0k，标注 Site 1 = 59.5nm、Site 2 = 59.5nm、Site 3 = 55.6nm、Site 4 = 55.6nm、Site 5 = 69.5nm | 5 张 SEM 图显示规则的金属线条图案，线宽量测值 55.6~69.5nm | M6 layer is normal | 是（已实际查看 PNG） |
| `evidence/images/page-015-table.png` | PDF-X0909 p15 | 全部 | Summary + decap 表 | 标题「Summary」；文字「根据模组厂A提供量测换算 fail Sample 的 OSC 和 CP 阶段的结果有明显落差，怀疑可能封装过程造成影响」「SMI provide 封装 suggestion 1/2/3」；表格 After Decap — Fail Sample#1：113.22us / 23MHz | 页面同时给出结论、3 条封装建议与 decap 后 OSC 数据 | 怀疑封装过程造成 OSC 偏移 | 是（已实际查看 PNG） |

## 覆盖范围说明

- PDF-X0718 的 p1 封面、p2 Agenda、p18 Thank You 无分析内容；PDF-X0909 的 p1 封面、p16 Thank You 无分析内容，均未列为证据。
- 「No obvious abnormality」类结论均限定在报告所用检测方法（X-ray、SAT、OM、SEM）与样品范围（Sample #1 及 decap 后 1 粒样品）内，不得推广到整个 Lot 或全部封装批次。
- PDF-X0718 p13 与 PDF-X0909 p15 的 decap 数据一致（113.22us / 23.00MHz 与 23MHz），属同一实验结果在两版报告中的重复呈现。
- 两份报告的 Fail Sample 编号与数值对应关系存在互换可能，相关证据保持原编号并标【待确认】。