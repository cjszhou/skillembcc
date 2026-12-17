# FA-2026-009 证据索引

来源报告：`downloads/SM2754_BIC5_UnionMem_MTK6893_RandWrite_Fail_Issue_W0414.pdf`（4 页）
状态取值：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`
已实际查看页面渲染（PNG）：p1、p2、p3、p4（整本 4 页全部人工查看，2026-09-24）

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | PDF p2 | 文字 | 样机 / 样品 | 设备信息登记 | Device: SM2754BB；FW Version: FW R54M-138597；Sample: Bic5 4-Plane DDP 128GB；Platform: MTK6893；Test Item: Rand Write 3~4 hours | 报告未给出额外解释 | 【客户反馈】 |
| E002 | PDF p2 | 文字 | 失效样品 | 平台随机写压测（Rand Write） | Fail Symptom 原文："Table Block number over threshold to enter FATAL error protection"；报告未给出 table block 实际计数值、阈值、失效时间点或失效样品数量 | 报告解释：table block 数量超过阈值即进入 FATAL error protection（该页未展开机制） | 【客户反馈】 |
| E003 | PDF p3 | 文字 | 复现场景 | 复现条件记录 | Fail Condition 原文两条："With huge host latency(about 16KB/s)"、"The rand address should always cross 2GB frequently."；报告未附 host 侧工具、脚本、队列深度或速率测量数据 | 报告解释：上述两项是触发失效的条件（极大主机延迟 + 随机地址频繁跨 2GB） | 【实测现象】 |
| E004 | PDF p3 | 文字 | 复现场景 | 现象消失条件（对照性观察） | 原文："In the duplicate process, host should always rand write with huge host latency, if leave write flow, the fail symptom would be disappear. For example, host idle or send erase command." | 报告解释：离开写流程（host idle 或发送 erase 命令）后失效现象消失，说明现象与「持续随机写流程」强相关 | 【实测现象】 |
| E005 | PDF p3 | 文字 | FW seal 调度 | 根因描述（报告主张） | 原文："In the fail condition, it would hit FW corner case, let FW always execute seal, it may cause the table block over threshold."；报告未给出 seal 执行次数、seal 触发条件或相关代码/寄存器证据 | 报告解释：在该失效条件下会命中 FW corner case，使 FW 持续执行 seal，可能导致 table block 数超过阈值 | 【分析推断】 |
| E006 | PDF p3 | 文字 | FW seal 与 G.C. 调度 | 解决方案 | 原文："Add check mechanism, ensure the seal and G.C. would execute alternately."；报告未给出检查机制的判据、实现位置或修改后 FW 版本 | 报告给出的解决方案：增加检查机制，确保 seal 与 G.C.（garbage collection）交替执行 | 【分析推断】 |
| E007 | PDF p2、p3 | 文字 | FW 行为与 table block 统计 | 定量数据（缺失项） | 报告全 4 页未提供 table block 实际计数值与阈值、seal/G.C. 执行次数统计、FW log 或 UART log；「over threshold」无量化幅度 | 无 | 【待确认】 |
| E008 | PDF p3、p4 | 文字 | 修改后 FW | 验证记录（缺失项） | 报告在给出 Solution 后直接进入结束页（p4 Thank You），未给出修改后 FW 版本号、修改内容清单、复测轮次或改后压测通过记录 | 无 | 【待确认】 |
| E009 | PDF p1 | 文字 | 报告本身 | 日期一致性核对（已人工查看 `_report-map.md` 所列 p1 渲染图） | 封面文字为 "W0413"；原始文件名为 `..._W0414`；PDF 元数据 creationDate 为 2023-04-14；三者中封面与文件名/元数据不一致 | 报告未解释日期差异 | 【待确认】 |
| E010 | PDF p3 | 文字 | 报告本身 | 单位一致性核对 | 原文将 "about 16KB/s" 作为 "huge host latency" 的取值；16KB/s 为速率单位，非时间单位；报告未定义该数值的测量口径 | 报告未解释 | 【待确认】 |

## 算术校验记录

| 校验项 | 计算 / 核对 | 结论 |
|---|---|---|
| in/out/Bin 统计 | 报告无测试统计表 | 无该类校验项 |
| yield | 报告无良率数据 | 无该类校验项 |
| table block 阈值 vs 实际值 | 报告只写 "over threshold"，两个数值均未给出 | 无法校验，标【待确认】 |
| 测试时长 | Rand Write 3~4 hours（区间） | 一致（无单点值可校验） |
| 日期代码 | 封面 W0413 vs 文件名/元数据 W0414 | **不一致**，保留原值并标【待确认】（E009） |
| 量名与单位 | latency（时间量）vs 16KB/s（速率单位） | **不一致**，保留原值并标【待确认】（E010） |

## 保留图片清单

| 图片文件 | 来源页 | 对象别名 | 检测方法 | 图中文字/框选/箭头 | 可直接观察到的现象 | 原报告解释 | 人工核对 |
|---|---|---|---|---|---|---|---|
| `evidence/images/page-003-fail-description.png` | PDF p3 | 复现场景 / FW seal 调度 | 页面渲染（fail-description；该页无插图，为纯文字页） | 标题 "Fail Description"；分三组要点：Fail Condition（With huge host latency(about 16KB/s)／The rand address should always cross 2GB frequently.／In the duplicate process, host should always rand write with huge host latency, if leave write flow, the fail symptom would be disappear. For example, host idle or send erase command.）；Root cause（In the fail condition, it would hit FW corner case, let FW always execute seal, it may cause the table block over threshold.）；Solution（Add check mechanism, ensure the seal and G.C. would execute alternately.）；页面水印为客户机密标识（已脱敏），无箭头、框选或尺寸标注 | 页面无任何图表、波形或示意图，失效条件、根因与方案均以文字要点呈现 | 报告解释见 E003–E006 | 已人工查看（2026-09-24） |

## 说明

- 本案例报告**不含任何硬件检测页**（无 X-ray、SAT/C-SAM、Decap、显微观察、电性分析、波形），因此不存在硬件类观察或排除证据。
- 报告**未给出任何明确的「已排除」项**（无替代假设的排除实验、无对照样品分析）。
- 「离开写流程现象即消失」（E004）是报告给出的对照性观察，仅能说明现象与持续写流程相关，**不足以单独排除** NAND/硬件方向；相关假设状态为 `未评估`（见 `analysis/hypotheses.md` H04）。
- 原报告页面水印含客户名，已按登记表脱敏为「原报告标注：客户机密（已脱敏）」，此处不复现原文。
- 本案例 `tables_extracted=1` 指 `case.md` 中由 p3 文字要点汇总的「失效条件与量化参数表」；原报告不含原生表格。