# FA-2026-007 证据索引

来源文件：`downloads/SM2754_BIC5_UnionMem_CardReader_TLC(ReadDisturb)_Table1(OverProgram)_W0803.pdf`（共 6 页）

状态取值：`【客户反馈】`、`【实测现象】`、`【分析推断】`、`【待确认】`。

| Evidence ID | 来源页/文件 | 证据类型 | 对象/样品 | 检测方法 | 原始观察 | 报告解释 | 状态 |
|---|---|---|---|---|---|---|---|
| E001 | PDF p2 | 文字 | 失效卡（SM2754BB 样品） | 配置登记（Summary） | Device SM2754BB；FW R54M-142474；Sample Bics5 4-Plane DDP 128GB；Platform SM3350 Card Reader | 报告以此界定本案例的设备、版本与平台范围 | 【客户反馈】 |
| E002 | PDF p2 | 文字+数据 | 受测卡 77 pcs（推算） | 卡读卡器压力测试统计 | Fail Rate 6/77；Duplicate Flow：Burn in within 500hours on 85c → Sequence Write All Card at room temperature → Stress Read at room temperature | 报告以此作为复现条件与发生比例；报告未说明受测总数与通过数的口径 | 【客户反馈】 |
| E003 | PDF p2 | 文字 | 失效卡 | 失效现象登记（Summary） | Fail Symptom 两项：TLC Block UECC（Read Disturb）、Table1 UECC（Over Program） | 报告把两个现象并列为同一问题的两类失效，未说明各自数量与样品对应关系 | 【客户反馈】 |
| E004 | PDF p3 | 文字 | 失效流程 | 失效流程说明（文字条目） | 原文「Below is Fail Condition Flow,」后接 Step1 Trigger Read Reclaim → Step2 Execute G.C. and Read Source Block UECC → Step3 Handle read command → Step4 Table1 over program；页面上无图形化流程图 | 报告以文字步骤描述两类失效在同一条流程中的先后关系 | 【分析推断】 |
| E005 | PDF p4 | 文字 | FW Read Refresh 触发机制 | 机制说明 | The pre-condition of trigger Read Refresh is read retry and read count over threshold | 报告以此说明本案例流程中触发 Read Refresh 的前提条件 | 【分析推断】 |
| E006 | PDF p4 | 文字 | 失效卡 / host 读取行为 | 压力测试观察 | In the card reader stress test flow, the host read page did not read retry, but the others pages would occurred UECC (Read Disturb) | 报告据此认为本流程未由 read retry 触发 Read Refresh，其他 page 的读干扰累积为 UECC（Read Disturb） | 【实测现象】 |
| E007 | PDF p4 | 文字 | host（卡读卡器） | 机制说明 | Background scan could cover this issue, but the host(card reader) did not idle | 报告认为 background scan 可覆盖该问题，但 host（卡读卡器）不进入 idle 使其无法执行（原文用 could，为可能性表述） | 【分析推断】 |
| E008 | PDF p4 | 文字 | FW | 纠正措施（未验证） | Solution: If FW did not execute background scan, FW would trigger Read Refresh dependence on read count | 报告给出的现象一修复方向；报告未给出阈值数值，也未提供修复后复测记录 | 【分析推断】 |
| E009 | PDF p5 | 文字 | FTL / CTL | 根因说明 | In the G.C. Read Source Block UECC Flow, FTL call CTL QReadWrite Mode with error argument to cause unexpected FW behavior in CTL；Then the read operation is revised to write operation so that happening T1 double program | 报告把 Table1 over program 归因于 FTL 传入错误的 QReadWrite Mode 参数 | 【分析推断】 |
| E010 | PDF p5 | 文字 | FTL / CTL | 纠正措施（未验证） | Solution: Assign QReadWrite Mode as correct value | 报告给出的现象二修复方向；报告未给出错误值与正确值，也无修复后验证记录 | 【分析推断】 |
| E011 | PDF p3 | 图像（整页渲染） | 失效流程 | 页面渲染核对 | 保留图片 `page-003-flowchart.png`；页面为纯文字条目（Step1~Step4），无箭头、框选或图形化流程图 | 报告以文字步骤描述失效流程（同 E004） | 【分析推断】 |
| E012 | PDF p4 | 图像（整页渲染） | 现象一（TLC Read Disturb） | 页面渲染核对 | 保留图片 `page-004-rootcause.png`；页面为纯文字条目，含 Read Refresh 前提、host 读取 page 无 read retry、background scan 与 host 不 idle、解决方案四条要点 | 同 E005~E008 | 【分析推断】 |
| E013 | PDF p5 | 图像（整页渲染） | 现象二（Table1 Over Program） | 页面渲染核对 | 保留图片 `page-005-rootcause.png`；页面为纯文字条目，含 QReadWrite Mode 参数错误、读操作被改成写操作（T1 double program）、解决方案两条要点 | 同 E009、E010 | 【分析推断】 |

## 保留图片明细

| 图片文件 | 来源页 | 对象/样品 | 检测方法 | 图中标注/文字 | 可直接观察到的现象 | 报告解释 | 人工核对 |
|---|---|---|---|---|---|---|---|
| `evidence/images/page-003-flowchart.png` | PDF p3 | 失效流程 | 整页渲染（失效流程页） | 标题「Fail Description」；正文「Below is Fail Condition Flow,」+ Step1 Trigger Read Reclaim / Step2 Execute G.C. and Read Source Block UECC / Step3 Handle read command / Step4 Table1 over program；页码 3；水印「原报告标注：客户机密（已脱敏）」 | 页面只有四条文字步骤，**没有**箭头、方框或图形化流程连接；水印斜跨页面中部 | 报告以此文字条目描述失效条件流程（两类失效位于同一条流程） | 是（已实际查看 PNG，2026-09-24） |
| `evidence/images/page-004-rootcause.png` | PDF p4 | 现象一（TLC Read Disturb） | 整页渲染（根因与解决方案页） | 标题「TLC Read Disturb Root Cause & Solution」；要点：Read Refresh 前提为 read retry 与 read count over threshold；卡读卡器流程 host read page 未 read retry 但其他 page 出现 UECC (Read Disturb)；Background scan could cover 但 host 不 idle；Solution: 若 FW 未执行 background scan，则依赖 read count 触发 Read Refresh；页码 4 | 四条要点均为纯文字，无曲线、波形或数据表；Solution 与根因之间留有空白分隔 | 报告主张的根因方向为「Read Refresh 未被触发」，解决方向为依赖 read count 触发 | 是（已实际查看 PNG，2026-09-24） |
| `evidence/images/page-005-rootcause.png` | PDF p5 | 现象二（Table1 Over Program） | 整页渲染（根因与解决方案页） | 标题「Table1 Over Program Root Cause & Solution」；要点：G.C. Read Source Block UECC Flow 中 FTL call CTL QReadWrite Mode with error argument → CTL 出现非预期 FW 行为；读操作被改成写操作导致 T1 double program；Solution: Assign QReadWrite Mode as correct value；页码 5 | 两条根因要点 + 两条 Solution 要点，均为纯文字；未给出参数取值或寄存器/日志 | 报告主张的根因为 QReadWrite Mode 参数错误，解决方向为赋正确值 | 是（已实际查看 PNG，2026-09-24） |

## 覆盖范围说明

- p1 封面与 p6 Thank You 无分析内容，未列为证据。
- 本报告共 6 页，全部页面均已实际查看 PNG（见 `_meta.yaml` 的 `visual_pages_reviewed`）；本报告为纯文字型 PPT 导出报告，除厂商 logo 与页面底图外无检测图像。
- 本报告**不含** X-ray、SAT/C-SAM、Decap、波形、strip/wafer mapping 等检测证据，也没有 UECC 计数、寄存器 dump 或 RMA log；本案例不对上述方法做任何结论。
- 本报告未出现「未发现异常」类排除性表述，也未对任何替代假设给出排除证据。
- E002 的「受测 77 pcs、通过 71 pcs」为按 Fail Rate 6/77 推算，非报告原文，已标【待确认】。
- 原报告页面水印含客户名，已按登记表脱敏为「原报告标注：客户机密（已脱敏）」，此处不复现原文。