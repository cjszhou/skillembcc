# FA-2026-010 证据索引

来源报告：`downloads/SM2754_BICS5_UnionMem_M5ShmooVCC_ROS_W0817.pdf`（7 页）
状态取值：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`
已实际查看页面渲染（PNG）：p1、p2、p3、p4、p5、p6、p7（整本 7 页全部人工查看，2026-09-24）

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | PDF p2 | 文字 | 样机 / 样品 | 设备信息登记 | Device: SM2754BB；FW Version: FW R54M-138597；Sample: Bics5 4-Plane DDP 128GB；Platform: M5；Duplicate Flow: Shmoo Voltage Test | 报告未给出额外解释 | 【客户反馈】 |
| E002 | PDF p2 | 文字 | 失效样品 | Shmoo 电压测试（Shmoo Voltage Test） | Fail Symptom 原文："ROS (run out of spare)"；报告未给出 ROS 计数、失效时间点或失效样品数量 | 报告解释：Shmoo 电压测试压测下出现 ROS（run out of spare） | 【客户反馈】 |
| E003 | PDF p3 | 图像+文字 | VDET / VCC 电压判定 | VDET 策略定义（已人工查看 `evidence/images/page-003-timing-original-policy.png`） | 文字："When VCC is Good and VCC <= VFR (The falling reference voltage)"：VCC ≥ VRF 持续 1.08us 则保持 VCC Good，VCC < VRF 持续 1.08us 则 VCC Good→not Good 或保持 not Good；"When VCC is not Good and VCC >= VRR (The rising reference voltage)"：VCC ≥ VRR 持续 1.08us 则 not Good→Good 或保持 Good，VCC < VRR 持续 1.08us 则保持 not Good；并标注 "VRR=VFR ( 2.2V)"、"VDET Detecting time(1.08us)"。时序示意图：一条 2.2V 虚线参考电平，蓝色曲线（VCC is Good）位于其上、红色曲线（VCC is not Good）位于其下，蓝色竖向虚线划分时间窗，图顶灰色条标注 VDET 检测窗（1.08us），曲线呈现 VCC 跌落至参考电平以下后分步回升的过程 | 报告解释：这是 VDET 的原始判定策略，VRR 与 VFR 同为 2.2V、检测时间 1.08us | 【分析推断】 |
| E004 | PDF p4 | 图像+文字 | VDET release 与 program | 失效场景分析（已人工查看 `evidence/images/page-004-timing-release-program.png`） | 文字："If IR drop very often, \"VDET release and program\" occurs frequently then causing FW enters ROS(run out of spare). This is the failed scenario of [模组厂A] stress test case"（引文中客户名以 [ ] 替换）。时序示意图：一条 VFR (2.2V) 虚线参考电平，蓝色段（VCC is Good）位于其上、红色段（VCC is not Good）跌落其下，图顶青色条标注 "VDET release and Program"，显示多次 VCC 回落至参考电平附近后回升并反复出现 release/program 窗口 | 报告解释：IR drop 频繁 → "VDET release and program" 频繁发生 → FW 进入 ROS；报告将该场景定位为模组厂A 压力测试用例的失效场景 | 【分析推断】 |
| E005 | PDF p5 | 图像+文字 | VDET 修改后策略 | 策略变更（已人工查看 `evidence/images/page-005-timing-policy-modified.png`） | 判定条件文字与 p3 相同，但图中参考电平变为两条：上方 "VRR ( 2.3V)"、下方 "VFR (2.2V)"；图例仍为 VCC is Good（蓝）、VCC is not Good（红）、VDET Detecting time(1.08us)（灰条）；时序示意中红色曲线由参考电平下方分多段回升并跨越 VRR | 报告解释：针对压力测试场景将 VRR 由 2.2V 提高到 2.3V，VFR 保持 2.2V，检测时间仍为 1.08us | 【分析推断】 |
| E006 | PDF p6 | 图像+文字 | IR drop 下的 VDET 行为 | 策略变更（续）（已人工查看 `evidence/images/page-006-timing-no-release.png`） | 文字："If IR drop issue happen, FW will not release VDET to cover the [模组厂A] stress test case."（引文中客户名以 [ ] 替换）；时序示意图：上方 "VRR ( 2.3V)"、下方 "VFR ( 2.2V)" 两条虚线参考电平，VCC 曲线在 2.2V 与 2.3V 之间反复波动（红=VCC is not Good），图例中 "VDET release and Program"（青色条）**未出现在波形上** | 报告解释：修改后策略下若发生 IR drop，FW 不会 release VDET，以覆盖模组厂A（原文客户名已脱敏）压力测试场景 | 【分析推断】 |
| E007 | PDF p5、p6、p7 | 文字 | 修改后 FW | 验证记录（缺失项） | 报告在给出策略修改后直接进入结束页（p7 Thank You），未给出修改后 FW 版本号、修改内容清单、重跑 Shmoo 压测的轮次或 ROS 是否再现的记录 | 无 | 【待确认】 |
| E008 | PDF p1 | 文字 | 报告本身 | 客户标注一致性核对（已人工查看 p1 渲染图） | 封面标题中的客户名对应「模组厂A」，而同一页水印标注的客户对应「模组厂B」；p4 正文中的客户名同样对应「模组厂A」（引文中客户名以 [模组厂A]/[模组厂B] 替换） | 报告未解释客户标注差异 | 【待确认】 |
| E009 | PDF p3、p5 | 文字 | 报告本身 | 符号一致性核对 | 同一段落内同时出现 "VCC >= VRF period for 1.08us" 与 "VCC <= VFR (The falling reference voltage)"；报告未定义 VRF，亦未说明 VRF 与 VFR 的关系 | 报告未解释 | 【待确认】 |
| E010 | PDF p3、p4、p5、p6 | 图像 | VCC 波形与 IR drop | 原始测量数据（缺失项） | p3–p6 的 VCC 时序图均无坐标轴刻度、时间标尺或测量设备标注，报告未说明其为实测波形或示意图，也未附示波器/PA 原始数据、IR drop 频率与幅度、ROS 计数、VDET release 次数统计 | 无 | 【待确认】 |

## 算术校验记录

| 校验项 | 计算 / 核对 | 结论 |
|---|---|---|
| in/out/Bin 统计 | 报告无测试统计表 | 无该类校验项 |
| yield | 报告无良率数据 | 无该类校验项 |
| VRR 变更 | 2.2V → 2.3V，VFR 保持 2.2V | 与 p5 文字及 p5/p6 图中两条参考电平一致，无异常 |
| 迟滞量 | 原始 VRR − VFR = 2.2 − 2.2 = 0V；修改后 2.3 − 2.2 = 0.1V | 算术一致 |
| VDET 检测时间 | p3 = 1.08us；p5 = 1.08us | 一致，未变更 |
| 参考电平与图示 | p3 仅一条 2.2V 虚线（VRR=VFR）；p5/p6 两条虚线（VRR 2.3V / VFR 2.2V） | 与文字策略一致，无异常 |
| p4 图示参考电平 | 仅标注 VFR (2.2V)，未标注 VRR | 与「原始策略 VRR=VFR」一致，但该页未显式标出 VRR，标【待确认】 |
| 符号一致性 | 原文 VRF 与 VFR 混用且未定义 VRF | **不一致**，保留原值并标【待确认】（E009） |
| 客户标注 | 封面标题（模组厂A）与封面水印（模组厂B）不一致 | **不一致**，保留原值并标【待确认】（E008） |

## 保留图片清单

| 图片文件 | 来源页 | 对象别名 | 检测方法 | 图中文字/框选/箭头 | 可直接观察到的现象 | 原报告解释 | 人工核对 |
|---|---|---|---|---|---|---|---|
| `evidence/images/page-003-timing-original-policy.png` | PDF p3 | VDET / VCC 电压判定 | 时序示意图（timing） | 标题 "VDET Definition and original Policy"；参考电平标注 "VRR=VFR ( 2.2V)"；图例 "VCC is Good"（蓝）、"VCC is not Good"（红）、"VDET Detecting time(1.08us)"（灰条）；蓝色竖向虚线划分时间窗；底部方框为 p3 的 4 条判定条件文字（含 "VCC >= VRF period for 1.08us"、"VCC < VRF period for 1.08us"、"VCC >= VRR period for 1.08us"、"VCC < VRR period for 1.08us"）；页面水印为客户机密标识（已脱敏） | 单一 2.2V 参考电平；VCC 跌落至参考电平以下后分步回升，Good/not Good 状态随 1.08us 检测窗切换；图中无坐标轴刻度与时间标尺 | 原始策略 VRR = VFR = 2.2V，检测时间 1.08us | 已人工查看（2026-09-24） |
| `evidence/images/page-004-timing-release-program.png` | PDF p4 | VDET release 与 program | 时序示意图（timing） | 标题 "VDET Definition and original Policy (Cont.)"；文字 "If IR drop very often, \"VDET release and program\" occurs frequently then causing FW enters ROS(run out of spare). This is the failed scenario of [模组厂A] stress test case"（引文中客户名以 [ ] 替换）；参考电平标注 "VFR ( 2.2V)"；图例 "VCC is Good"（蓝）、"VCC is not Good"（红）、"VDET release and Program"（青色条）；图顶青色条覆盖多个时间窗；页面水印为客户机密标识（已脱敏） | 多次 VCC 回落（IR drop）后回升，青色 "VDET release and Program" 条随之反复出现；该页未标出 VRR 电平，无坐标轴刻度 | IR drop 频繁 → VDET release and program 频繁 → FW 进入 ROS；为压力测试用例的失效场景 | 已人工查看（2026-09-24） |
| `evidence/images/page-005-timing-policy-modified.png` | PDF p5 | VDET 修改后策略 | 时序示意图（timing） | 标题 "VDET policy modification for the stress test case"；两条参考电平标注 "VRR ( 2.3V)"（上）与 "VFR (2.2V)"（下）；图例 "VCC is Good"（蓝）、"VCC is not Good"（红）、"VDET Detecting time(1.08us)"（灰条）；图中另有黄色竖向虚线时间窗；底部方框为与 p3 相同的 4 条判定条件文字（VRR 已改为 2.3V 语境）；页面水印为客户机密标识（已脱敏） | 参考电平由一条（2.2V）变为两条（2.3V 与 2.2V），出现 0.1V 迟滞；红色（not Good）曲线分多段回升并跨越 VRR；图顶仍有 1.08us 检测窗灰条；无坐标轴刻度 | 针对压力测试场景将 VRR 提高到 2.3V、VFR 保持 2.2V，检测时间不变 | 已人工查看（2026-09-24） |
| `evidence/images/page-006-timing-no-release.png` | PDF p6 | IR drop 下的 VDET 行为 | 时序示意图（timing） | 标题 "VDET policy modification for the stress test case (Cont.)"；文字 "If IR drop issue happen, FW will not release VDET to cover the [模组厂A] stress test case."（引文中客户名以 [ ] 替换）；两条参考电平标注 "VRR ( 2.3V)"（上）与 "VFR ( 2.2V)"（下）；图例 "VCC is Good"（蓝）、"VCC is not Good"（红）、"VDET release and Program"（青色条，仅在图例中，未出现在波形上）；页面水印为客户机密标识（已脱敏） | VCC 曲线在 2.2V 与 2.3V 之间反复波动（红=not Good），始终未达到 VRR 2.3V；波形上无青色 "VDET release and Program" 条；无坐标轴刻度 | 修改后若发生 IR drop，FW 不会 release VDET，以覆盖压力测试场景 | 已人工查看（2026-09-24） |

## 说明

- 本案例报告**不含任何硬件物理检测页**（无 X-ray、SAT/C-SAM、Decap、显微观察），其证据形态为 VDET/VCC 电压判定策略与时序示意图。
- 报告**未给出任何明确的「已排除」项**（无替代假设的排除实验、无对照样品分析）。
- p3–p6 的时序图均为策略示意图，报告未标注是否为示波器实测波形，也无坐标轴刻度与时间标尺，故按【待确认】记录（E010）；据此不能把图中的电压波动当作实测 IR drop 数据。
- 原报告页面水印含客户名，已按登记表脱敏为「原报告标注：客户机密（已脱敏）」；引文中的客户名一律以 `[模组厂A]` / `[模组厂B]` 替换，此处不复现原文。
- 本案例 `tables_extracted=1` 指 `case.md` 中由 p3/p5 文字要点汇总的「VDET 策略对照表」；原报告不含原生表格。